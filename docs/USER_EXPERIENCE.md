# 🎬 The user experience, and what can be changed

This is the map of the front door. It covers Homarr, Authentik, Wizarr, Seerr, and Tautulli: the places a person sees before they press play. Plex Media Server itself stays out of this work. Its libraries, users, and transcoder are not changed from here.

An agent on this host can read and change all of the pieces below. The containers are local, the databases are on disk, and the Compose files are in this repo. Nothing in this document needs a browser session to start. A visual check of the login pages still belongs at the end of any branding change.

The inventory was taken on 2026-10-16. Live databases drift. Read them again before editing.

`docs/SSO_LIMITS.md` is the sign-in model. The visitor presses Login with Plex. Apps that already speak Plex stay on Plex. Authentik is only the bridge for apps that cannot, and that bridge already shows the Plex button. Vaultwarden is outside this work.

## The short version

Yes. Homarr, Authentik, and Wizarr can be finished from this machine, and so can the rest of the visitor path that is not the Plex server.

What is already working:

* Homarr is the site at the apex, and it signs people in through Authentik with OpenID Connect.
* Authentik guards Sonarr, Radarr, Prowlarr, SABnzbd, NZBFast, Profilarr, and the Wizarr admin page with ForwardAuth.
* Wizarr, at `invites`, is how a new person is invited. The guest accepts a Plex share there. The admin page is where that invite is created.
* Seerr is the request desk at `request`. It talks to Plex, Sonarr, and Radarr on its own.

Who can open what is written in `docs/SSO_LIMITS.md`. The short form, from the live bindings:

* A Wizarr invite shares the Plex libraries and creates the Seerr account, with request and auto-approve. After that, `media-users` gets Homarr's `Member` board (Plex and Request) the first time that person presses Login with Plex.
* `media-power-users` also gets Sonarr and Radarr, as the full admin of those two, and Homarr's `Media-Power` board.
* Authentik `admin` gets the Wizarr admin page, which is where invites are created, plus Prowlarr, SABnzbd, NZBFast, and Profilarr.

What is still unfinished:

* Scrutiny is a Homarr tile for a service that is not running. The other deployed web apps are on the admin boards. NZBFast, Authentik, and Vaultwarden are tiles there, and they are not on Member or Media-Power.
* `media-admins` exists only in Homarr. Authentik's `admin` and `authentik Admins` are not Homarr groups, so Homarr ignores those names.
* The name Tecsharp Media is on a few titles. The login pages, icons, and Seerr still look like the stock products.
* A new Wizarr invite has not been accepted since the Seerr connection was turned on, so that create has not been watched on a real guest.

## Where each piece lives

| Piece | What a visitor hits | Where the truth is | How to change it |
| --- | --- | --- | --- |
| Homarr | `https://tecsharp.com` | `/data/appdata/homarr/db/db.sqlite` and `apps/homarr.yml` | Homarr's API on port 7575, or a backed-up edit of the sqlite file. Theme source files live in `config/homarr/`. |
| Authentik | `https://auth.tecsharp.com` | Postgres database `authentik`, plus `/data/appdata/authentik/` | Authentik's API inside the `authentik-server` container. Proxy apps also need the embedded outpost updated. See `docs/AUTHENTIK_APP_SETUP.md`. |
| Wizarr | `https://invites.tecsharp.com` | `/data/appdata/wizarr/database/database.db` and `apps/wizarr.yml` | Wizarr's API on port 5690, or a backed-up edit of its sqlite file. Built-in login is off. Authentik locks the admin page. The invite links stay public. |
| Seerr | `https://request.tecsharp.com` | `/data/appdata/seerr/settings.json` and Postgres database `seerr` | Seerr's settings API, or `settings.json` for server settings and the `user` table for who can request. |
| Tautulli | `https://tautulli.tecsharp.com` | `/data/appdata/tautulli/config.ini` | Tautulli's config and its own API. It has no SSO today. |
| Traefik labels | the hostnames above | `apps/*.yml` | Edit the service file, then `docker compose up -d <service>`. |

