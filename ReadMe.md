
# GurungHub

**A Web-Based Indie Game Publishing and Instant-Play Platform**

GurungHub is a final-year academic project focused on building a web-based platform where independent game developers can publish browser games and players can discover and play them instantly without downloading or installing desktop software.

The platform aims to provide a central place for game publishing, discovery, browser-based gameplay and community interaction.

## 1. Project Overview

GurungHub connects two main groups:

- **Developers:** Publish and manage their browser-based games.
- **Players:** Discover games, explore categories and play supported games directly through their web browsers.

Administrators oversee platform activities, including developer management, game approval and user moderation.

Games will be hosted as browser-compatible HTML5/WebGL builds and launched through sandboxed iframes.

## 2. Main Features

The following features describe the intended project scope. Planned features should not be considered completed until implemented and tested.

### Current Development Status

- Basic Laravel backend project setup.
- Basic React and Vite frontend setup.
- Initial repository structure established.
- PostgreSQL database configuration and initial ERD preparation in progress.

### Planned Features

**Authentication and User Management**
- Player and Developer registration.
- Login and authentication using Laravel Sanctum.
- Role-based access for Player, Developer and Admin.
- Separate Admin account creation and management.

**Game Publishing**
- Developer game uploads and management.
- Game cover images and screenshots.
- HTML5/WebGL game build storage.
- Admin review and approval before publication.

**Game Discovery and Playback**
- Browse published games.
- Game categories and game detail pages.
- Search and game discovery.
- Instant browser-based gameplay through sandboxed iframes.

**Community**
- Game ratings and reviews.
- Favourites.
- Comments.
- Developer profiles.

**Administration and Insights**
- Developer and user management.
- Game moderation and approval.
- Platform statistics and dashboard.
- Advanced search and reporting.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Frontend build tool | Vite |
| Frontend styling | Tailwind CSS (planned integration) |
| Backend | PHP and Laravel |
| Backend authentication | Laravel Sanctum (planned integration) |
| Database | PostgreSQL |
| Game format | HTML5 / WebGL |
| Game execution | Sandboxed iframe |
| Dependency management | Composer and npm |
| Version control | Git and GitHub |

The frontend and backend are maintained as separate applications.

## 4. Repository Structure

```text
GurungHub/
│
├── backend/
│   ├── app/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   │   ├── factories/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── public/
│   ├── resources/
│   ├── routes/
│   ├── storage/
│   ├── tests/
│   ├── composer.json
│   ├── composer.lock
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── docs/
│   └── Project documentation (to be added)
│
├── .gitignore
└── README.md
```

## 5. Development Plan

Development is divided into five incremental stages.

### Increment 1 – Foundation and Core

- Project foundation and database configuration.
- User registration and login.
- Role-based access control.
- Game upload functionality.
- Initial database implementation.

### Increment 2 – Discovery and Play

- Game catalogue.
- Game detail pages.
- Game categories.
- Basic search.
- Instant browser-based game playback.

### Increment 3 – Community

- Game ratings and reviews.
- Favourites.
- Comments.
- Developer profiles.

### Increment 4 – Insights and Administration

- Advanced game search.
- Statistics dashboard.
- User and developer management.
- Game approval and moderation.

### Increment 5 – Hardening and Release

- Security improvements.
- Backend and frontend testing.
- Performance improvements.
- Technical documentation.
- Deployment preparation and release.

## 6. Prerequisites

Install the following development tools before setting up the project.

| Software | Requirement |
|---|---|
| PHP | ^8.3 |
| Composer | Compatible with Laravel 13 |
| Node.js | Version compatible with Vite 8 |
| npm | Compatible with installed Node.js |
| PostgreSQL | Supported stable release |
| Git | Latest stable version recommended |

Check your installed versions:

```bash
php -v
composer -V
node -v
npm -v
psql --version
git --version
```


## 7. Author

**Sohan Gurung**

Final-Year Project

GurungHub – Web-Based Indie Game Publishing and Instant-Play Platform.

---

*This project is under active development. Features and documentation will be updated as development progresses.*
