LIFE QUEST — FIRST PWA PROTOTYPE

WHAT THIS VERSION DOES
- Responsive interface for phones and computers
- Single-device password lock
- Create and complete missions with 1–5 star rating and XP
- Record real income and expenses in LKR
- Track assets and debts
- Basic progress report
- Export/import JSON backup
- Service worker for offline use after the app has been loaded once

IMPORTANT LIMITATIONS
- Data is stored in this browser on this device. Clearing browser data can erase it.
- Export backups regularly and store them safely.
- The password lock is a convenience feature, not strong encryption or server authentication.
- Cloud backup / multi-device sync is NOT implemented in this prototype.
- Do not enter bank passwords, card details, or other highly sensitive information.

HOW TO TEST
1. Extract this ZIP.
2. Open index.html in a modern browser to test the basic interface.
3. For installable PWA and reliable offline caching, host the folder on an HTTPS static host (for example GitHub Pages) and open that HTTPS address.
4. In Chrome on Android, use browser menu > Install app / Add to Home screen.
5. On desktop Chrome/Edge, use the install icon in the address bar or browser menu.

NEXT DEVELOPMENT PHASE
- Improve authentication and secure local storage
- Add proper date filters, edit actions, recurring missions and monthly reports
- Add optional cloud sync using a free-tier backend
- Add a dedicated settings/profile screen and refined GTA-inspired visual design
