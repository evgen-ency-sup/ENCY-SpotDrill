# SpotDrill 0.1.0-preview.6

Install `SpotDrill.dext` through **Extensions → Manage → Install from file**, then restart ENCY 3.

- **Default tool.** A new **Spot drilling** operation gets the **8mm Spot drill** (No. 137, 90°) of the standard tool library instead of the drill picked for hole machining. The tool is added to the project once; later Spot drilling operations use the same project tool.
- The tool is not changed when a project is opened, when the operation already has a spot or center drill, or when it already has holes (a copy). Without the standard tool library ENCY's own choice stays; the reason goes to the log.

Quick check: in a new project create **Spot drilling** — the Tool tab shows **8mm Spot drill**, Ø8. A second Spot drilling uses the same tool, and the project tools list has it once.

Works for 3-axis and 3+2, LongHand and canned cycles G81/G82. This is a preview: try it on a project copy first. The package carries the build machine's license stamp; compatibility with other licenses has not been verified.

Feedback: [GitHub Issues](https://github.com/evgen-ency-sup/ENCY-SpotDrill/issues).
