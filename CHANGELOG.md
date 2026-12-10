# Changelog

## 0.1.0 - 2026-12-10

- First release: the code of 0.1.0-preview.6 without changes; that code was checked by hand in ENCY 3.4.1.

## 0.1.0-preview.6 - 2026-12-09

- Default tool: a new Spot drilling operation gets the 8mm Spot drill (No. 137) of the standard tool library instead of the hole machining drill. The tool is added to the project once and shared by later Spot drilling operations.

## 0.1.0-preview.5 - 2026-12-06

- Part model: holes on rounded or inclined surfaces are no longer rejected — the top is taken from the hole edge on the hole axis.
- Model allowance accepts negative values: the spot moves along the hole axis into the material.
- Unexpected failures show a short message; details go to the log.

## 0.1.0-preview.4 - 2026-12-05

- Canned cycle NC format (G81/G82) for Spot drilling and Spot drilling with dwell; LongHand stays the default.

## 0.1.0-preview.3 - 2026-12-05

- 3+2 without TCP: each hole uses its own axis. Rejected rows stay unchanged and are listed by name. Holes inverted by hand are spotted from the chosen side.

## 0.1.0-preview.2 - 2026-12-02

- Workpiece uses the rest stock before the operation; the command asks to simulate previous operations when the rest stock is not built.

## 0.1.0-preview.1 - 2026-11-30

- First preview: 3-axis spot levels from the workpiece or the part model, replacing job-assignment rows in one batch.
