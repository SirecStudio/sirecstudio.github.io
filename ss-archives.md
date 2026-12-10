---
description: SS-Archives documentation
---

# SS-Archives

![SS-Archives RedM Script](.gitbook/assets/SS-Archives-banner.jpg)

## Overview

SS-Archives is a **police archive and criminal record system** for RedM (VORP). Allowed jobs open a sheriff's record book where they search citizens, write dossiers with fines, jail time, forced work and bounties, keep notes, and run the whole jail flow at the penitentiary.

The script needs **SS-IdentityCard** (every record belongs to a citizen's identity card) and can optionally connect to **SS-Housing**, **SS-PlayerShops** and **SS-BountyHunter** for house / store seizure and bounty records.

## Main Features

* **Four book styles (NEW in 3.8)**: `casefile`, `ledger`, `docket` or the `classic` art, chosen with `BookStyle` in `config.lua`. Photos of each one are on the [Preview](ss-archives/preview.md) page.
* **Server-side security (NEW in 3.8)**: job, grade and upper limits (fine, jail, work, bounty) are checked by the server, and the jail clock runs on the server.
* Citizen search by first name, last name, date of birth or dossier number; part of a name is enough.
* Dossier creation with charge, fine, jail time, forced work, bounty, penal status, crime city and description.
* A non-penal dossier is removed by itself once its fine is paid and no jail time or work is left; penal dossiers stay on record.
* Dossier deletion with grade restriction (the book asks twice).
* Notes on citizens, and an officers' notes board kept in server memory.
* Identity card creation through SS-IdentityCard.
* Automatic and manual jail flow, dossier copy item and jail paper for the prisoner.
* Prison canteen, prison work, and sentence reduction.
* House and store seizure and transfer (optional integrations).
* Every part of the book can be switched off in `config.lua`: Create Identity, Officer Notes, Citizen Notes, Property.
* Webhook logs for archive actions.
* 8 languages included: EN, IT, ES, FR, DE, PT, RU, RO.
