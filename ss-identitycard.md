---
description: SS-IdentityCard documentation
---

# SS-IdentityCard

![SS-IdentityCard RedM Script](https://2456427394-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FftrmvRh1eQ0kN4kMNPUz%2Fuploads%2FoI7EfCpmtn0r1TTzutAK%2FSS-IdentityCard-banner.jpg?alt=media)

**Overview**

**SS-IdentityCard** is a **fully customizable identity system** for RedM, designed to integrate seamlessly into roleplay servers. This system allows players to **register their real or fake identity**, providing them with an **in-game ID card** that can be used for various roleplay interactions, police verifications, and business transactions.

With **support for fake identities**, immigration stamps, and seamless integration with **other SS scripts**, SS-IdentityCard enhances realism while allowing for unique RP scenarios such as **criminal identity forgery** or **law enforcement identity checks**.

* **Real & Fake Identity System**
  * Players can register a **real identity card** with their personal details.
  * **Fake IDs** are available, allowing players to assume a false identity.
  * Admin-configurable **limitations on fake IDs**, including **deletion restrictions** and costs.
* **Seamless Integration with SS Scripts**
  * Compatible with **SS-Archives** (for storing fines and legal records).
  * Works with **SS-Licenses**, **SS-Housing**, **SS-Boats**, **SS-TrainTransport**, and more.
  * Connects with **SS-MedicArchives**, allowing medical records to be linked to an ID.
* **In-Game Image Uploading**
  * Players can **upload or update** their ID photo directly in-game.
  * Custom server branding with **server name displayed on the ID**.
* **1890 Card Styles (NEW in 4.6)**
  * Choose the look of the card in `config.lua`: **leather** pocket booklet, engraved **certificate**, **sheriff**'s office papers or the **classic** card.
  * The 1890 styles also show unpaid **fines**, the bearer's signature and the immigration stamp (**ADMITTED / DEPARTED**).
* **National Registration Offices**
  * **Multiple registration offices** available across major cities, including:
    * **Valentine**
    * **Blackwater**
    * **Rhodes**
    * **Saint Denis**
    * **Annesburg** (Post Office)
  * **Illegal ID services** available in certain locations for criminals.
* **Identity Card Management**
  * Players can **pay for a new ID**, request **copies**, or **update their information**.
  * **Admins can configure fees** for registrations, copies, and updates.
  * Police jobs can be set as the only jobs allowed to use the **immigration stamp** and to **register citizens** from SS-Archives.
* **Fully Configurable and Optimized**
  * **Configurable menu keybind and layout** (`right` or `left` alignment).
  * **Blacklist jobs** (e.g., police, marshal) from appearing on ID cards.
  * **Server-specific birth years** and age limits.
  * **Staff-only identity deletion** from SS-Admin (`AdminGroups`).
  * **8 languages** included: EN, IT, ES, FR, DE, PT, RU, RO.
  * **Synced with in-game economy**: paid fines go to a job's society account (`SynSociety`, e.g. police).
