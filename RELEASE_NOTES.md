# SpotDrill 0.1.0

First release. Install `SpotDrill.dext` through **Extensions → Manage → Install from file**, then restart ENCY 3.

SpotDrill adds the **Spot drilling** operation to the **Holes** group and an **Apply spot levels** button to its **Job assignment** tab. One click sets the top and bottom of every assigned hole so that the spot goes **Spot depth** (0.5 mm by default) below the real material:

- **Spot from: Workpiece** — the rest stock before this operation, or the setup's initial stock when there are no previous operations.
- **Spot from: Part model** — the part surface at the hole entry, including chamfers, countersinks, counterbores and holes on rounded or inclined surfaces; **Model allowance** of any sign.
- 3-axis and 3+2: every hole is spotted along its own axis; a hole inverted by hand is spotted from the chosen side.
- LongHand output and canned cycles G81/G82.
- A new **Spot drilling** operation starts with the **8mm Spot drill** of the standard tool library.

Rows that cannot be spotted stay unchanged and are listed by name. Calculation, simulation and NC output stay native ENCY.

No code changes since 0.1.0-preview.6. The installed package was checked by hand in ENCY 3.4.1: a new operation got the 8mm Spot drill, and Apply wrote levels for 57 of 57 holes. Try it on a project copy first and check the NC output with your postprocessor. The package carries the build machine's license stamp; compatibility with other licenses has not been verified.

Feedback: [GitHub Issues](https://github.com/evgen-ency-sup/ENCY-SpotDrill/issues).
