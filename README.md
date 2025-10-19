# YTime

A simple, privacy-focused time tracker that works entirely in your browser.

![Screenshot](screenshots/desktop-2.png)

I created YTime because existing time tracking solutions were either too complex, required accounts, or sent data to external servers. YTime is designed for people who want a straightforward tool that respects their privacy and works immediately without setup.

## Features

### Core

- Track work and break time with intuitive controls
- Pause and resume sessions
- Optional text input for current task description
- Live timer with editable time segments
- Manual time adjustments with intuitive time deltas support (e.g. you can click "add time" and enter "1h 15m")

### Data Management

- Complete activity log with editing capabilities
- Export history to CSV format
- Daily work/break time totals
- All data stored locally in your browser

### User Experience

- No registration, accounts, or setup required
- Multiple color themes including dark mode
- Customizable fonts and ticking sounds
- Responsive design: works on desktop, tablet, and mobile

### Privacy & Portability

- Your time tracking data stays on your device
- Can be downloaded as a single HTML file
- Self-contained with minimal external dependencies
- Open source (MIT license)

## Quick Start

1. Visit [ytime.app](https://ytime.app)
2. Click "Work" to start tracking
3. Add an optional task description
4. Click "Break" to start a break
5. You can also add an optional description of the break reason
6. Use "Pause" to pause the timer
7. Edit the timer value by clicking on the time segments: you can enter digits from keyboard or use a mouse wheel
8. Use "Add time" or "Sub time" buttons to adjust the timer value as well (they are displayed on hover of the timer)

## Offline Usage
YTime can run completely offline:

1. Download the ytime.html from GitHub Releases or just Save the page (Ctrl+S / Cmd+S) to download the HTML file from ytime.app website
2. Open the saved file in any browser
3. Your time tracker works without internet connection
4. Use export/import to transfer data between online and offline versions

## Privacy

- All time tracking data stays in your browser's local storage
- Analytics: We use basic privacy-focused Umami analytics
- Offline version from GitHub Releases: Contains no analytics and is completely private
- Offline version downloaded from [ytime.app](https://ytime.app) by Ctrl+S / Cmd+S: Analytics likely won't work due to browser security restrictions

### What analytics is collected?

We collect only basic metrics like page views, referrers and basic device information.

## Contributing

Contributions are welcome! This project aims to stay simple and dependency-free.

## License

MIT License - use it however you'd like.
