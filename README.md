# Solstice — event compose + event page prototype

A functional HTML prototype with two linked screens:

1. **Create** — compose an event (all fields editable)
2. **Event** — published detail page built from what you entered

## How to use

1. Open `index.html` (or serve the folder)
2. Fill in any fields on the create screen
3. Click **Create Event** to open the event page with your details
4. Use **← Edit event** (or the calendar icon in the rail) to go back

Nav sits inside the main glass panel. The dice CTA still randomizes look on the create screen without wiping your data.

```bash
python3 -m http.server 5173
```

Built with Tailwind CSS (CDN).