Secrets stay in `.env` and in those databases. They do not get copied into git.

## Homarr

Homarr is up, on `ghcr.io/homarr-labs/homarr:latest`. OpenID Connect is on, auto-login is on, and the groups claim is requested from Authentik. Logout returns to the apex.

### Boards

Four boards exist. Dashboard and Library are titled Tecsharp Media. Member and Media-Power are the group homes.

| Board | Who can view it | Home for | Custom CSS |
| --- | --- | --- | --- |
| Dashboard | `credentials-admin` and `media-admins`, full | both of those groups, on a desktop or iPad | the Plex theme |
| Library | `credentials-admin` and `media-admins`, full | both of those groups, on a phone | the same Plex theme |
| Member | `media-users`, view | `media-users`, phone, iPad, and desktop | the same Plex theme |
| Media-Power | `media-power-users`, view | `media-power-users`, phone, iPad, and desktop | the same Plex theme |

`plex-complete.css` is only the import file. Homarr does not load the files in `config/homarr/` by itself. The CSS that visitors see is the copy stored on each board. Editing the files in git does nothing until that copy is updated too.

Each board has three layouts, and the tiles fill the grid. A phone uses 2 columns. A screen at least 768 pixels wide, which covers an iPad, uses 6 columns. A screen at least 1200 pixels wide uses 12 columns. Homarr sends a phone to the mobile home and an iPad or desktop to the desktop home. Member and Media-Power use the same board for both homes, so the layout change is what fits the screen. Admins use Library on a phone and Dashboard on an iPad or desktop. Those two boards use the same order. Dashboard also has Scrutiny.

A personal home wins over a group home. `shanehughes` still has his personal home on Dashboard and Library. `jennifergrills385` had the same override, and it is cleared, so she follows `media-users` to Member. Everyone else has no personal home. The server-wide home board is unset. When several groups have a home, the one with the lowest position wins, and `everyone` is skipped until the end. `media-power-users` sits ahead of `media-users`, so `mklebrasseur` lands on Media-Power.

Homarr's `admin` permission includes access to every board. `credentials-admin` and `media-admins` have that permission, so Shane, the local `admin` account, and `akadmin` can open Member and Media-Power as well as the admin boards. A standard member has no such permission. Her only board row is Member.

The server branding record still says the app name is Homarr, with the stock red and orange colors, no logo, and no greeting. The default color scheme in server settings is light, while the accounts are dark. That is the login and shell whitelabel, separate from the boards.

### Tiles

Dashboard and Library show Plex, Request (Seerr), Tautulli, Sonarr, Radarr, Prowlarr, SABnzbd, Profilarr, Wizarr, NZBFast, Authentik, and Vaultwarden. Dashboard also shows Scrutiny, between Wizarr and NZBFast. Member shows Plex and Request. Media-Power shows Plex, Request, Sonarr, and Radarr.

On a phone those three new tiles sit at the bottom: NZBFast and Authentik share the row, and Vaultwarden is the full-width row under them. On an iPad and on a desktop they fill one row under the tiles that were already there.

Scrutiny's Compose include is commented out, so that tile points at a service that is not running.

Decluttarr has no web UI, so it does not belong on a board. The same is true of PostgreSQL, Traefik, Watchtower, the Cloudflare DDNS helper, the Cloud SQL proxy, the Profilarr parser, and the Authentik worker. Homarr is the board itself, so it is not a tile.

### Integrations

Live integrations, with credentials stored, are Plex, Sonarr, Radarr, Prowlarr, and SABnzbd.

Missing integrations are Seerr, Tautulli, NZBFast, Wizarr, Profilarr, Authentik, and Vaultwarden. The tiles for those are links only. They do not feed widgets.

The integration permission table is empty. Homarr admin rights exist on `credentials-admin` and `media-admins` only. `media-users` and `media-power-users` can open a board and cannot be granted a widget until those permissions exist.

### Homarr groups

