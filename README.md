# IPL 2027 Mock Auction — multiplayer starter

This is a deployable starter project for a private 10-person IPL 2027 mock auction.

## Included
- Room creation and room-code joining
- One participant per franchise (transaction-protected team selection)
- Host-only auction controls
- Live bids shared through Firebase Realtime Database
- Purse, squad-slot and overseas-slot checks
- Sold / unsold log and results export
- CSV import for the official 282-player auction shortlist

## Important: public link and multiplayer hosting
A real shared link needs a hosted web app and a realtime backend. This project uses Firebase Realtime Database and anonymous authentication. It is not live on the internet yet; you must connect a Firebase project and deploy the site.

## 1. Create Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web App and copy its Firebase config.
3. In **Authentication → Sign-in method**, enable **Anonymous**.
4. In **Realtime Database**, create a database.
5. Paste the config into `index.html` where it says `PASTE_API_KEY`, `PASTE_PROJECT`, and `PASTE_APP_ID`.

## 2. Realtime Database rules (prototype)
Paste these rules in Realtime Database → Rules:

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
}
```

These open room data to signed-in anonymous users who know the room code. This is acceptable only for a friends' prototype with no sensitive information. For a public production release, use stricter validation/security rules or a trusted server; client-side host checks alone are not tamper-proof.

## 3. Deploy
The easiest route is Firebase Hosting:
1. Install Node.js and Firebase CLI (`npm install -g firebase-tools`).
2. In this folder run `firebase login`.
3. Run `firebase init hosting`, choose your project, set public directory to `.`, configure as a single-page app, and do not overwrite `index.html`.
4. Run `firebase deploy`.
5. Share the deployed URL. The host creates a room; friends join using the invitation link or 6-character code.

You can also deploy the folder to another static host, but keep Firebase Realtime Database configured.

## 4. Player list CSV
The official IPL 2027 final shortlist announcement says 282 players (208 Indian, 74 overseas) were selected for the 16 December 2026 auction. Download the official PDF here:
https://www.iplt20.com/cms/files/jot2qw8s50z1/1C2rzkzPKzoAooxX6DUxJ2/98f575a1549feb25c4834476e1cfd4cb/TATA_IPL_2027_Auction_List_3rd_December.pdf

Prepare a CSV with these exact headers:
`name,country,role,basePriceLakh,set`

Example:
```csv
name,country,role,basePriceLakh,set
Ben Stokes,England,All-rounder,200,AL1
Shahrukh Khan,India,Batter,30,UBA1
```
The host imports the CSV in the auction room before starting.

## 5. Starting purse data
The room is preloaded with the reported remaining auction purse and open squad slots:
CSK 28.05 Cr / 6 slots / 2 overseas
DC 39.50 / 9 / 4
GT 8.75 / 3 / 2
KKR 41.65 / 8 / 3
LSG 47.45 / 7 / 3
MI 30.25 / 9 / 2
PBKS 18.60 / 6 / 2
RR 27.05 / 6 / 3
RCB 14.15 / 5 / 1
SRH 40.15 / 7 / 3

## Prototype limitations to resolve before a big public event
- Firebase rules above are intentionally permissive for a small private prototype.
- Host should be trusted. For production, enforce host-only state changes and bid validation in Cloud Functions/server code.
- The countdown is a visual timer; the host confirms sold/unsold.
- CSV parser expects simple comma-separated fields (no commas embedded inside names).
- Standard bid increments are configured in the client: ₹5L below ₹1Cr; ₹10L from ₹1Cr; ₹20L from ₹2Cr; ₹25L from ₹5Cr; ₹50L from ₹10Cr.
- No RTM card is included.
