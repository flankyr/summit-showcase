<img src="images/icon.png" width="96" alt="Summit app icon: a black peak with an orange sun behind it">

# Summit

**A cross-platform progress journal that fills itself in.** Summit reads steps, distance, sleep and workouts from Apple Health and Android Health Connect. It turns them into goals, streaks and trends, next to a short daily reflection.

> This is a showcase. The app's source code is private while we prepare it for the app stores.

![Three Summit screens: Today, an expanded sleep tile, and the Progress chart](images/screens.jpg)

*Sample data. These screens show an earlier design; the app has since had a visual refresh.*

## What it does

- **Automatic tracking** from Apple Health (iOS) and Health Connect (Android)
- **Custom stats** for things no sensor sees, such as reading or studying, with reminders
- **Trends** that compare your pace with the period before, plus streaks and goals
- **Works offline**, with optional cloud backup
- **Your layout:** reorder the Today screen around what matters to you

## How it's built

```mermaid
flowchart LR
    A[Apple Health] --> P
    B[Health Connect] --> P
    P[Provider interface<br/>one shared data model] --> S[Sync engine]
    S <--> L[(On-device store)]
    S <--> R[(Supabase<br/>PostgreSQL)]
    L --> U[Today, Progress<br/>and Journal screens]
```

| Layer | Technology |
|---|---|
| App | React Native, TypeScript |
| Health data | HealthKit, Health Connect |
| On-device storage | AsyncStorage |
| Cloud | Supabase (PostgreSQL) with row-level security, so users can only reach their own rows |
| CI/CD | GitHub Actions |

## The interesting problem: syncing without losing data

Phones lose signal halfway through a sync. If the app has already recorded "synced up to here", whatever failed to upload is skipped for good.

Summit follows one rule: **the bookmark only moves after every upload has succeeded.** If an upload fails, the next sync starts from the same place. Repeating work is safe because the same record updates its existing row instead of adding a duplicate.

[Read how the sync engine works →](docs/sync-engine.md)

## Testing

- More than 170 automated tests, including the failed-upload case above
- Every push runs type checks, linting and the tests, then builds an Android release
- iOS builds are checked on a cloud Mac when native code or dependencies change

## Who made it

Built by [Usmaan Aslam](https://github.com/flankyr), a first-year Computer Engineering student at the University of Toronto, with a co-founder.

We built it with an AI-assisted workflow. Most of the code was written with Claude, an AI coding assistant, under our direction.

## Rights

© 2026 Usmaan Aslam and co-founder. All rights reserved. This repository is for viewing only and isn't open source.
