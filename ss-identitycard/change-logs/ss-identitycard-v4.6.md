# SS-IdentityCard V4.6

## Update Summary

This is a **security and design update** for SS-IdentityCard. Every price and permission is now **decided by the server**, the script is **lighter on busy servers**, and the card can now look like a real **1890 identity paper** in three new styles.

Please read **How to Update** before replacing the script: the new card styles need the new `UI` folder and the new `fxmanifest.lua`.

***

## Card Styles (NEW)

* `Config.CardStyle` chooses how the card looks:
  * `"leather"` – pocket leather booklet
  * `"certificate"` – engraved green certificate
  * `"sheriff"` – brown frontier papers from the sheriff's office
  * `"classic"` – the original card
* The 1890 styles also show the unpaid fines on the card (**Fines Due**), the bearer's signature under the photograph, your server's name as the official's signature and a new immigration stamp (**ADMITTED / DEPARTED**).
* A long name, city or job is written smaller so it always stays on its line; the card grows with the screen resolution.
* With an old config (no `CardStyle` key) the card stays classic.

![Leather booklet – CardStyle = "leather"](../../.gitbook/assets/SS-IdentityCard-4.6-leather.jpg)

![Engraved certificate – CardStyle = "certificate"](../../.gitbook/assets/SS-IdentityCard-4.6-certificate.jpg)

![Sheriff's office papers – CardStyle = "sheriff"](../../.gitbook/assets/SS-IdentityCard-4.6-sheriff.jpg)

***

## Security Hardening

* Prices are taken by the server in the same step that creates, updates or copies a card – **no more free cards**.
* A real card always carries the character's own name; **one real card and one fake card per character**.
* A copy can only be asked for **your own card**.
* Deleting a player's identity from the admin menu needs **staff rights** (`Config.AdminGroups` or an admin ACE).
* A card shown to another player is built from the database and only reaches the player **standing next to you** (`Config.ShowDistance`).
* The immigration stamp works only on a card that is being presented to you and respects `Config.PoliceJobs`.
* Fines are paid with the amount stored in the archive, never with a number sent by the game client.

***

## Fixes

* Updating the card no longer removes the photo.
* The job on a card is the job of its owner, not of the person reading it.
* The registration form can always be closed again after a forced (join scene) registration.
* No fines = a clear message instead of an empty menu.

***

## Performance

* Office NPCs exist only while a player is near (`Config.NpcSpawnDistance`).
* The office loop runs every frame only at the office you stand at.
* The server no longer reloads the whole table after every change.

***

## Database

* A database index is added **automatically** at the first start – no SQL import needed.
* `EXTRA/update_4.6.sql` is only for servers whose database user is not allowed to `ALTER` tables. No data is changed.

***

## Config & Translations

* New optional config keys: `CardStyle`, `AdminGroups`, `ShowDistance`, `NpcSpawnDistance`. Old configs keep working without them.
* New translation keys in all 8 languages (`EN`, `IT`, `ES`, `FR`, `DE`, `PT`, `RU`, `RO`): `reg_failed`, `not_allowed`, `community_jobs`, `community_jobs_desc`. Old language files keep working.

***

## How to Update

1. Download SS-IdentityCard again from the website.
2. Replace the whole folder, but **keep your `config.lua`** (and your `l/l.lua` if you edited the texts).
3. Add `CardStyle = "leather"` to your `config.lua` (or `"certificate"`, `"sheriff"`, `"classic"`).
4. Restart the server.
