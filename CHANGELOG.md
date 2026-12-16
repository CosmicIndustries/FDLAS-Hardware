# Changelog

_Started 2026-12-16 under the Mandatory Change Documentation Protocol. Entries before that date were reconstructed from the git history and pull requests; anything marked **(inferred)** was not stated in a commit or PR and should be checked._

## 2026-12-16
- Added CHANGELOG.md, SYSTEM_STATE.md, DECISIONS.md and ROLLBACK.md (documentation only).

## 2026-12-15
- Repository created (`52e22a8`) and laid out: `docs/` (architecture, requirements, sensor evaluation, calibration, data interface, test plan), `electronics/`, `firmware/`, `mechanical/`, `bom/`, LICENSE and .gitignore.
- Upstream audit and relationship to the FDLAS software repo documented (`0c08c1f`).
- Engineering Decision Record 0001, prototype selection (`99a56fd`, `867cadd`) and the provisional Teensy direction (`1c1f3ee`); bench validation protocol linked (`2cb5376`).
- Cross-links to the FlightGear-first FDLAS software and SGDE architecture (`09ff78c`..`8337dac`, `6ba4529`).
- Scope corrections: FDLAS stays the active project and this hardware path is optional (`aefed85`..`4b65a79`).
- `44874b8`: FDLAS renamed to Flight Dynamics and Loads Analysis System throughout.
