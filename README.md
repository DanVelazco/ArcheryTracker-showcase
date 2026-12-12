# ArcheryTracker

An app for archers to score their rounds, log training and follow their progress, with a dashboard for coaches. Built with Flutter and Firebase, it runs **as an Android app** and in the web browser.

> The source code is private. This repository is a showcase of the app. The interface is in Spanish.

![Home screen with 30-day summary and arrows per day](screenshots/home.jpg)

## Features

### Scoring
Tap the target to place each arrow, or type the score on a keypad. The score sheet fills in as you go.
Round types: free practice, outdoor and indoor qualification, elimination and Higher & Lower.

![Scoring a round by tapping on the target](screenshots/scoring.jpg)

### History
Every session with its score sheet, shooting conditions and impact map, with search and filters.

![History list next to the detail of a session](screenshots/history.jpg)

### Statistics
Averages, trend over time, arrows per day, distribution by scoring zone and an accumulated impact map, filtered by period, round type and distance. Statistics can be exported to PDF and CSV.

![Statistics summary cards](screenshots/statistics-1.jpg)
![Statistics charts](screenshots/statistics-2.jpg)

### Archer profile
Bow category and personal equipment: bows and arrows.

![Archer profile](screenshots/profile.jpg)

### Settings
Six color themes, light and dark. On Android, the volume buttons can drive the arrow counter.

![Theme selection](screenshots/settings.jpg)

### Also included
- Training sessions with blocks and an arrow counter
- Notes
- Coach dashboard: athlete table, groups and overall summary
- Sign-in with email or Google, with archer and coach roles
- Cloud sync

## Built with

| Area | Technology |
|---|---|
| App | Flutter (Dart): Android and web |
| Backend | Firebase Authentication and Cloud Firestore, with security rules |
| Charts | fl_chart |
| Export | PDF and CSV |
| Quality | Automated tests |

---

*This README was written with the help of AI.*
