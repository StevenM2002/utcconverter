# utcconverter

This repository serves as a hosting platform and CDN for the UTC Converter application.

## UTC Converter

A macOS menu bar application that provides bidirectional UTC time conversion with support for multiple timezones and flexible timestamp parsing.

### Installation

Download the latest version from the [Releases](https://github.com/stevenmai/utcconverter/releases) page.

### Features

- **Live UTC Clock**: Always displays current UTC time in your menu bar
- **Bidirectional Conversion**: Convert timestamps TO UTC or FROM UTC to any selected timezone
- **37 Timezone Support**:
  - Local timezone
  - Standard hour offsets (UTC-12 to UTC+14)
  - Special zones: India (+5:30), Iran (+3:30), Afghanistan (+4:30), Newfoundland (-3:30), Myanmar (+6:30), Central Australia (+9:30), Nepal (+5:45), Central Western Australia (+8:45), Chatham Islands (+12:45)
- **Flexible Timestamp Parsing**: Understands multiple timestamp formats
  - ISO 8601 / RFC3339 (2024-10-30T14:30:45Z)
  - Unix timestamps (seconds and milliseconds)
  - Various separators (:, ., /, -, space, or none)
  - Multiple date orders (dd-MM-yyyy, yyyy-MM-dd, dd-MM)
  - Both 24-hour and 12-hour formats (with/without AM/PM)
- **Quick Copy**: One-click copy of converted timestamps to clipboard
