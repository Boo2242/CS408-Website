# Pikmin Bloom Helper

A full-stack Flask web application designed to help *Pikmin Bloom* players track Decor Pikmin progress, estimate mushroom battle scores and durations, manage expedition and mushroom timers, explore nearby Decor Points of Interest (POIs) on an interactive map, and connect with friends.

## Features

- **Decor Pikmin Tracker (`/tracker`)**:
  - Track collection status (`Missing`, `Seedling`, `Plucked`, `Decor`, and `Rare` when available) across official and custom categories.
  - Visual gold and bronze border highlights for completed and rare decors, automatic scroll position preservation across status updates, and full custom category management (create, edit with custom sprite URLs, and delete).
- **Mushroom & Flower Calculators (`/calculators`)**:
  - Estimate mushroom battle score, star rating (`★☆☆☆` to `★★★★`), total HP, and exact battle duration based on mushroom type (Regular & Special/Elemental), size (`Small`, `Normal`, `Large`, `Giant`), and squad strength.
  - Create a countdown timer directly from any mushroom calculation with one click.
  - Convert target flowers planted into estimated petals needed ($\lfloor \text{flowers} / 20 \rfloor$).
- **Timers & Expeditions (`/timers`)**:
  - Create, monitor, and dismiss real-time countdown timers for mushroom battles, fruit expeditions, and seedling expeditions.
  - Includes browser desktop notifications and a repeating Web Audio celebratory chime upon completion.
- **Interactive Detector Radar Map (`/map`)**:
  - Built with Leaflet.js and OpenStreetMap/Overpass API data.
  - Click anywhere on the map or drag the radar marker to scan a 100-meter detector radius, view available decor categories in the zone, search/jump to cached locations, and sync nearby POI data.
- **Account Management, Privacy & Friends (`/account`, `/users/search`, `/friend/tracker/<friend_id>`)**:
  - Account registration with strong password validation (15+ characters, no spaces, uppercase, lowercase, digit, and special character) and hashed password storage.
  - Profile customization with preset Pikmin avatars or validated `http://` / `https://` custom image URLs.
  - Public/private profile toggle, user search, friend requests (send, accept, deny), friend decor statistics, read-only collection viewing for public friends, and permanent account deletion with cascade cleanup.

## Tech Stack

- **Backend**: Python, Flask, Flask-Login, Flask-SQLAlchemy, Werkzeug
- **Database**: SQLite locally (`sqlite:///local.db`), PostgreSQL in production (AWS EC2)
- **Frontend**: Jinja2, Bootstrap 5, Leaflet.js, Vanilla JavaScript
- **Testing & CI**: `pytest` with an isolated temporary SQLite fixture (`tests/conftest.py`), GitHub Actions (`.github/workflows/ci.yml`)
- **Deployment**: AWS EC2, Gunicorn, Nginx

## Project Structure

```text
CS408-Website/
├── app.py                  # Main Flask application, SQLAlchemy models, and routes
├── decor_data.py           # Official Pikmin pools and Wiki decor image mappings
├── decor_mapping.py        # OpenStreetMap tag-to-Pikmin decor category mappings
├── requirements.txt        # Python dependencies
├── start.sh                # Local startup script
├── deploy/
│   └── deploy.sh           # AWS EC2 deployment script
├── static/
│   └── images/             # Pikmin, seedling, fruit, and mushroom icons
├── templates/
│   ├── _navbar.html        # Shared Bootstrap 5 responsive navigation bar
│   ├── index.html          # Landing page
│   ├── login.html          # User login page
│   ├── register.html       # User registration page
│   ├── account.html        # Profile, friends, privacy, and account settings
│   ├── user_search.html    # Player search and friend request page
│   ├── tracker.html        # Interactive Decor Pikmin tracker
│   ├── edit_category.html  # Custom decor category editor
│   ├── friend_tracker.html # Read-only friend decor collection viewer
│   ├── calculators.html    # Mushroom battle and flower-to-petal calculators
│   ├── timers.html         # Live expedition and mushroom countdown timers
│   └── map.html            # Leaflet Detector Radar map and Overpass POI sync
└── tests/                  # Automated pytest test suite