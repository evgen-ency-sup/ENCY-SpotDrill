# SpotDrill for ENCY 3

**Spot drilling to a fixed depth from the real material top — workpiece or part surface — for every hole of a job assignment.**

SpotDrill adds the **Spot drilling** operation to the **Holes** group of ENCY 3 and an **Apply spot levels** button to its **Job assignment** tab. One click sets the top and bottom of every assigned hole so that the spot goes **Spot depth** (0.5 mm by default) below the material. Calculation, simulation and NC output stay native ENCY.

A new **Spot drilling** operation starts with the **8mm Spot drill** of the standard tool library.

## Current version: 0.1.0-preview.6

A preview for manual testing. See the [Changelog](CHANGELOG.md) and the [Release notes](RELEASE_NOTES.md).

## How it works

Choose the source of the top in **Spot from**:

- **Workpiece** — the operation's stock, i.e. the rest material before this operation. Without previous operations the setup's initial stock is used. If the rest stock is not built yet, the command asks to simulate the previous operations and writes nothing.
- **Part model** — the part surface at the hole entry along the hole axis:
  - chamfers, countersinks and counterbores are spotted from the outer surface;
  - if there is no flat area around the hole (shaft, yoke ear, slope), the top is taken from the hole edge on the hole axis — on a cylinder crest this is exactly the crest; on a dome the spot goes deeper by about r²/(2R);
  - **Model allowance** of any sign: positive raises the spot top above the part along the hole axis, negative lowers it into the material.

For each hole SpotDrill writes manual levels: top = the found surface, bottom = top − **Spot depth**, drill tip compensation off. **Feed distance** only sets where the working feed starts.

Every hole uses its own axis, so inclined 3+2 directions work. A hole inverted by hand is spotted from the chosen side.

Without a selection, suitable rows are replaced in one batch in their original order. Rows that cannot be spotted stay unchanged; the warning lists each by name with the reason (up to 20 names in the window, the full list in the log). With a selection, the selected rows are edited in place. Replaced rows no longer follow their model faces — reassign the holes after changing the model.

## Default tool

A new **Spot drilling** operation gets the **8mm Spot drill** (No. 137, 90°) of the standard tool library `ToolKit.db` instead of the drill ENCY picks for hole machining. The tool is added to the project once; later Spot drilling operations use the same project tool. You can change the tool of any operation as usual.

The tool is left as it is when a project is opened, when the operation already has a spot or center drill, and when the operation already has holes (for example, a copy). If the standard tool library is missing, ENCY's own choice stays and the reason is written to the log.

## NC formats

- **LongHand** (default) and **Canned cycle**: G81 for **Spot drilling**, G82 for **Spot drilling with dwell**.
- For holes of several directions in a canned cycle, turn on **Use holes coordinate system** and turn off **Local coordinate system**, as for native drilling; otherwise ENCY stops the calculation.

## Install or update

1. Save your work and close ENCY.
2. Install `SpotDrill.dext` through **Extensions → Manage → Install from file**. Do not open the `.dext` by double-click: that may start a different ENCY build.
3. Restart ENCY.
4. In a Holes group create **Spot drilling** (it starts with the 8mm Spot drill), assign holes, choose **Spot from**, then press **Apply spot levels** on the **Job assignment** tab and **Calculate**.

## Limitations

- 3-axis and 3+2 machining. Robots are rejected. TCP reaches holes only through the machine default; the depth is the same — check NC output with your postprocessor.
- Reachability of a pose is not pre-checked; unreachable directions are left to native Calculate.
- On hundreds of holes with rejected rows Apply takes 15–30 s.
- The Workpiece mesh is limited to 1 million triangles.
- Check all rows before Calculate: rows left with native levels may drill to full depth.
- Try it on a project copy first.

See [Compatibility](COMPATIBILITY.md) for host and distribution details.

## Support and feedback

Report problems or request improvements through [GitHub Issues](https://github.com/evgen-ency-sup/ENCY-SpotDrill/issues). See [Support](SUPPORT.md) for what to include.