| Group | Members | Rights |
| --- | --- | --- |
| everyone | every account, including the local `admin` | no board of its own |
| credentials-admin | local `admin`, `shanehughes` | admin, and full access to Dashboard and Library |
| media-admins | `akadmin` | admin, and full access to Dashboard and Library |
| media-power-users | `shanehughes`, `mklebrasseur` | view Media-Power |
| media-users | `shanehughes`, `akadmin`, `mklebrasseur`, `agreen13`, `jennifergrills385`, `larissagreenaway` | view Member |

`media-admins` exists only in Homarr. Authentik will never send that group through OpenID Connect, because Authentik has no group by that name.

## Authentik

Authentik is `ghcr.io/goauthentik/server:2026.8.4`. The ForwardAuth middleware is `authentik@docker`, defined on `authentik-server`.

Plex is a login source here, and that source is enabled. Friends are allowed on it, so a Plex account that Wizarr already invited can press Login with Plex. The stage `Add to Media Users` then puts that new Authentik user in `media-users`. That stage is not the invitation. Wizarr is. This source is not a Plex server setting.

### Applications

| Application | Kind | Launch URL | On the embedded outpost | Who is bound |
| --- | --- | --- | --- | --- |
| Homarr | OIDC | `https://tecsharp.com` | no, and it should not be | `credentials-admin`, `media-users` |
| Homepagarr | OIDC | `https://tecsharp.com` | no | nobody |
| Sonarr | ForwardAuth | `https://sonarr.tecsharp.com` | yes | `media-power-users` |
| Radarr | ForwardAuth | `https://radarr.tecsharp.com` | yes | `media-power-users` |
| Prowlarr | ForwardAuth | `https://prowlarr.tecsharp.com` | yes | `admin` |
| SABnzbd | ForwardAuth | `https://sabnzbd.tecsharp.com` | yes | `admin` |
| NZBFast | ForwardAuth | `https://nzbfast.tecsharp.com` | yes | `admin` |
| Profilarr | ForwardAuth | `https://profilarr.tecsharp.com` | yes | `admin` |
| Wizarr | ForwardAuth | `https://invites.tecsharp.com` | yes | `admin` |

Policy mode on every application is ANY. One matching group is enough.

Homepagarr is a leftover. It launches the same URL as Homarr, it has no icon, and nothing in Compose refers to it.

These visitor apps are not Authentik applications:

* Seerr. Its middleware label in `apps/seerr.yml` is commented out, so Authentik never sees it. Seerr uses Plex login.
* Tautulli. No middleware, and HTTP basic auth is off, so the hostname is the only gate.
* Vaultwarden. It has its own accounts.
* Scrutiny. Not running.

Icons exist for Homarr, Sonarr, Radarr, Prowlarr, SABnzbd, Profilarr, and Wizarr under `/data/appdata/authentik/media/public/application-icons/`. NZBFast has none. An unused `overseerr.svg` is still in that folder. SABnzbd's icon file is the light variant.

### Authentik groups and people

| User | Groups |
| --- | --- |
| shanehughes | `admin`, `authentik Admins`, `credentials-admin`, `media-power-users`, `media-users` |
| akadmin | `admin`, `authentik Admins`, `media-users` |
| mklebrasseur | `media-power-users`, `media-users` |
| agreen13 | `media-users` |
| jennifergrills385 | `media-users` |
| larissagreenaway | `media-users` |

`authentik Read-only` exists and has no members. The service account for the embedded outpost is not a person.

What that means for a normal visit:

* A `media-users` member can open Homarr, and Homarr sends her to `Member`.
* A `media-power-users` member can also open Sonarr and Radarr. Inside those two apps he is the admin, because External auth has no smaller role. Homarr sends him to `Media-Power`.
* The Wizarr admin page opens for the Authentik `admin` group, which today is `shanehughes` and `akadmin`. That page is where an invite is created. NZBFast, Profilarr, Prowlarr, and SABnzbd use the same group. The invite links stay public, and that is how the guest joins.
* `media-admins` does not exist here, so it cannot be bound to anything.

Seerr has its own user list, and it is not this one. `rachelann84`, `carrie.lj`, and `kyledickson990` can request in Seerr and have no Authentik account. `akadmin` is the other way around.

