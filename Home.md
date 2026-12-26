<p align="center"><img src="https://raw.githubusercontent.com/OddOmens/Plinthio/main/frontend/public/icons/logo.svg" alt="Plinthio logo" width="96" /></p>

<p align="center"><b>Plinthio is a self-hosted media server for audiobooks, manga and comics, books and PDFs, movies, TV shows and anime, in one Docker container, with an installable web app.</b></p>

<p align="center"><a href="https://github.com/OddOmens/Plinthio/releases/latest">Latest release (v1.18.0)</a> · <a href="https://github.com/OddOmens/Plinthio#readme">README</a> · <a href="https://github.com/OddOmens/Plinthio/issues/new/choose">Report a problem</a> · <a href="https://github.com/OddOmens/Plinthio/security/policy">Security</a></p>

<table><tr><td width="25%"><img src="https://raw.githubusercontent.com/OddOmens/Plinthio/main/docs/screenshots/home.webp" alt="" /></td><td width="25%"><img src="https://raw.githubusercontent.com/OddOmens/Plinthio/main/docs/screenshots/movie.webp" alt="" /></td><td width="25%"><img src="https://raw.githubusercontent.com/OddOmens/Plinthio/main/docs/screenshots/comic-reader.webp" alt="" /></td><td width="25%"><img src="https://raw.githubusercontent.com/OddOmens/Plinthio/main/docs/screenshots/phone-home.webp" alt="" /></td></tr></table>

## Where to start

- **Trying it on a Mac or Windows PC?** Install the [Plinthio Server for macOS and Windows](Plinthio-Server-App): no Docker, no command line.
- **Running it on a server or NAS?** Follow [Setup](Setup), then add your folders in [Media folders](Libraries).
- **Sharing it with family or friends?** See [Accounts and access](Accounts-and-Access) and [Away from home](Away-from-Home).
- **Reading on a Kobo, KOReader or Mihon?** [Reading apps](Reading-Apps) covers setup and what syncs.
- **Something not working?** Start with [Troubleshooting](Troubleshooting), or look up a P### code in [Error codes](Error-Codes).
- **Writing a script or contributing?** The [API](API) and [Architecture](Architecture) pages are for you.

## Every page

### Get started

| Page | Covers |
| --- | --- |
| [Plinthio Server for macOS and Windows](Plinthio-Server-App) | The app that runs the server on a Mac or Windows PC: install, first run, start at login, where data lives, updating |
| [Setup](Setup) | Installing with Docker, first-run wizard, folder layout, HTTPS, hardware transcoding, updating, rolling back, bare-metal installs |
| [Configuration](Configuration) | Every environment variable, every admin setting in the app with its default, your own settings, the account menu, the side bar and top bar, and the toolbar and card styles on Home |

### Using Plinthio

| Page | Covers |
| --- | --- |
| [Media folders](Libraries) | Media folder types and file formats, how to lay out folders, scanning, extras, missing files, metadata and artwork, health checks |
| [Reading and listening](Reading-and-Listening) | Comics and manga, PDFs, EPUBs, audiobooks, skipped volumes, mark-read-up-to-here, bookmarks, offline downloads |
| [Movies and shows](Movies-and-Shows) | Playback modes, transcoding, subtitles and audio tracks, skip buttons, pause screens, intro/credits markers, casting, title pages |
| [Live TV](Live-TV) | Live channels and the programme guide: public lists and your own playlists, kids, how playback stays safe |
| [Together](Together) | Watch parties, libraries, requests, ratings, and Recap and stats |
| [Reading apps](Reading-Apps) | Mihon (Komga API), KOReader progress sync and OPDS readers — setup and what syncs |

### Running a server

| Page | Covers |
| --- | --- |
| [Accounts and access](Accounts-and-Access) | Roles, content limits, Kids Mode, hiding titles, expiring accounts, two-factor sign-in, away from home, API keys, sessions, security at a glance |
| [Away from home](Away-from-Home) | Tailscale, a web address for guests (Caddy add-on), who can use Plinthio from where, keeping it safe |
| [Administration](Administration) | The admin panel tab by tab: Find a setting, Overview, Media folders, Health, Metadata, Kids Mode, Users, Activity, Stats, Appearance, Features, Playback, Live TV, Network, Backups, Logs; restoring backups; update notices |

### When something goes wrong

| Page | Covers |
| --- | --- |
| [Troubleshooting](Troubleshooting) | Symptoms and fixes, organised by what you see |
| [Error codes](Error-Codes) | Every P### code, what it means and what to do (generated from the server) |

### For developers

| Page | Covers |
| --- | --- |
| [API](API) | Authentication and the route reference for scripts and integrations |
| [Architecture](Architecture) | For contributors: how the code is organised, the data model, access control, conventions, tests |
| [Translating Plinthio](Translating) |  |
| [Releasing](Releasing) | Versioning and cutting a release |

### Releases

| Page | Covers |
| --- | --- |
| [Changelog](Changelog) | Every change, version by version |
| [Release records](Release-Records) | What went into each release and why |

---

<sub>This page is built from [`docs/README.md`](https://github.com/OddOmens/Plinthio/blob/main/docs/README.md) in the repository. To fix or add something, [edit it there](https://github.com/OddOmens/Plinthio/edit/main/docs/README.md); changes made in the wiki are overwritten.</sub>
