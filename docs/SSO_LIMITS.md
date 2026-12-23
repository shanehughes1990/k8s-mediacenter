# 🍿 Sign in with Plex

The person is a Plex user. The screen they should see is **Login with Plex**. Authentik is already wired that way: the default login flow's identification stage offers the Plex source, and that source is enabled. When an app cannot speak Plex itself, Authentik is the bridge, and the button on that bridge is Plex.

Apps that already speak Plex stay on Plex. Putting Authentik in front of those would add a second door and hide the Plex user the app already understands.

Shane Hughes is the server owner. He gets every admin tool. A member such as `agreen13` (agreenaway) gets Plex, Homarr, and requests, and a widget only when that widget is their own Plex data. A new person is invited in Wizarr. That invite is a Plex share of the Tecsharp Media libraries. Vaultwarden is not part of this sign-in path. The admin Homarr boards link to it. Member and Media-Power do not.

## Two doors, one button

| The app | How the Plex user gets in | Authentik |
| --- | --- | --- |
| Plex, on the web and on a TV or phone | Plex's own login | No |
| Seerr | Plex login. The app already stores that person and their request rights | No. The middleware label is already commented out |
| Tautulli | **Sign in with Plex**. The server owner is already allowed (`http_plex_admin` is on). A guest sees only their own history once guest access is on | No |
| Wizarr invite | This is how a new person is invited. The guest opens the invite link and signs in with Plex. Wizarr shares the libraries with that Plex account | No. The invite paths stay public. Authentik only locks the admin page, where the invite is created |
| Homarr | Login with Plex on Authentik. Authentik sends its group names. Homarr puts the person in the Homarr groups that already have those names | Yes. This is the link, and it is already on |
| Sonarr, Radarr, Prowlarr, SABnzbd, NZBFast, Profilarr, Wizarr admin | No Plex user exists inside these apps. ForwardAuth sends the browser to the same Login with Plex button. The group then opens or shuts the door | Yes, as the bridge |

A browser that is already signed in at plex.tv often skips the password on the next Plex button. That is the seamless part. Each Plex-native app still does its own Plex handshake. There is no single cookie that opens Plex, Seerr, and Tautulli together.

## Three kinds of people

Wizarr is how someone is invited. An admin creates the invite at `https://invites.tecsharp.com`. The guest opens that link, signs in with Plex, and Wizarr shares the libraries. That Plex account is the person from then on. Authentik does not send the invite. The groups below are what that person can open after Wizarr has already invited them.

| Kind | Group | What opens |
| --- | --- | --- |
| Standard | `media-users` | The Plex libraries from the Wizarr invite, Homarr, and requests. Homarr's home for this group is the board `Member`, and that board has two tiles: Plex and Request |
| A little more | `media-power-users` | Everything a standard member has, plus Sonarr and Radarr. Homarr's home for this group is `Media-Power`. Those two apps have no per-person role, so a person who is let through is a full admin of Sonarr and of Radarr |
| Admin | Authentik `admin` | The Wizarr admin page, which is where invites are created, plus Prowlarr, SABnzbd, NZBFast, and Profilarr, on top of whatever their other groups already open. Today that group is `shanehughes` and `akadmin` |

`agreen13` is the standard case. Her libraries came from a Wizarr invite. She signs in with Plex and lands on those libraries, on Homarr's `Member` board, and on Seerr with her request rights. Tautulli is a separate hostname. Guest access is on, so she can sign in there with Plex and see her own history. It is not a tile on `Member`.

`mklebrasseur` is the power case. He is in `media-users` and `media-power-users`. The power group has the earlier position, so Homarr sends him to `Media-Power`. He can also open `Member`. Sonarr and Radarr accept him as their admin.

Shane is the admin case, and he is also in every media group. His personal Homarr home is still `Dashboard` on an iPad or desktop, and `Library` on a phone. Both boards show Plex, Request, Tautulli, Sonarr, Radarr, Prowlarr, SABnzbd, Profilarr, Wizarr, NZBFast, Authentik, and Vaultwarden. `Dashboard` also has Scrutiny. Member and Media-Power do not show NZBFast, Authentik, or Vaultwarden.

The password box on Authentik, and Homarr's local `admin` account, stay. They are the super-admin back doors until Login with Plex has been lived in.

## What still cannot be seamless

### Homarr already takes the Plex user from Authentik

An earlier draft of this page said Homarr cannot use Plex and that the project was not adding a Plex login. That sentence was wrong for this stack. It came from Homarr's public docs, not from the running app. The running app is linked.

What is on this machine:

