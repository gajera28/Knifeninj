# Iteration 3 Playtest — Meheraj

## Regular playthrough
- Reached win screen: Yes
- Startup and controls: A - Left, D - right, space - jump, F - Knife
- Platforms, coins, ammo, and checkpoints, etc.:
        - Collected all coins
        - When hit with obstacles, player gets helth dropped and pushed back
        - When hit/pushed back by enemy, player gets helth dropped and pushed back
        - Went to oth checkpoints
            - Checkpoints turn green once crossed
            - previous already attemped checkpoint turn grey when went to another one that turn green
            - Respawn once health droped/ died when taken by shadows from one of the green checkpoint(latest one) or the start point.
        - Collected +n knives from ammo boxes avialiable
        - Killed the enemy and destroyed the target using "F" key by throwing the knives
        - Reached win screen: Yes
- Targets, gate, and win screen:
        - Destroyed all 3 training targets and reached the shrine gate.
        - The Level 1 Complete screen showed a clear time of 2:38.
        - Final score of 480, 8 coins collected, and a time bonus of +0.
        - "R" key restarts the game.

- Full playthrough — Completed. You reached the win screen in 2:38 with 480 points, 8 coins, and 3/3 targets.

- Win-screen input — Pass. A/D, Space, and F produced no gameplay actions.

- Respawn input — Pass (retested by Ayush in Iteration 4 with Console logs, see "Respawn input retest" below).

## Bugs discovered

### 1. Tapping Space produced a full-height jump

- Where it happened: Level 1, while jumping from the ground.
- Steps to reproduce: On the pre-fix version, quickly tap and release Space. Compare the height with a jump where you hold Space.
- Expected behavior: Tapping Space produces a shorter hop than holding it.
- Actual behavior before the fix: A quick tap could produce a full-height jump because the release was missed between physics updates.

### 2. Pressing Space again just after takeoff triggered a second jump

- Where it happened: Level 1, immediately after jumping from the ground.
- Steps to reproduce: On the pre-fix version, press Space to jump, then quickly press it again as the player leaves the ground.
- Expected behavior: The second press gives no extra upward boost. Jumping works again after landing.
- Actual behavior before the fix: The ground check could still report the player as grounded just after takeoff, allowing a second jump.

## Respawn input retest (Iteration 4) — Ayush

Tested on `main` after Ishan's PR #11 (respawn input lock logs, `debugRespawnLog` on).
Played Level 1 with the Console open, died 5 times, and mashed Space and F during
respawn and right after it.
Finished the level: destroyed all 3 targets and reached the win screen.

### Console output

```
[Respawn] Input LOCKED (t=23.70)
[Respawn] Jump pressed while locked - ignored (t=24.06)
[Respawn] Input UNLOCKED (t=24.50)
[Respawn] Input LOCKED (t=32.10)
[Respawn] Input UNLOCKED (t=32.90)
[Respawn] Input LOCKED (t=50.00)
[Respawn] Input UNLOCKED (t=50.80)
[Respawn] Input LOCKED (t=77.84)
[Respawn] Input UNLOCKED (t=78.64)
[Respawn] Input LOCKED (t=151.98)
[Respawn] Input UNLOCKED (t=152.78)
```

Every lock lasted exactly 0.80 s (0.45 s before moving the player + 0.35 s after).

### Results

| Check | Result |
|---|---|
| Lock turns on at death and off after respawn, every time | Pass |
| Jump pressed during respawn is ignored (no jump) | Pass (logged at t=24.06) |
| No carry-over jump right after respawning | Pass |
| Jump and throw work right after "Input UNLOCKED" | Pass |
| Holding Space reaches the higher platforms | Pass |
| Throw pressed during respawn is ignored | Pass (second run below: 14 F presses during 2 locks, all ignored) |
| Full run to the win screen | Pass |

### Second run: throw during respawn

In the first run no F press landed inside a lock window, so the throw check was
repeated: tapped F rapidly from just before dying until the player reappeared.

```
[Respawn] Input LOCKED (t=5.90)
[Respawn] Throw pressed while locked - ignored (t=5.99)
[Respawn] Throw pressed while locked - ignored (t=6.09)
[Respawn] Throw pressed while locked - ignored (t=6.19)
[Respawn] Throw pressed while locked - ignored (t=6.31)
[Respawn] Throw pressed while locked - ignored (t=6.40)
[Respawn] Throw pressed while locked - ignored (t=6.50)
[Respawn] Throw pressed while locked - ignored (t=6.61)
[Respawn] Input UNLOCKED (t=6.70)
[Respawn] Input LOCKED (t=15.68)
[Respawn] Throw pressed while locked - ignored (t=15.74)
[Respawn] Throw pressed while locked - ignored (t=15.86)
[Respawn] Throw pressed while locked - ignored (t=15.97)
[Respawn] Throw pressed while locked - ignored (t=16.10)
[Respawn] Throw pressed while locked - ignored (t=16.22)
[Respawn] Throw pressed while locked - ignored (t=16.31)
[Respawn] Throw pressed while locked - ignored (t=16.46)
[Respawn] Input UNLOCKED (t=16.48)
```

Both locks again lasted 0.80 s, and every throw press inside them was ignored.
Holding F only counts as one press, so the key has to be tapped repeatedly to test this.

### Things that still feel off (feedback, not bugs)

- **Spike/enemy hits look like a jump.** The knockback pushes the player back and up,
  so touching spikes feels like an accidental jump. Lowering the upward push could help.
- **Jump height changes a lot between a tap and a hold.** A quick tap of Space gives a
  small hop that can't reach the next block; holding Space gives a full jump. This is the
  intended short-hop behaviour, but it can feel inconsistent to new players.
- **The sealed-gate message is easy to miss.** Walking into the gate before all 3 targets
  are destroyed only flashes "The gate is sealed" briefly, so at first it looked like the
  win screen was not working.
