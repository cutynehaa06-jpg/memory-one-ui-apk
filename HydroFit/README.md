# HydroFit

Flutter Android fitness app source archive.

- Brand: HydroFit — Train. Track. Transform.
- Flutter + Provider + SharedPreferences
- Demo OTP: 1234
- Build workflow: `.github/workflows/hydrofit-build.yml`
- Run it from GitHub Actions to create the `hydrofit-release-apk` artifact.

The original project ZIP is stored as ordered base64 parts in this folder and is restored by the workflow into `HydroFit/app` before building. This keeps the pre-existing repository root files intact.
