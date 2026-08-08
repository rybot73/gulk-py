# `gulk-lib`: msgspec codec for events and cards

Plan for [issue #4](https://github.com/ryb73/gulk-py/issues/4), step 3 of the
step-by-step breakdown in [`playable-ui.md`](./playable-ui.md). No hard code
dependency on #2 (`legal_actions.py`) or #3 (`apply_event.py` follow-suit) —
this touches only `cards.py`, `events.py`, and a new `codec.py`.

## Summary

Add a new `gulk_lib/codec.py` module that can turn a `GameEvent` or a
`GameState` into JSON bytes and back, for eventual use as the wire format
between `gulk-server` and the Godot client (later steps in the plan). To make
that possible with `msgspec`, `cards.py` and `events.py` are converted from
plain `@dataclass`es to tagged-union `msgspec.Struct`s. `game_state.py`,
`game_config.py`, and `player_id.py` are **not** touched — msgspec encodes and
decodes plain dataclasses (and `NewType`s over recognized builtins) natively,
so once `Card` and `GameEvent` are `Struct`s, the rest of the tree "just
works".

The one piece of custom logic needed is a translation step for `Rank` and
`CardSuit`, which use Python-native representations (`int`/`str` mix for
rank, Unicode suit symbols) that we want to normalize on the wire. Because
`enc_hook`/`dec_hook` are not invoked for values msgspec already knows how to
encode natively (plain `int`/`str`), this can't be done via hooks — it's a
manual walk over `msgspec.to_builtins()` output before final JSON encoding,
and the mirror-image walk after `msgspec.json.decode()` and before
`msgspec.convert()` on decode.

## Current data model (for reference)

`packages/gulk-lib/src/gulk_lib/cards.py`:
- `CardId = NewType("CardId", int)`
- `CardSuit = Literal["♠", "♥", "♦", "♣"]`
- `Rank = Literal[2, 3, 4, 5, 6, 7, 8, 9, 10, "J", "Q", "K", "A"]`
- `SuitedCard` — frozen dataclass, fields `id: CardId`, `rank: Rank`, `suit: CardSuit`
- `Joker` — frozen dataclass, field `id: CardId`
- `Card = SuitedCard | Joker`

`packages/gulk-lib/src/gulk_lib/events.py`:
- `NewGame` — dataclass, field `game_config: GameConfig`
- `Deal` — dataclass, fields `shuffled_deck: list[Card]`, `dealer_id: PlayerId`, `cards_per_player: int`, `deal_trump: bool`
- `Bid` — dataclass, fields `player_id: PlayerId`, `num_tricks: int`
- `PlayCard` — dataclass, fields `player_id: PlayerId`, `card_id: CardId`
- `GameEvent = NewGame | Deal | Bid | PlayCard`

`packages/gulk-lib/src/gulk_lib/game_state.py` / `game_config.py` /
`player_id.py` (unchanged, for context):
- `PlayerId = NewType("PlayerId", str)`
- `Player` — dataclass, fields `id: PlayerId`, `name: str`
- `GameConfig` — dataclass, fields `players: list[Player]`, `jokers: int`
- `HandState` — dataclass, fields `player_bids: dict[PlayerId, int]`,
  `player_hands: dict[PlayerId, list[Card]]`, `current_trick: Trick` (where
  `Trick = list[tuple[PlayerId, Card]]`), `finished_tricks: list[tuple[PlayerId, Trick]]`,
  `trump: Card | None`
- `GameState` — dataclass, fields `config: GameConfig | None`,
  `scores: dict[PlayerId, int]`, `hand_index: int`, `hand_state: HandState | None`

## Conversion: `cards.py`

Convert `SuitedCard` and `Joker` from `@dataclass(frozen=True)` to
`msgspec.Struct`, keeping `frozen=True` (msgspec.Struct supports it, so
existing immutability + `__eq__`/`__hash__` semantics carry over) and
preserving field order and names exactly, so existing positional-argument
call sites (e.g. `SuitedCard(id=CardId(0), rank=2, suit="♠")` and
`Joker(CardId(1))` in `tests/test_apply_event.py`) keep working unmodified.

`Card` becomes a `tag_field="kind"` tagged union over the two structs:

| Variant       | `kind` tag value |
|---------------|-------------------|
| `SuitedCard`  | `"SuitedCard"`    |
| `Joker`       | `"Joker"`         |

(Using the class name as the tag — msgspec's default when `tag_field` is set
without an explicit `tag` — rather than inventing a separate wire vocabulary.
See "Open questions" below: flag this convention for confirmation before/while
implementing, since the issue specifies the tag *field* names but not the tag
*values*.)

`Rank` and `CardSuit` stay exactly as they are (`Literal` type aliases, not
converted to Structs/enums) — they're leaf value types, not tagged unions, and
msgspec validates `Literal` natively. The wire-format normalization for these
two happens separately, in `codec.py` (see below), not by changing their
Python-side representation.

`CardId` stays as `NewType("CardId", int)`; msgspec encodes/decodes `NewType`s
over recognized builtins transparently.

## Conversion: `events.py`

Convert `NewGame`, `Deal`, `Bid`, `PlayCard` from `@dataclass` to
`msgspec.Struct`, again preserving field names/order for call-site
compatibility (`tests/factories.py`'s `make_deal`/`make_bid`/`make_play_card`
and `test_apply_event.py`'s direct constructions all use positional args).

`GameEvent` becomes a `tag_field="type"` tagged union:

| Variant     | `type` tag value |
|-------------|-------------------|
| `NewGame`   | `"NewGame"`       |
| `Deal`      | `"Deal"`          |
| `Bid`       | `"Bid"`           |
| `PlayCard`  | `"PlayCard"`      |

Same class-name-as-tag convention as `Card`, for the same reason (consistency,
no separate vocabulary to maintain) — same open question about confirming
this convention applies.

Note: `NewGame.game_config` is currently typed as `GameConfig` via
`from gulk_lib.game_state import GameConfig` (a re-export through
`game_state.py`'s own import, not a direct import from `game_config.py`).
This plan doesn't change that import path, just the surrounding dataclass →
Struct conversion; it's called out here only because it's a slightly
surprising existing indirection worth not accidentally "fixing" as a drive-by
change.

## Why `game_state.py`, `game_config.py`, `player_id.py` don't need conversion

- `player_id.py`: `PlayerId = NewType("PlayerId", str)` — a `NewType` over
  `str`, which msgspec already encodes/decodes natively as a JSON string.
  Nothing to convert.
- `game_config.py`: `Player` and `GameConfig` are plain dataclasses whose
  fields are all either builtins (`str`, `int`), `list[...]`, or other plain
  dataclasses/`NewType`s (`PlayerId`). msgspec's dataclass support (via
  `to_builtins`/`from_builtins`/`convert`) handles this natively — no Struct
  conversion needed. `validate_config` is a plain function, untouched.
- `game_state.py`: `HandState` and `GameState` are plain dataclasses too.
  Their only "interesting" fields from a codec point of view are the ones
  that reference `Card` (`player_hands: dict[PlayerId, list[Card]]`,
  `current_trick: Trick` i.e. `list[tuple[PlayerId, Card]]`,
  `finished_tricks: list[tuple[PlayerId, Trick]]`, `trump: Card | None`).
  Once `Card` itself is a proper tagged-union `Struct`, msgspec recurses into
  it automatically when encoding/decoding the containing `HandState`/
  `GameState` dataclass — no separate conversion of `HandState`/`GameState`
  required. `dict[PlayerId, ...]` keys use `PlayerId` (a `str` `NewType`),
  which msgspec supports natively as JSON object keys.

Net effect: `encode_state`/`decode_state` operate on `GameState` as a plain
dataclass tree, and the only "custom" types anywhere in that tree are `Card`
(a Struct union) and the `Rank`/`CardSuit` leaf values nested inside
`SuitedCard`, which is where the translation step below applies.

## Rank / Suit wire translation

### Suit

- **Python-side** (`CardSuit`): Unicode symbols — `"♠"`, `"♥"`, `"♦"`, `"♣"`.
- **Wire-side**: single ASCII letters — `"S"`, `"H"`, `"D"`, `"C"`.

Mapping (to live in `codec.py`):

```
SUIT_TO_WIRE = {"♠": "S", "♥": "H", "♦": "D", "♣": "C"}
WIRE_TO_SUIT = {v: k for k, v in SUIT_TO_WIRE.items()}
```

### Rank

- **Python-side** (`Rank`): mixed `int`/`str` — `2, 3, 4, 5, 6, 7, 8, 9, 10`
  (as Python `int`s) or `"J"`, `"Q"`, `"K"`, `"A"` (as Python `str`s).
- **Wire-side**: normalized to a single JSON type, `str`, for every rank —
  `"2"`, `"3"`, ..., `"10"`, `"J"`, `"Q"`, `"K"`, `"A"`. This resolves the
  "int/str mix" wrinkle by giving every rank the same JSON type on the wire,
  which is friendlier to a statically-typed consumer (the future Godot/
  GDScript client) than a field that's sometimes a JSON number and sometimes
  a JSON string.

Translation logic (to live in `codec.py`):

```
def _rank_to_wire(rank: int | str) -> str:
    return str(rank)

def _rank_from_wire(wire_rank: str) -> int | str:
    return int(wire_rank) if wire_rank.isdigit() else wire_rank
```

(`isdigit()` is safe here because the only non-numeric rank strings are the
single letters `J`/`Q`/`K`/`A`, none of which are digit characters.)

### Where the translation runs

Both mappings are applied by a single recursive helper that walks the
`dict`/`list`/scalar tree produced by `msgspec.to_builtins()` (on encode) or
consumed before `msgspec.convert()` (on decode). It doesn't need to know
whether it's looking at a bare `Card`, a `Deal.shuffled_deck` list, or a
`GameState.hand_state.player_hands`/`current_trick`/`finished_tricks`/`trump`
value — it just needs to recognize the shape of an encoded `SuitedCard`:

- If the value is a `dict` containing both a `"rank"` and a `"suit"` key
  (i.e. an encoded `SuitedCard` — `Joker` dicts have neither), rewrite those
  two entries in place using the mappings above.
- If the value is a `dict` (encoded `SuitedCard`/`Joker`/event/state or a
  regular `dict[...]` field), recurse into its values.
- If the value is a `list` (covers `list[Card]`, `list[tuple[...]]` — which
  `to_builtins` renders as JSON arrays — and dict-valued-as-list-of-pairs
  spots like `current_trick`/`finished_tricks`), recurse into its elements.
- Otherwise (a scalar), return it unchanged.

This single generic walk handles every nesting depth in both `GameEvent`
(e.g. `Deal.shuffled_deck: list[Card]`) and `GameState` (e.g.
`hand_state.player_hands: dict[PlayerId, list[Card]]`,
`hand_state.trump: Card | None`) without needing per-shape-special-casing.

Encode order: `msgspec.to_builtins(obj)` → recursive rank/suit rewrite (Python
→ wire direction) → `msgspec.json.encode(...)`.

Decode order: `msgspec.json.decode(data)` → recursive rank/suit rewrite (wire
→ Python direction) → `msgspec.convert(..., type=GameEvent | GameState)`.

## Public API: `codec.py`

```python
def encode_event(event: GameEvent) -> bytes: ...
def decode_event(data: bytes) -> GameEvent: ...
def encode_state(state: GameState) -> bytes: ...
def decode_state(data: bytes) -> GameState: ...
```

- `encode_*` return UTF-8 JSON as `bytes` (what `msgspec.json.encode`
  natively produces) — no `str`-decoding step, since neither current known
  consumer (a future `gulk-server` WebSocket send, or an on-disk write) needs
  a `str` specifically, and skipping it avoids a wasted encode/decode-again
  round trip.
- `decode_*` accept `bytes` (also naturally accepts `str` via
  `msgspec.json.decode`, but the signature is kept as `bytes` to match what
  `encode_*` produces and what a WebSocket frame naturally yields).
- Internal helpers (`SUIT_TO_WIRE`/`WIRE_TO_SUIT`, `_rank_to_wire`/
  `_rank_from_wire`, the recursive rewrite function) are module-private
  (leading underscore where not needed publicly) — only the four functions
  above are the intended public surface of `codec.py`.

## Dependency management

Add `msgspec` as a `gulk-lib` dependency via:

```
uv add msgspec --package gulk-lib
```

(run from the repo root, per the workspace layout) — not by hand-editing
`packages/gulk-lib/pyproject.toml`, so `uv.lock` stays consistent.

## Test plan

New file: `packages/gulk-lib/tests/test_codec.py`, matching the existing
style in `packages/gulk-lib/tests/test_apply_event.py` (pytest, plain
`assert`, `inline_snapshot`'s `snapshot()` for pinning exact output where
useful, `tests/factories.py` helpers for constructing events/players where
they reduce boilerplate).

Round-trip tests (assert `decode_x(encode_x(original)) == original`) for:
- Each `Card` variant: a `SuitedCard` with a numeric rank (e.g. `rank=7`),
  a `SuitedCard` with each letter rank (`"J"`, `"Q"`, `"K"`, `"A"`), a
  `SuitedCard` for each of the four suits, and a `Joker`.
- Each `GameEvent` variant: `NewGame` (wrapping a small `GameConfig`/
  `Player` list), `Deal` (with a short `shuffled_deck` mixing `SuitedCard`
  and, if the game config allows jokers, a `Joker`), `Bid`, `PlayCard`.
- A `GameState` with `config=None`/`hand_state=None` (the all-defaults case)
  and a `GameState` with a populated `HandState` exercising every field that
  nests `Card`s: `player_hands`, `current_trick`, `finished_tricks`, and a
  non-`None` `trump`.

Wire-format pinning tests (using `snapshot()` on the raw decoded-to-`str`
JSON output, so the exact wire shape is visible in the test file and any
unintended change to tag values or rank/suit encoding is caught in review):
- One `encode_event(...)` call (e.g. a `PlayCard`) and one
  `encode_event(Deal(...))` call whose deck includes a `SuitedCard`, to pin
  both the `type`/`kind` tag values and the rank/suit letter forms.

Rank/suit translation edge cases (can live as focused unit tests against the
translation helpers directly, in addition to the round-trip tests above):
- Every suit symbol maps to its expected letter and back:
  `"♠"↔"S"`, `"♥"↔"H"`, `"♦"↔"D"`, `"♣"↔"C"`.
- Every numeric rank round-trips to a `str` (`"2"`..`"10"`) on the wire and
  back to the original Python `int` (not a numeric `str`) on decode — assert
  `type(decoded_rank) is int` to catch a regression where it silently stays a
  string.
- Every letter rank (`"J"`, `"Q"`, `"K"`, `"A"`) is unaffected by the
  translation (`_rank_to_wire`/`_rank_from_wire` are each identity-ish for
  these, modulo the type already being `str`).

Error-path test:
- Decoding malformed/truncated JSON, or JSON with an unrecognized tag value,
  raises (propagates `msgspec`'s decode error) rather than silently returning
  a wrong/partial object.

Regression check (not a new test, a verification step): run the full
existing `packages/gulk-lib/tests/test_apply_event.py` suite and
`tests/factories.py`-based construction unchanged after the `dataclass` →
`msgspec.Struct` conversion, to confirm no existing call site (positional
construction, `==` comparisons via `inline_snapshot`) broke.

Run via the existing `make test` (`uv run pytest`) and `make check`
(`pyrefly`, `ruff`, `pyright`) targets; no new tooling needed.

## Risks / open questions

1. **Tag *value* convention isn't specified by the issue.** The issue pins
   the tag *field* names (`"kind"` for `Card`, `"type"` for `GameEvent`) but
   not what string each variant should serialize to. This plan defaults to
   msgspec's built-in behavior (tag = class name: `"SuitedCard"`, `"Joker"`,
   `"NewGame"`, `"Deal"`, `"Bid"`, `"PlayCard"`) as the simplest option that
   introduces no new naming scheme, but that's a guess filling a gap in the
   prior design — worth a quick confirmation from the issue author before/
   during implementation, since changing it later is a wire-breaking change
   once `gulk-server`/Godot depend on it.
2. **Rank normalized to `str` on the wire is this plan's own resolution of
   the "int/str mix" wrinkle, not something the issue spells out explicitly.**
   The issue says *how* to do the translation (explicit step over
   `to_builtins()` output, not hooks) but not the target wire representation.
   An alternative would be to keep numeric ranks as JSON numbers and only
   letter ranks as JSON strings (i.e. no normalization, just pass through) —
   but that reintroduces the mixed-type field the issue calls out as a
   wrinkle in the first place, so this plan picks the all-`str` normalization
   as the one that actually resolves it. Flagging in case the issue author
   had a different target representation in mind (e.g. all-numeric with
   face cards as 11/12/13/14).
3. **`bytes` vs `str` return/argument type for the codec functions** isn't
   specified either. This plan picks `bytes` (native `msgspec.json.encode`
   output, no extra decode step) on the assumption that the eventual
   WebSocket transport (per `playable-ui.md` step 5+) will send/receive
   binary/text frames it can hand `bytes` to directly either way; flagging in
   case a `str`-based API is preferred for ergonomics elsewhere (e.g. logging
   the payload).
4. **No wire-format versioning/migration story.** Out of scope per the issue
   (and per `playable-ui.md`, which defers persistence entirely), but since
   this is the first hard commitment to a concrete wire shape, worth noting
   that any future change to tag values or the rank/suit mapping is a
   breaking change with no migration path defined yet — acceptable for now
   since there's no persisted data using this format, only live in-process
   traffic once `gulk-server` exists.
5. **Hashability of `SuitedCard`/`Joker`.** They're currently frozen
   dataclasses (hashable). Nothing in the current codebase hashes a `Card` or
   puts one in a `set` (checked via grep), so `frozen=True` on the `Struct`
   conversion should preserve behavior with no functional impact either way,
   but calling it out since it's an easy thing to accidentally drop.
