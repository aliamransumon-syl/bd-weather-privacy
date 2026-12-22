# Privacy Policy — BD Weather

_Last updated: 22 December 2026_

BD Weather ("the app") is a weather app for Bangladesh. It shows live
weather, air quality, sun and moon times, and prayer times for the place you
are in.

The short version: **we collect nothing and operate no servers.** To show you
the weather for where you are, the app sends your position straight from
your phone to three public services, listed below. Nothing passes through us.

## What we collect

**Nothing.** The app has no accounts, no sign-in, no analytics, no
advertising, and no third-party tracking SDKs. We operate no servers of our
own, so there is nowhere for your data to be sent to us.

## Location

The app asks for the location permission the first time you open it, so it
can show weather for where you are. If you grant it, the app reads your
location again when you open or return to the app — _only_ while the
permission stays granted — to refresh your place and weather. If it cannot
get a new fix, it uses the last position your phone already knows. Revoking
the permission in Android Settings stops this immediately; the app then falls back to showing weather
for Dhaka.

The app requests **precise location** (`ACCESS_FINE_LOCATION`), with
`ACCESS_COARSE_LOCATION` as the fallback Android lets you choose instead. A
precise fix is what lets the app name the specific neighbourhood you are in.
If you allow only approximate location, the app still works, with a less
exact name.

Your position leaves the device only in the requests listed below. We never
receive it.

## Third-party services

The app contacts three public services:

1. **Open-Meteo weather API** — `api.open-meteo.com`. Receives your
   position to return your forecast.
   Terms: <https://open-meteo.com/en/terms>
2. **Open-Meteo air-quality API** — `air-quality-api.open-meteo.com`.
   Receives your position to return the US AQI reading.
3. **OpenStreetMap Nominatim** — `nominatim.openstreetmap.org`. Receives
   your position to return the neighbourhood name shown in the header. The
   request also carries the developer's contact email address
   (`aliamransumon@gmail.com`), which OpenStreetMap's usage policy requires
   from apps; it is not your email. Place names © OpenStreetMap contributors.
   Usage policy: <https://operations.osmfoundation.org/policies/nominatim/>

These services may log coordinates and IP addresses in their own access logs
under their own policies. The app sends no device identifiers, accounts or
advertising IDs. The app requests no remote images: weather icons and the
in-app background photo ship inside the app, and it fetches nothing from
Google Fonts or any other third-party host.

## What is calculated on your device

Sunrise, sunset, the moon phase, and prayer times (including Seheri and
Iftar) are all calculated on your phone from your position and the date.
Nothing extra is sent anywhere to produce them.

## Notifications

Daily weather notifications (today's forecast at 7 AM, tomorrow's at 9 PM)
are **on by default**. On Android 13 and later, Android still asks for the
notification permission right after your first forecast loads; if you refuse, the setting
turns itself off in the app so it never claims to be on while Android is
dropping them. Turn them off any time in the app's Settings or in Android
Settings.

They run entirely on the device using Android's local-notification system —
no push servers, no FCM token, and nothing about you leaves the phone to
produce them.

## What is stored on your device

The app saves the following in its private local storage, so that it opens
instantly and works offline:

* the last downloaded weather and air-quality data for recently viewed
  locations. It is stored with your position rounded to about 100 metres. The
  app keeps up to 20 of these entries and reuses one for about 6 minutes
  before downloading it again; older ones are kept for offline use,
* the name of the last place shown and its rounded position, so it can still
  be named offline,
* your chosen language (English or Bengali) and notification setting.

This data never leaves your device. Uninstalling the app removes it. The
app's Android backup is disabled, so it does not sync to Google Drive or any
other cloud backup.

## Weather guidance

Nothing in the app is an official warning or medical advice. For official
warnings follow the Bangladesh Meteorological Department and local
authorities; in an emergency call 999.

## Children

The app is suitable for all ages and collects no personal data from anyone,
including children.

## Changes

Any future change to this policy will be published at this same address,
with a new "last updated" date.

## Contact

Questions about this policy: **aliamransumon@gmail.com**