* Homarr's OIDC button is named Plex. Auto-login is on. The issuer is Authentik's `homarr` application.
* Authentik's profile scope for that application sends every Authentik group name in `groups`.
* On each OIDC sign-in, the running Homarr code looks at that list. It adds the person to Homarr groups that already exist under those names. It removes them from Homarr groups whose names are not in the list. The `everyone` group is kept and applied separately.
* Homarr does not create a group because Authentik has one. `admin` and `authentik Admins` are not Homarr groups, so those Authentik memberships do nothing in Homarr.
* Admin inside Homarr is a permission on a group, not a flag on the user. The groups with that permission are `credentials-admin` and `media-admins`. `media-users` and `media-power-users` do not have it.

So a person who is only in Authentik `media-users` arrives in Homarr as a user. `agreen13` is that case: Authentik group `media-users`, Homarr groups `media-users` and `everyone`, no admin permission. Nobody has to create her Homarr account by hand.

Shane is a Homarr admin because Authentik has him in `credentials-admin`, and that same name already exists in Homarr with the admin permission. He is also in Authentik `admin` and `authentik Admins`. Homarr ignores those two names.

`media-admins` exists only in Homarr. `akadmin` is in it today, and Authentik does not have that group. The sign-in code will take him out of `media-admins` the next time he signs in with OIDC, if the groups list is on the token. That removal has not been watched. The row is still there.

The password box on the Authentik flow is still present, and Homarr still has the local `admin` credentials account. Those stay on purpose. They are the super-admin back doors, and they are not how the Plex users get their groups.

Homarr widgets are a separate gap. The Plex, Sonarr, Radarr, and downloader integrations each store one server credential. A widget does not run as the signed-in Plex user. A member board can link to Plex, Seerr, and Tautulli. A live queue or now-playing widget shows the server.

### Seerr is already the right login

Seerr on `ghcr.io/seerr-team/seerr:develop` has no OpenID Connect. It does have Plex login, and the eight request accounts are Plex users. Shane is the Seerr admin. The other seven, including `agreen13`, can request and are auto-approved.

An Authentik wall in front of Seerr would throw away that Plex user. Seerr would no longer know who is asking. Leave it on Plex.

Seerr still uses one admin connection to read the server. That is how it knows the library. It is not a second login for the visitor.

The invite creates the Seerr account. Wizarr has a connection named Requests, on the Tecsharp Media server, aimed at `https://request.tecsharp.com`, with account creation on. When the guest finishes signing in with Plex, Wizarr posts that guest's Plex token to Seerr's own Plex login. Seerr creates the user when new Plex sign-in is on and the account can already see the server. Both of those are on. The new user receives Seerr's default rights, request plus auto-approve, the same `160` the current members already have. Watchlist sync stays off, so the invite does not turn the guest's Plex watchlist into a stack of requests. The old settings key `overseerr_url` is still empty. The connection is the path that runs. Wizarr's own test of it succeeded. No new invite was accepted while this was set, so no ninth Seerr user appeared.

Three requesters have no Authentik user, because they do not need one: `rachelann84`, `carrie.lj`, and `kyledickson990`. They sign in to Seerr with Plex.

### Tautulli is already the right login

Tautulli can show **Sign in with Plex**. Guest access is on. `allow_guest_access` is 1, and `allow_guest` is on for every shared Plex user, including the home user `suzan507`. The local row and Shane stay as they were: Shane is the Tautulli admin because `http_plex_admin` is on. A guest sees her own history and the libraries shared with her.

Putting Authentik in front would replace that with one shared door. Tautulli would stop knowing which Plex user arrived. The per-person history would be gone.

HTTP basic auth is a single shared password. Leave it off.

### Wizarr is the invitation

A new person joins by accepting a Wizarr invite. The admin page at `https://invites.tecsharp.com` is where that invite is created, and Authentik `admin` is the lock on that page. The guest never sees it.

The guest opens `/j/<code>` or `/join`. She signs in with Plex there. Wizarr shares the Tecsharp Media libraries with that Plex account. That share is the invitation. `/wizard`, `/static`, `/setup`, `/image-proxy`, `/cinema-posters`, `/invitation/process`, and `/plex/callback` stay public with those two, because the invite still has to finish. `/invitation/process` accepts the invite form. `/plex/callback` is the page Plex sends the browser back to. Neither one signs the visitor in as the Wizarr admin.

Wizarr does not create an Authentik user, and Authentik does not create the Plex share. The Authentik account appears later, the first time she opens Homarr and presses Login with Plex. `allow_friends` is on so Authentik accepts the Plex account Wizarr already invited. The enrollment stage `Add to Media Users` then puts that new Authentik user in `media-users`. Shane's account already exists, so that stage does not create him.

An invite left on Automatic walks the four stock Plex pages after the share, including Automatic requests. That page's button opens `https://request.tecsharp.com/`. Mediacentarr Invite Bundle now holds those same four pages, in that order, so choosing the bundle shows the same walkthrough. The one stored invitation is already used, and it is not attached to the bundle. Those pages are the tour. The Seerr account is created from the Plex sign-in itself, and it does not wait for the guest to click the button.

