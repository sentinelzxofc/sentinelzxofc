# Modern Desktop UI

A stunning, modern desktop application built with **Rust** and **Slint** — featuring a dark-themed dashboard interface with smooth animations, interactive components, and a polished design.

![Rust](https://img.shields.io/badge/Rust-1.94+-orange?style=flat-square&logo=rust)
![Slint](https://img.shields.io/badge/Slint-1.15.1-blueviolet?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey?style=flat-square&logo=linux)

## Features

- **Dark Theme** — Beautiful dark color palette with purple accent colors
- **Sidebar Navigation** — Animated sidebar with icon-based navigation and hover effects
- **Dashboard** — Stat cards, bar charts, activity feed, and project tracking
- **Analytics** — Performance metrics with progress bars, revenue charts, and traffic sources
- **Messages** — Conversation list with status indicators
- **Settings** — Toggle switches, profile section, appearance and notification preferences
- **Smooth Animations** — Hover effects, transitions, and animated progress bars
- **Modern Components** — Cards, buttons, search bar, toggle switches, chart bars, badges

## Screenshots

The application includes 4 main pages:

| Page | Description |
|------|-------------|
| Dashboard | Overview with stat cards, weekly chart, activity feed, and active projects |
| Analytics | KPIs, revenue by channel, performance metrics, and traffic sources |
| Messages | Conversation list with avatars and status indicators |
| Settings | Profile, appearance, notifications, and security toggles |

## Prerequisites

- **Rust** 1.85+ (with Cargo)
- **Linux** with the following system libraries:

```bash
sudo apt install pkg-config libfontconfig1-dev libxcb-render0-dev \
  libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libwayland-dev
```

## Build & Run

```bash
# Clone the repository
git clone https://github.com/sentinelzxofc/sentinelzxofc.git
cd modern-desktop-ui

# Build and run
cargo run
```

## Project Structure

```
modern-desktop-ui/
├── Cargo.toml          # Dependencies (slint, slint-build)
├── build.rs            # Slint build script
├── src/
│   └── main.rs         # Rust entry point
└── ui/
    └── app.slint       # Full UI definition (~1500 lines)
```

## Architecture

- **Slint DSL** — The entire UI is defined declaratively in `.slint` files
- **Component-based** — Reusable components: `StatCard`, `ProgressBar`, `ToggleSwitch`, `ChartBar`, `ActivityItem`, `ActionButton`, `SearchBar`, etc.
- **Global State** — `Theme` global for colors/spacing, `Navigation` global for page routing
- **Animations** — CSS-like `animate` blocks for smooth transitions on hover, focus, and state changes

## Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | `#6c5ce7` | Accent, active states, buttons |
| Secondary | `#a29bfe` | Secondary accent, highlights |
| Success | `#00cec9` | Positive indicators, online status |
| Warning | `#fdcb6e` | Warnings, review states |
| Danger | `#ff7675` | Alerts, errors |
| Info | `#74b9ff` | Informational elements |
| Background | `#0f0f13` | Main background |
| Card | `#22222e` | Card backgrounds |
| Sidebar | `#14141c` | Sidebar background |

## License

MIT
