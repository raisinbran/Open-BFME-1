# 0x00165D50 AIPlayer::queueSupplyTruck - team-loop bisection (2026-12-23)

Bank `targets/game/reverse/attempts/0x00165d50.cpp` re-probed unchanged:
2333/2333 B, 63 relocs, 10 non-reloc bytes at +0x376..+0x389 (imul operand
order). Toolchain: repository MSVC 7.1 under Wine 9.0 (Ubuntu 24.04), same
flags as the bank's `// cl:` line; the bank result reproduces exactly.

## New bisection of the first totalHarvesters scan (diagnostic only)

Earlier waves showed that deleting the whole first scan flips the fold to
retail's global-first order. Narrowed further:

- Keep only the outer `PlayerTeamList` iterator loop, body `totalHarvesters++`:
  the multiply takes RETAIL's form (`mov ecx,[G]; mov edx,[ecx+0xB24];
  imul edx,[eax+0x88]`).
- Add back only the inner `DLINK_ITERATOR<Team>` loop over
  `iterate_TeamInstanceList()` (body `totalHarvesters++`, no Object loop):
  the multiply returns to the BANK form.
- Keep the Team loop and drop only the Object member loop: bank form.

So the trigger is the presence of the Team DLINK loop (its PMF advance through
`Team::_bfme_nextInInstanceList`), not the Object loop or the harvester tests.

## Refuted in this wave (all 10 diffs, fold unchanged, unless noted)

- Team DLINK_ITERATOR specialisation calling the PMF as `(m_cur->*f)()`: 10.
  Specialisation that drops the PMF and calls the member directly: 2317 B,
  1484 diffs (retail stores the PMF; do not drop it).
- `&Team::_bfme_nextInInstanceList` / `&Object::dlink_next_TeamMemberList`: 10.
- Team with a real virtual slot in place of `void *m_vptr`: 10. Team with a
  second (empty) base for a multiple-inheritance PMF: 2383 B, 1919 diffs.
  `__multiple_inheritance` / `__virtual_inheritance` declarations are refused
  (C2292, single inheritance required).
- Multiply spellings: `(const GlobalData *)TheWritableGlobalData` both operand
  orders (the ZH `TheGlobalData` macro); direct `m_boxesStored` both orders;
  `const int &getBoxesStored()`; virtual slot in SupplyWarehouseDockUpdate;
  casts to Int / UnsignedInt; `register` local; inline helpers taking the
  module by value or by const reference.
- Volatile reads of the global field or pointer: 359 diffs from +0x16E.
- No-op references to TheWritableGlobalData at function top or after
  `totalHarvesters = 0`; first-scan spellings (for-init iterator, block
  scope, `++totalHarvesters`, `+= 1`).

- Team list walk spellings: visible inline `_bfme_nextInInstanceList()`
  returning `m_next` at +0x14 (retail body 0x000C8A30 is `mov eax,[ecx+0x14]`);
  ZH `MAKE_DLINK_HEAD` form (`iterate_TeamInstanceList() const` over a
  `m_dlinkhead_TeamInstanceList.m_head` struct); plain `const` iterate.

## Next lead

The decision tracks the Team loop's PMF walk, yet every byte-neutral
spelling of that walk tried here is inert. Untested: the loop's position
relative to the `truckInQueue` early return (retail CFG must stay identical),
and TU-level context that changes how c2 numbers the Team PMF temporary
(other functions in the AIPlayer split TU compiled before this body).