### Branding

Two brands exist.

| Domain | Title | Logo, favicon, background, CSS |
| --- | --- | --- |
| `auth.tecsharp.com` | Tecsharp Media | still the stock Authentik assets, CSS empty |
| `authentik-default` | Authentik | stock, and it is the default brand |

Both brands send a successful login toward Homarr. Both still use the default authentication flow. `/data/appdata/authentik/custom-templates/` is mounted and empty. Flow text, the logo, and the background have never been replaced.

## Wizarr

Wizarr is how a new person is invited. An admin creates the invite. The guest opens the link, signs in with Plex, and Wizarr shares the Tecsharp Media libraries with that account. `DISABLE_BUILTIN_AUTH=true`, and the Traefik middleware is on, so only an Authentik `admin` can open the admin UI. The invite paths are public and do not ask for Authentik.

The connected server record is named Tecsharp Media, type Plex, internal URL `http://plex:32400`, external URL `https://tecsharp.com/web`, and it is verified. Downloads are allowed on that record. Live TV and mobile uploads are off. Server users are hidden from the Wizarr login screen.

Libraries enabled for invites are Movies (`140657961`) and TV Shows (`140657962`). The same two libraries are also stored once with no server attached. That duplicate pair is worth cleaning up when invites are next edited.

There are 20 invited users, none disabled, none with an expiry date. There is 1 invitation, and it has been used. Identity linking is empty. Expiry action is `disable`. Wizard access control is on.

One bundle exists: Mediacentarr Invite Bundle. It now has the four Plex pages, in order: "What is Plex?", "Download Plex Clients", "Tips for the best experience", and "Automatic requests". An invite left on Automatic shows those same four pages without the bundle. The button on Automatic requests opens `https://request.tecsharp.com/`. The same table still holds the stock Kavita, Emby, Jellyfin, Komga, Audiobookshelf, and RomM steps, and those are not on this bundle.

The Seerr account is not created by that button. Wizarr's Requests connection does it. The connection type is `overseerr`, the name is Requests, the server is Tecsharp Media, and the URL is `https://request.tecsharp.com`. Account creation is on. Watchlist sync is off. It stores no API key, because Seerr's Plex login is the public route and does not ask for one. Wizarr tested that URL from inside the container: Seerr answered, the CSRF handshake passed, and new Plex sign-in is on. The old settings key `overseerr_url` is still empty, and the live path does not read it.

`server_name` is Tecsharp Media. `custom_html` is empty. A local `admin` account remains in the database even though built-in login is disabled. No new invite was accepted after this connection was saved, so a brand-new Seerr user has not been watched appearing.

A corrupt database copy and a backup from 2026-08-03 sit beside the live file. Leave those alone unless a restore is the explicit ask.

Changing Wizarr's server URL or API key changes how invites talk to Plex. It does not change Plex's own settings. That key stays out of git.

## Seerr

Seerr is `ghcr.io/seerr-team/seerr:develop`. It is initialized. The application title is still Seerr, and `applicationUrl` is empty. Local login and new Plex login are both on. Partial requests are on. Default permissions are `160`, which is request plus auto-approve. CSRF protection is off. A user created by the Wizarr invite receives those default permissions. Someone who already has a Seerr account is signed in and left on the rights they already have.

It is connected to the Plex server named Tecsharp Media, and to one Sonarr and one Radarr, both by their Docker names. The Tautulli block in `settings.json` is empty.

Eight Plex users are in Seerr:

| Plex username | Seerr rights |
| --- | --- |
| shanehughes | admin |
| mklebrasseur, rachelann84, jennifergrills385, agreen13, carrie.lj, larissagreenaway, kyledickson990 | request, and auto-approve |

Those rights are Seerr's own bitmask. They are not Authentik groups. Putting Seerr behind Authentik, or matching these people to `media-users`, is a separate decision from editing quotas and the title.

## Tautulli

Tautulli is up on port 8181. Its Plex display name is Tecsharp Media. HTTP basic auth is off. There is no Authentik middleware. The admin boards still have a Tautulli tile. Member and Media-Power do not.

