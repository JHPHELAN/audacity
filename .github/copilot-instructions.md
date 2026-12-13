# Copilot / Claude orientation — AUDACITY (NASA/JPL Open Source Rover) notes repo

This repository (`JHPHELAN/audacity`) holds the **notes, context and build docs** for
AUDACITY, a NASA/JPL Open Source Rover v3.1.0 being made autonomous for RoboMagellan.
It is edited on **HankRearden** (Windows) at
`C:\Users\jhphe\OneDrive\Documents\My Downloads\Robotics\AUDACITY\audacity-repo`
and checked out on the rover at `/home/ubuntu/audacity`.

## The robot's code lives elsewhere

The ROS 2 workspace is on AUDACITY at `/home/ubuntu/osr_ws/src/osr-rover-code`,
GitHub `JHPHELAN/osr-rover-code` (a fork of nasa-jpl/osr-rover-code via Achllle).
Active branch: see `context.txt`.

## Full orientation / AI "memory"

The authoritative orientation file is **`context.txt`** at the root of THIS repo. Session
write-ups are in `notes/NOTES-YYYY-MM-DD-*.md`. There is no cross-machine AI memory:
orientation travels only through these committed files. Facts about HankRearden, LinuxBox
and the home LAN that AUDACITY shares with Stormy the Stingray are in the stingray repo's
`context.txt` (JHPHELAN/stingray), not repeated here.

## Session rituals

- **Startup = Read, Recall, Pull**: Read THIS file AND `context.txt`; Recall the NEWEST
  `notes/NOTES-*.md` BY DATE and state back where we left off; Pull latest on the repo(s)
  you will touch (`git pull --ff-only`).
- **Shutdown = Recap, Remember, Push**: Recap what changed and what was learned; Remember it
  in the day's `notes/NOTES-YYYY-MM-DD-*.md` and update `context.txt` (stable facts only);
  Push (notes/context -> JHPHELAN/audacity `main`; robot code -> JHPHELAN/osr-rover-code,
  active branch).
- **During the session = commit notes INCREMENTALLY**: append each finding/decision to the
  day's note as it lands and commit locally as a crash guard (push at shutdown).

## Working style (user preference)

- One step at a time; wait for the user's "done" before giving more directions.
- Plain text in chat (no markdown bullets/headings) so it can be pasted into notes.
- Read-only commands may be run without asking; ASK before changing any file.
- When editing files, state which file, which line(s), and the before/after.
