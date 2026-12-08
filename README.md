# Trumpet

Trumpet is a proof of concept for a campus-wide emergency notification app. Public Safety, IT and anyone they appoint can send any of 16 alert types. Everyone else receives alerts and can read them on the Alerts tab. Alerts go out by text, push notification, email, desktop pop-up and voice call, with a one-tap send and a confirmation.

**This is a prototype.** No alerts are actually sent. People, groups and history are sample data, and changes are saved only in the browser you use. Alert information is adapted from the CTSFW Emergency Response Manual (April 2017).

## Try it

Open the GitHub Pages link for this repository and tap a sample account to sign in:

- Dana Thistlewood, Public Safety: every alert, edits alerts, manages people
- Marcus Fernwick, IT: same as Public Safety
- Ruth Ambervale, faculty, appointed sender: every alert
- Caleb Dunhallow, student: receives alerts only (Alerts and Profile tabs)

## Settings

Tap the gear on the Profile tab. Everyone can switch light or dark mode and create a 4-digit sign-in PIN (with Change PIN and Reset PIN). Your password always still works. Public Safety and IT can also set the campus name, the Public Safety phone number and extension, and turn off the example text in empty fields, so another campus can use Trumpet.

## Add it to an iPhone or iPad home screen

1. Open the link in **Safari**.
2. Tap the **Share** button.
3. Tap **Add to Home Screen**, then **Add**.

Trumpet then opens full screen from its own icon and keeps working offline after the first visit.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript)
- `manifest.webmanifest`, `icons/`: app name and home screen icons (`icons/icon-1024.png` is the original artwork)
- `sw.js`: service worker for offline use
