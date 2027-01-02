Songbook
========

[![Tests](https://github.com/kawane/songbook/actions/workflows/tests.yml/badge.svg?branch=master)](https://github.com/kawane/songbook/actions/workflows/tests.yml)
[![Join the chat at https://gitter.im/kawane/songbook](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/kawane/songbook)

Songbook is an extremely simple server to store, search and display songs with chords and lyrics on your own server.
It sets you free from web sites full of distracting animations, so you can focus on the song.

It's fast and simple. There is no user management: reading is public, and writing is for the administrator,
signed in through a shared login in front of songbook or with a local key.

See it live: [songbook.llgmusic.net](https://songbook.llgmusic.net).


Quick start
-----------

You need [Docker](https://docs.docker.com/get-docker/). Build the image from this repository:

```sh
git clone https://github.com/kawane/songbook.git
cd songbook
docker build --pull -t songbook .
```

`--pull` fetches the latest Java base image, which is how security fixes of the JDK reach the server.

Run it, with the songs and the data kept in two folders of the host:

```sh
docker run -d --name songbook -p 8000:8000 \
  -v /srv/songbook/songs:/songs \
  -v /srv/songbook/data:/data \
  -e ADMIN_KEY_LOGIN=true \
  songbook
```

Or do the same with Docker Compose, without cloning the repository. Put this `compose.yaml` in `/srv/songbook`:

```yaml
services:
  songbook:
    build:
      context: https://github.com/kawane/songbook.git
      pull: true
    image: songbook
    container_name: songbook
    restart: unless-stopped
    ports:
      - "8000:8000"
    volumes:
      - ./songs:/songs
      - ./data:/data
    environment:
      ADMIN_KEY_LOGIN: "true"
```

Then run this command in that folder, now and each time you want to update songbook:

```sh
docker compose up -d --build
```

Open <http://localhost:8000>, click *Sign In* and enter the key that the server created in
`/srv/songbook/data/administrator.key`. You can now add your first song with *New*.

The port is served in plain HTTP: on the internet, put a reverse proxy with HTTPS in front of it.


Songs
-----

A song is a plain text file: the title on the first line, `name: value` lines for the information about the song,
then the lyrics with the chords on the line above.

```
My song
artist: Me
key: G

Chorus:
G        D
La la la la la
```

The title and the `artist` are required to add a song. A line whose `name:` has no value, like `Chorus:`, starts a section.
Links in `video:`, `audio:` and `link:` are clickable.

Each song is one `.song` file in the songs folder, easy to back up or to keep in git. After changing files by hand,
rebuild the search index with *Admin*, *Reindex songs*.


Features
--------

- Full text search on all songs, also by field (`artist:Me`), and a list of artists.
- Song page made for playing: transposition, text size, show or hide chords, full screen, two columns on wide
  screens, and a toolbar that hides itself.
- Printing in black on white, with or without chords.
- Editor with chord highlighting on computers, plain text field on phones and tablets.
- Light and dark themes.
- Self-hosted assets: reading a song loads nothing from another site.

Ideas for later: [import and export of all songs](https://github.com/kawane/songbook/issues/18),
[song sets](https://github.com/kawane/songbook/issues/17),
[guitar tabs and piano chords](https://github.com/kawane/songbook/issues/19),
[themes](https://github.com/kawane/songbook/issues/9), auto scroll.


Configuration
-------------

Songbook is configured with environment variables:

| Variable | Default | Default in the Docker image | Role |
|---|---|---|---|
| `ADMIN_KEY_LOGIN` | off | off | `true` lets the administrator sign in with the key of `administrator.key`, created in the data folder on the first start |
| `USERS_URL` | none | none | Address of a shared login in front of songbook |
| `SONGS_ROOT` | `songs` in the data folder | `/songs` | Folder of the songs |
| `DATA_ROOT` | `data` | `/data` | Folder of the search index and the administrator key |
| `WEB_ROOT` | `web` | `/songbook/web` | Folder of the web pages |
| `HOST` | `HOSTNAME`, or else `localhost` | `0.0.0.0` | Address to listen on |
| `PORT` | `8080` | `8000` | Port to listen on |
| `APP_VERSION` | `dev` | `dev` | Version shown by `/api/health`, set in the image with `--build-arg APP_VERSION=...` |

Without `ADMIN_KEY_LOGIN` or `USERS_URL`, nobody can write: the server is read-only.

**Before you set `USERS_URL`**, read [Write access](doc/Getting_Started.md#write-access): songbook then trusts the
identity headers it receives, so the reverse proxy must remove them from client requests and the port of songbook
must not be reachable without the proxy.


HTTP API
--------

| Request | Access | Result |
|---|---|---|
| `GET /songs/{id}` | public | A song |
| `GET /search/{query}` | public | The songs found, or all songs without a query |
| `POST /songs/` | administrator | Adds the song sent in the body and returns its id |
| `PUT /songs/{id}` | administrator | Replaces a song |
| `DELETE /songs/{id}` | administrator | Deletes a song |
| `GET /api/health` | public | State of the server in JSON: 200 `ok` or `degraded`, 503 `down` |

The `Accept` header chooses the format: `text/html` for a page, `text/plain` or `text/song` for the source of a song
or a list of ids.

```sh
curl -H "Accept: text/song" http://localhost:8000/songs/me-my+song
```

The page `/consoleApi` of the server lets you try these requests.


Development
-----------

Songbook is a Java 25 application, with [Undertow](https://undertow.io) as HTTP server and
[Apache Lucene](https://lucene.apache.org) for the search. The web pages are plain HTML, CSS and JavaScript modules in
`src/dist/web`, without any build step. They embed the mesnos design system and the Monaco editor, see
[Updating vendored frontend assets](doc/Update_Vendored_Assets.md).

To run it without Docker, with a JDK 25 and Gradle 9 (the repository has no Gradle wrapper):

```sh
gradle installDist
WEB_ROOT=build/install/songbook/web ADMIN_KEY_LOGIN=true build/install/songbook/bin/songbook
```

It listens on <http://localhost:8080> and uses the `data` folder of the repository, which holds two sample songs.

The tests call a real server. They need Docker and Node 24, and run on every push and pull request:

```sh
npm ci
npm test
```

[AGENTS.md](AGENTS.md) describes the architecture, the access rules and what other code relies on.


License
-------

Songbook is under the Apache License 2.0, see the [LICENSE](LICENSE) file. Undertow and Apache Lucene are under the
same license.

It is a rewrite in Java of an earlier Songbook.

Thanks to Elena, and to JetBrains for [IntelliJ IDEA](https://www.jetbrains.com/idea/).
