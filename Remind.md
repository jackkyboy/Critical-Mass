# Remind

## Goal
game UI in one page without rebuilding the core engine.

## Priority
1. Grid / Capacity Indicators
2. Critical Glow
3. Capacity Overlay
4. Ghost Path Preview

## Add
- `capacityAt(row, col)`
- `isCriticalCell(row, col)`
- hover state via `mousemove`
- layered `drawCell()` flow:
  - base
  - capacity overlay
  - critical glow
  - orbs

## UX Rules
- Show `count/cap` in each cell
- Highlight critical cells when `count === cap - 1`
- Use different glow tone for friendly vs enemy critical cells
- Show ghost path on hover if next move will explode

## Why
- Indicators = understand rules
- Overlay = read board faster
- Glow = see danger
- Ghost path = predict outcome

## Next
After this:
- Undo / History
- Sound effects
- Vibration API
- Simple AI opponent