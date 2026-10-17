# System Architecture & Data

```mermaid
flowchart TD
 A["Android client: UI and sensor tracking"] -->|"Authentication"| B["Firebase Authentication"]
 A <-->|"Profiles, activity, chats and invitations"| C["Cloud Firestore"]
 C -->|"Behaviour data"| D["Backend scoring and matching"]
 D -->|"Calculated scores"| C
```

The Android client collects behavioural signals and presents user journeys. Firebase handles identity and shared storage. A separate backend retrieves behavioural data, computes scores and writes results back for the client to display. The report describes repository-based data access and an MVVM authentication flow. Background tracking services handle sensing separately from UI interactions.

## Technical highlights
| Component | Documented approach |
| --- | --- |
| Android UI | Java-based interface work, XML layouts, ConstraintLayout, RecyclerView and Material components |
| Identity and data | Firebase Authentication, Cloud Firestore, repositories and real-time listeners |
| Mobile sensing | Step counter, location, usage statistics, camera-based QR and a sleep proxy |
| Background processing | Shared tracker-service patterns, scheduled updates and wake-lock coordination |
| Matching | Normalised behavioural categories and backend scoring/similarity calculations |
| Interaction design | Figma, light/dark themes and visible invitation states |

## Firestore data model
The report's appendix describes these historical logical entities, rather than a verified live schema.
| Entity | Purpose |
| --- | --- |
| users | Profile information and normalised activity categories |
| likes | Liker, liked user and timestamp |
| matches | Participants, active flag and timestamp |
| chats | Participants, last message, timestamp and unread state |
| dates | Time, location, participants, invitation status and associated chat |

The date lifecycle includes pending, accepted, declined, expired and checked-in states. The report describes Firestore transactions/listeners supporting state changes.

## Data interpretation
Sleep is inferred from usage patterns, not directly measured. Permissions and sensor availability affect collected signals. Missing measurements are distinct from measured zero values; see the [contribution case study](https://github.com/Lachie-Xing/TrueMatch-Dating-App/wiki/Personal-Contribution).


---
[Wiki Home](https://github.com/Lachie-Xing/TrueMatch-Dating-App/wiki) · [Repository overview](https://github.com/Lachie-Xing/TrueMatch-Dating-App/blob/main/README.md)
