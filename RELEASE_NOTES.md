# SpotDrill 0.1.0-preview.5

Install `SpotDrill.dext` through **Extensions → Manage → Install from file**, then restart ENCY 3.

- **Part model on rounded and inclined surfaces.** When there is no flat area around a hole (shaft, yoke ear, slope), the top is taken from the hole edge on the hole axis. On a cylinder crest it is exactly the crest; on a dome the spot goes deeper by about r²/(2R). Flat areas, chamfers and counterbores work as before.
- **Negative Model allowance.** Positive raises the spot top above the part along the hole axis, negative lowers it into the material. Negative values used to be rejected.
- **Messages.** Unexpected failures show a short message; details go to the log.

Works for 3-axis and 3+2, LongHand and canned cycles G81/G82. This is a preview: try it on a project copy first. The package carries the build machine's license stamp; compatibility with other licenses has not been verified.

Feedback: [GitHub Issues](https://github.com/evgen-ency-sup/ENCY-SpotDrill/issues).
