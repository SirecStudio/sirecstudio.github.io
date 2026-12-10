# SS-Archives V3.8

## Update Summary

This is a **security, performance and design update** for SS-Archives. Everything is now **decided by the server**, the book **never freezes** while it waits for an answer, players download a **much smaller UI**, and the archive book comes in **four styles**.

Please read **How to Update** before replacing the script: the new book needs the new `UI` folder and the new `fxmanifest.lua`.

***

## Book Styles (NEW)

* `Config.BookStyle` chooses how the book looks:
  * `"casefile"` – detective agency case file, manila folder, typewriter
  * `"ledger"` – oxblood leather sheriff's ledger, gilt star
  * `"docket"` – green cloth court docket, engraved capitals
  * `"classic"` – the original SS-Archives art
* Same book as before: cover, one sheet, tabs on the right, the Property and Officer Notes papers. It is rebuilt and sharper on every resolution.
* A dossier shows its charge under the title, the photograph sits on a card stapled to the sheet, and a signature is written with a capital only at the start of each word.
* Search finds part of a name, Enter starts the search, and deleting a dossier asks twice.
* With an old config (no `BookStyle` key) the book stays classic.

![Case file – BookStyle = "casefile"](../../.gitbook/assets/SS-Archives-3.8-casefile.jpg)

![Sheriff's ledger – BookStyle = "ledger"](../../.gitbook/assets/SS-Archives-3.8-ledger.jpg)

![Court docket – BookStyle = "docket"](../../.gitbook/assets/SS-Archives-3.8-docket.jpg)

![Classic – BookStyle = "classic"](../../.gitbook/assets/SS-Archives-3.8-classic.jpg)

***

## Security Hardening

* Only allowed jobs can read citizens, dossiers, notes and properties. Before, any player could ask the server for them.
* Creating and deleting dossiers, jail, unjail, notes, seizure and transfer are checked **on the server** (job and grade), not in the UI.
* The **jail clock runs on the server**: a prisoner can no longer shorten or end the sentence from the game client, and a relog no longer frees him.
* The events that gave money or jail orders to whoever called them are removed.
* Fines, jail time, work and bounty have upper limits: `MaxFine`, `MaxJail`, `MaxWork`, `MaxBounty`.
* Names, charges and notes are shown as plain text: a note with HTML in it can no longer break the book.

***

## Stability

* The book **never freezes** any more: every request gets an answer, also when the database is slow or SS-IdentityCard does not reply.
* Dossier numbers are unique, a failed save no longer adds the fine, and a deleted dossier refunds only once.

***

## Performance

* The citizens list is no longer sent to every player at login. An officer gets it when he opens the book, and again only when it changed.
* One light loop instead of several per-frame loops.
* Prison NPCs exist only while a player is near (`Config.NpcSpawnDistance`).
* UI download for players: about **4 MB instead of 23 MB** (images converted, unused libraries removed).

***

## Database

* A missing notes table, the `work` column and two indexes are added **automatically** at the first start – no SQL import needed for an update.
* The files in `EXTRA` are still there for a new install (`sql.sql`) or a manual one.

***

## Config & Translations

* New optional config keys: `BookStyle`, `MaxJail`, `MaxWork`, `MaxFine`, `MaxBounty`, `JailHours`, `CitizensRefresh`, `NpcSpawnDistance`. Old configs keep working without them.
* New switches: `CreateIdentity`, `OfficerNotes`, `CitizenNotes`, `Property`. `false` hides that part of the book and the script refuses it; a missing line means on.
* Every text of the book is now in `config.js`, including the printed texts of the pages.
* One new translation key in all 8 languages (`EN`, `IT`, `ES`, `FR`, `DE`, `PT`, `RU`, `RO`): `db_error`. Old language files keep working.

***

## How to Update

1. Download SS-Archives again from the website.
2. Replace the whole folder, but **keep your own values** from `config.lua` and `config.js` (and your `l/l.lua` if you edited the texts).
3. Add `BookStyle = "casefile"` to your `config.lua` (or `"ledger"`, `"docket"`, `"classic"`).
4. Restart the server. No SQL to import.
