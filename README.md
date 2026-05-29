# Langy

Langy is a small Windows app for practising Finnish verb conjugations.

Download the latest release from the **Releases** page, unzip it, and run
`Langy.exe`.

## Screenshots

### Main Menu

Choose a tense, start a drill, view progress, view available verbs, or add
your own verbs.

![Main menu](screenshots/main-menu.png)

### Drill

Practise one verb at a time. Missed words come back soon, and mastered words
are tracked during the session.

![Drill screen](screenshots/drill.png)

### Add A Verb

Add your own verbs with the Finnish infinitive, English meaning, and four
minä-form conjugations.

![Add verb screen](screenshots/add-verb.png)

### Progress

Review tracked verb and tense combinations, sorted so weak areas are easy to
spot.

![Progress screen](screenshots/stats.png)

## Features

- Finnish verb drills across present, perfect, imperfect, and conditional forms.
- Progress tracking that makes difficult words appear more often.
- User-added verbs saved locally.
- Current-session verb list.
- Self-contained Windows build. No separate .NET install required.

## Download

Go to **Releases** and download:

```text
Langy-v0.1.0-win-x64.zip
```

Unzip it, then double-click:

```text
Langy.exe
```

## Windows Warning

Langy is not code-signed yet. Windows SmartScreen may show a warning the first
time you run it. If you trust the download source, click **More info**, then
**Run anyway**.

## User Data

Langy stores your local data here:

```text
%APPDATA%\Langy\progress.json
%APPDATA%\Langy\user_verbs.json
```

Deleting `progress.json` resets progress. Deleting `user_verbs.json` removes
verbs you added yourself.

## Requirements

- Windows 10 or later
- 64-bit Windows
