# Reproducing the military-window merge

## 0.1.2 for CK3 1.21.2

Rebuilt the shared Military window from Strategist Assistant 0.1.4 and Nomad Autorefill 0.1.5 for CK3 1.21.2. Load both parents first.

## 0.1.1 for CK3 1.21.1

Rebuilt the shared military window from Strategist Assistant 0.1.3 and Nomad Autorefill 0.1.4 against CK3 1.21.1. Enable the patch after both parents. The release was checked by static comparison with the installed game.

With Git and Python installed, run from the repository root:

    python tests/verify_merge.py --vanilla "<CK3 game directory>" --strategist "<Strategist Assistant 0.1.4 runtime>" --nomad "<Nomad Autorefill 0.1.5 runtime>"

The check verifies a single shared runtime path and compares the shipped file with a clean three-way merge. It normalizes line endings. An earlier release was also exercised in CK3 1.21.0.3 with both parent mods in an English nomadic campaign. Fourteen checks covered reinforcement preferences, army planning controls and actual calendar ticks. Views outside this scenario were not part of that test.
