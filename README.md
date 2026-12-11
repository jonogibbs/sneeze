# Sneeze Tracker

A tiny web app you install on the home screen. Tap 1–4 to log sneezes. Each tap saves the
count, the time, and the phone's GPS location on the phone itself. **Export CSV**
opens the iOS share sheet (Save to Files, Mail, AirDrop).

## Deploy (GitHub Pages)

1. Push this folder to a GitHub repo.
2. On GitHub, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
3. After a minute it's live at `https://<user>.github.io/<repo>/`.

## Install on iPhone

1. Open the URL in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open it from the home-screen icon, enter your name, and allow location when asked.

Note: data on the home-screen app is stored separately from data in the Safari tab. Always use the icon.

## Data

- Data lives only on the phone. **Deleting the home-screen icon deletes the data**, so export regularly.
- CSV columns: `person, count, local_time, utc_time, tz_offset_min, latitude, longitude, accuracy_m, place, neighbourhood, city, location_error`.
- Place names come from OpenStreetMap (Nominatim), so coordinates are sent to their servers. Taps made offline get named once the app is next opened with a connection.
- Mis-tap? Open History and tap ✕ to delete the entry.

## Local testing

`python3 -m http.server 8000`, then open http://localhost:8000. Location works on
localhost. To test on a phone, you need HTTPS, so use the GitHub Pages URL.
