# Genocide City — original and WSIR layout proposal

This document turns the recovered concept-art sheet and rough gridded map into an **original stage-layout proposal**. It uses the concept's broad visual language—purple void, olive/gray machinery, dense industrial structures, sharp metal silhouettes, and uneven multi-level geometry—without tracing the sketch tile for tile.

> **Status:** design asset only. The repository currently boots an emulated ROM through a minimal Lemonscript entry point; no custom stage loader, tile-map format, stage-select API, or restart hook is present in the inspected project files. Consequently, this file does not itself add a playable stage or wire a toggle. It is the layout source to implement once the game's level-data/runtime path exists.

## Shared visual language

- **Terrain:** use the supplied industrial metal art as the structural vocabulary: riveted plates, narrow girders, boxy supports, machinery columns, and the pointed pieces as hazard silhouettes.
- **Backdrop:** purple remains visible through shafts, broken gantries, and building gaps. Avoid filling every opening; the original concept reads as an unfinished structure against a flat purple field.
- **Palette:** olive/gray metal for solid terrain, subdued dark panels for depth, red/orange sprite details as machinery accents, and limited bright lights as navigation cues.
- **Movement:** each upper route must reconnect with the ground route. Missed jumps should fall to a lower continuation rather than a dead stop or unavoidable death.

## Original / Normal layout

A tighter, more maze-like interpretation. The route has compact rooms and frequent changes in elevation, echoing the rough concept map's crowded blocks.

```text
                 UPPER GANTRY                       ROOF RUN
          +=====[2]====+                    +======[6]======+
          |            |                    |               |
START -> [1]--+     [3]+----[4]       +----[5]          [7]+---> GOAL
              |       |                |                    |
              +--[2L]-+----[3L]--------+----[5L]----[6L]----+
                    lower service corridor       lower recovery route
```

The diagram is a route schematic, not tile geometry. Section order and intended connections:

| Section | Main path | Alternate / recovery path | Landmark and play purpose |
|---|---|---|---|
| **1. Service Entry** | Low corridor into a short open bay | Small overhead ledge reconnects before section 2 | Establish purple void beyond the first broken wall; short safe run-up |
| **2. Pressure Hall** | Ground-level passage below a metal ceiling | Upper gantry crosses the room; fall returns to the main passage | First broad chamber, framed by machinery pillars |
| **3. Tower Cluster** | Uneven floor route through large support blocks | Stepped metal platforms climb over the cluster | Introduce the stage's layered silhouette and reward momentum |
| **4. Split Shaft** | Safer lower passage | Narrow upper ledges drop into the same lower exit | Main vertical landmark; pointed metal pieces frame the shaft, not the required landing |
| **5. Conveyor Works** | Ground-level machinery run | Overhead maintenance ledge with a clear drop back | Short rhythm change; keep hazards readable and avoid forced waiting |
| **6. Central Junction** | Broad central floor to the gantry | Side alcove and mid-height ledge reconnect at the far wall | Visual hub and checkpoint location |
| **7. Broken Gantry** | Short sequence of broad jumps, then the goal | Lower recovery path beneath the gaps | End with a faster line, not a maze or a blind drop |

## S2 W.S.I.R. remastered layout

Keep the same recognizable progression and landmarks, but expand the chambers, improve route readability, and give the upper route a more continuous high-speed flow. This is a remaster of the Normal route, not a different zone.

```text
     OPEN APPROACH       ROOFTOP TRANSIT       TOWER CLIMB
START ========> [1] ========> [2] ========> /[3]====\
                 |              |                    \
                 +----[1L]------+                     \
                                                       v
       EXIT LIFT <==== [8] <==== [7] <==== [6] <==== [4]
          /             gantry         central hub       ||
         /                                                || drop
        +================ [8L] <==== [7L] <==== [5] <====+
                        recovery route       works
```

| Section | Remastered treatment | Route connection / pacing |
|---|---|---|
| **1. City Approach** | Longer opening run beneath broken overhead structure; visible ramp up to the roofline | Ground line remains safe; a low opening returns from the upper line |
| **2. Pressure Hall** | Open the room vertically and horizontally; separate pillars so the far exit is visible | Ground path and rooftop path rejoin at the tower base |
| **3. Tower Cluster** | Convert the blocky cluster into a staggered climb with clear landing shelves | Upper route carries forward; lower floor remains a fall-through recovery route |
| **4. Split Shaft** | Make the signature drop-and-rejoin: gantry above, central descent, service lane below | Three routes meet in the lower works; no mandatory spike landing |
| **5. Conveyor Works** | Longer straight section with machinery rhythm and optional overhead maintenance path | Both paths reconnect before the central hub; no stop-and-wait gate on the primary line |
| **6. Central Junction** | Larger landmark hub with visible exits and the stage checkpoint | Upper and lower approaches meet; route choice is apparent on arrival |
| **7. Broken Gantry** | High-speed, separated platform sequence with wider recovery shelves | Missed jump falls to the lower route, which rejoins at the exit lift |
| **8. Exit Lift** | Rising platforms leave the enclosed industrial interior and reveal open purple skyline | Upper route is the fast finish; lower recovery path rejoins before goal |

## Layout constraints for implementation

- Use a consistent tile unit and document its pixel size when the actual stage format is selected.
- Keep all primary-route floor segments connected from start to goal in both profiles.
- Keep the upper routes optional; falling from them must land on a traversable recovery route.
- Put checkpoints after the Central Junction in both layouts so the landmark remains consistent.
- Avoid placing spikes at required jump landing points. Use the pointed metal art as readable boundary/hazard decoration unless an actual collision object is deliberately authored.
- Verify both layouts at normal and high Sonic running speed, including jump recovery and widescreen camera framing.

## Toggle and restart behavior to implement

The intended game-facing option is a **Genocide City Layout** selector with two values: `Normal` and `S2 W.S.I.R.`. Changing the value should only update the selected profile; it must not mutate the active stage underneath the player. Apply it on an explicit **Restart Stage** action (or after leaving and re-entering the stage):

1. Save the selected profile (`normal` or `wsir`) in the project's supported options storage.
2. On restart, resolve the selected profile before loading stage geometry.
3. Reset player position, camera, objects, hazards, timers, and checkpoint state to that profile's start state.
4. Load the selected layout and its matching collision/visual data as one coherent stage version.
5. If the profile changed while already in the stage, show that a restart is required rather than silently swapping geometry.

**Not wired yet:** the current project entry script only initializes the emulator call frame and advances emulation. Do not add guessed Lemonscript calls or claim that this selector is live until a supported stage injection/loading interface and restart API are confirmed.
