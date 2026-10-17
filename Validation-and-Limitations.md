# Validation & Limitations

## Evidence dashboard
| Record | Supports | Does not establish |
| --- | --- | --- |
| Team report | Historical feature, architecture and data-model descriptions | Current runtime behaviour or independent assessment |
| Archived commit log | Specific tasks and attribution | Current source availability |
| APK archive | A packaged Android build exists | Successful installation or live functionality |
| Video/Figma links | Original review entry points | Current external access permissions |

## Documentation checks
The repository tree and original report were inspected. ZIP contents were checked and app-debug.apk was present. Repository-relative Markdown links and code-fence balance were checked. Application execution, installation, live backend and external media access have not been tested. No automated test-suite or CI result is claimed.

## Prototype limitations
- University prototype rather than a production dating service.
- Sleep is inferred from device usage, not measured directly.
- Sensor availability, permissions and missing data affect activity categories.
- The report documents implementation and team self-evaluation, not real-world matching accuracy or user outcomes.
- Historical test-account details are not maintained access instructions.

## Privacy and security boundary
The design involves profile, location and device-usage information. Android permissions do not by themselves establish privacy compliance or security. A future live demo should review cloud access rules, use approved demo data and explain collection.

## Follow-up work
Confirm external links; identify a device/Android version; test installation and cloud connectivity; prepare source/setup instructions where permitted; and evaluate matching quality. These are future checks. No Sprint histories, acceptance-test results or retrospective outcomes are reconstructed without supporting records.


---
[Wiki Home](https://github.com/Lachie-Xing/TrueMatch-Dating-App/wiki) · [Repository overview](https://github.com/Lachie-Xing/TrueMatch-Dating-App/blob/main/README.md)
