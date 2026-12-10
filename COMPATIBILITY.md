# SpotDrill - Compatibility

- Windows x64, .NET 10 desktop runtime.
- ENCY 3 with job-assignment extension buttons. Built with EncySoftware.CAMAPI.Sdk.Net 3.0.22 and tested on the ENCY 3 release build of 22.11.2026 (SDK 3.0.22). Older builds without these buttons do not show **Apply spot levels**.
- Installation and updates require an ENCY restart.
- The package carries the SDK stamp of the build machine's CAM license 461803; operation on other licenses has not been verified. Do not remove or bypass the stamp.
- Operation type `SpotDrillingOp`; extension roles `SpotDrill.JobAssignment` and `SpotDrill.DefaultTool`; log folder `%APPDATA%\ENCY SOFTWARE\SpotDrill\logs`.
- The default tool comes from the standard tool library `Libraries\Tools\Examples\ToolKit.db` (tool No. 137, 8mm Spot drill). It was checked on ENCY 3.4.1.
- The code of release 0.1.0 was checked by hand in ENCY 3.4.1.