Guest access is on. Every shared Plex user, including `suzan507`, has `allow_guest` on. Shane remains the admin through `http_plex_admin`. A guest who signs in with Plex sees her own history. Tautulli reads watch history. Changing its config does not change the Plex server.

## What can be done

These are safe to do from this host once you say which version you want.

**Homarr**

* Add, remove, and rearrange tiles, and drop the Scrutiny tile while that service is off.
* Add Seerr, Tautulli, NZBFast, Wizarr, and Profilarr integrations, then grant them to the right Homarr groups.
* Set a home board per group, including a mobile home board.
* Put the Plex theme on the server branding record, not only on the boards, and set the app name, greeting, logo, and favicon.
* Keep `config/homarr/*.css` and the board CSS copies in step.

**Authentik**

* Create the missing group, or stop using `media-admins` in Homarr and bind the real Authentik groups.
* Bind each application to the groups you choose. Wizarr can stay admin-only, or open up to whoever should send invites.
* Add Seerr and Tautulli as proxy applications, with the middleware label and an outpost update, if they should use the same login.
* Remove Homepagarr.
* Replace the brand logo, favicon, background, and CSS, and fill `custom-templates` if the flow wording should change.
* Add the missing NZBFast icon and replace the light SABnzbd icon.

**Wizarr**

* Accept one real invite and confirm the new Plex user appears in Seerr with request and auto-approve. The connection test passed. That create has not been watched.
* Fill `custom_html` so the invite pages say Tecsharp Media.
* Clean the duplicate library rows.
* Create invitations and choose Movies, TV Shows, download permission, and expiry.

**Seerr**

* Rename the application, set `applicationUrl`, and adjust quotas, partial requests, and who is admin versus who can request.
* Connect Tautulli.
* Leave it on Plex login, or put it behind Authentik. Those are different end states.

**Tautulli**

* Guest access for shared Plex users is already on. Leave HTTP basic auth off, and leave Authentik off this hostname, so the visitor stays a Plex user.
* Set the base URL and any newsletter options.

**Compose**

* The middleware label, the host rule, and a restart of that one service. The Authentik provider, the group binding, and the outpost selection still happen in Authentik after the label exists. `docs/AUTHENTIK_APP_SETUP.md` is that procedure.

## What stays out

* Plex library settings, Plex sharing, the transcoder, NVIDIA, and the Plex database. Wizarr and Seerr may keep using the Plex connection they already have.
* Guessing a new group policy. The tables above are the current policy. A change waits until you name the group and the app.
* Writing secrets, tokens, or `.env` into git.
* Restoring the August 2026 Wizarr backup unless you ask for that restore.
* Raw SQL as the first edit. Homarr, Authentik, and Wizarr are running. The API is the path that reloads the outpost, the boards, and the invite flow. A sqlite or Postgres edit gets a file copy first, and only when the API cannot do that one thing.
* Enabling Scrutiny, Vaultwarden SSO, or Decluttarr as part of this visitor work unless you ask. Scrutiny is a dead tile. Vaultwarden is a password vault. Decluttarr has no page.

## How a change is made

1. Read the live rows again. This file is a snapshot.
2. Copy the sqlite file, or note the Authentik application slug, before the edit.
3. Change one surface. A Homarr tile, an Authentik binding, a Wizarr step, or a Seerr title.
4. When the change is a new proxy app, do all three: the Traefik middleware label, the Authentik provider and group binding, and the embedded outpost selection. Then `docker compose up -d` for that service.
5. When the change is Homarr CSS, update the file in `config/homarr/` and the `custom_css` stored on the board.
6. Check the visit without a screenshot-only look: signed out, signed in as a `media-users` account, and signed in as an admin. Confirm the other apps that share the group still open or still refuse as intended.
7. Leave Plex Media Server settings untouched.

Tell me which of those unfinished items you want first. Group bindings, the missing apps, and the Tecsharp Media whitelabel are three separate passes, and they can be done in that order.