### The admin apps have no Plex user inside them

Sonarr, Radarr, and Prowlarr already have their own login set to External. SABnzbd and NZBFast have no people at all. Profilarr's own login gate is off (`AUTH=off` in `apps/profilarr.yml`). Its sign-in page can still render, and Authentik is the door in front of it. Login with Plex can open Sonarr and Radarr for a `media-power-users` member, and that member arrives as the full admin of those two apps. It can open the rest for an Authentik `admin`. It cannot make `agreen13` a limited user of Sonarr, and it cannot show her only her own downloads.

API keys are a side door. The *arrs, Decluttarr, and phone apps such as nzb360 call SABnzbd and NZBFast with a key. Those calls never see the Plex button.

Profilarr and its parser are one admin key. Decluttarr, Watchtower, Traefik, Postgres, and the DNS jobs have no person to sign in.

### One Plex login does not follow her onto the TV

The television and the phone sign in to Plex. They do not pass through Homarr or Authentik. That is already the seamless case for playback. Nothing on this stack can attach the Homarr session to a TV.

## What was checked, and what was not

Checked on this host on 2026-10-16:

* Authentik's default authentication flow. The identification stage has the Plex source, and the source is enabled. `allow_friends` is on.
* The Homarr OAuth provider. The profile scope is the default OpenID profile mapping, and that expression calls `request.user.groups.all()`. It does not call `ak_groups`. There is no separate groups scope.
* The Homarr container's sign-in handler, and the home-board resolver. A personal home wins. Then the member's groups, skipping `everyone`, lowest position first, and only a group that has a home set. Then `everyone`. Then the server default.
* The Homarr and Authentik group tables, the board permission rows, and the current membership rows.
* Seerr's running image has no OpenID files, and its user table is Plex users.
* Tautulli's `config.ini` and `users` table. `http_plex_admin` is on, `http_basic_auth` is off, `allow_guest_access` is on, and `allow_guest` is on for the shared users.
* Sonarr, Radarr, and Prowlarr `config.xml`: authentication method is External.
* Wizarr's proxy provider skip list, read back from Authentik after the two callback paths were added. `/plex/callback` renders a page and reads no invitation. `POST /invitation/process` submits the invite.
* Wizarr's Requests connection, tested from inside Wizarr against `https://request.tecsharp.com`. Seerr answered, the CSRF handshake passed, and new Plex sign-in is on. Seerr's default permissions are `160`.

Not checked:

* No login was performed. The groups list was not read out of a real token. If Authentik leaves `groups` off the token, Homarr's sync block does not run and memberships stay as they are.
* A new Wizarr invite was not completed, so the enrollment stage was not watched creating a user.
* Tautulli's guest view was not opened.
* Widget contents were not loaded in a browser as a member.

## What was set, and what was left

Set on 2026-10-16, from the running apps:

* `allow_friends` is on for the Plex source, so a Plex account invited by Wizarr can press Login with Plex and land in `media-users`. Wizarr remains the invitation.
* Tautulli guest access is on for the shared Plex users. HTTP basic auth stays off, and Authentik stays off that hostname.
* `/invitation/process` and `/plex/callback` are on Wizarr's public skip list.
* Wizarr's Requests connection creates the Seerr account during the Plex invite. The URL is `https://request.tecsharp.com`. Watchlist sync stays off. Mediacentarr Invite Bundle includes the four stock Plex steps, ending on Automatic requests.
* Homarr `Member` is the `media-users` home, with Plex and Request. `Media-Power` is the `media-power-users` home, with those two plus Sonarr and Radarr. `Dashboard` and `Library` stay the admin boards, and both now also show NZBFast, Authentik, and Vaultwarden. Each of those boards has a 2-column phone layout, a 6-column iPad layout, and a 12-column desktop layout, and the tiles fill the row. `jennifergrills385` had a personal home on `Dashboard`, and that override is cleared so she follows `media-users`. Shane's personal home is still `Dashboard` on a large screen and `Library` on a phone.

Left on purpose:

* The Authentik password box and Homarr's local credentials login. Super admins keep both back doors until Login with Plex is the only door we trust.

Still true, and still open:

* `media-admins` exists only in Homarr. `akadmin` is still in it. The next OIDC sign-in can take him out of that Homarr group when the groups list is on the token. His Authentik `admin` membership still opens the admin apps.
* Scrutiny is still a tile on the admin boards, and that service is not running.
* The next Wizarr invite is what creates the Seerr user. This session did not accept an invite, so that create was not watched. The eight Seerr users already there were left as they are.
