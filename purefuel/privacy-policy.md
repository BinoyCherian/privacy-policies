# PureFuel privacy policy

Last updated: 30 December 2026

PureFuel is an Android app by Binoy Cherian that compares fuel prices in France. This policy explains how it handles information. PureFuel is independent and is not affiliated with or endorsed by the French government; its price data comes from [prix-carburants.gouv.fr](https://www.prix-carburants.gouv.fr/rubrique/opendata/) (Licence Ouverte).

PureFuel has no ads, accounts, analytics or tracking. The developer does not receive your location, vehicles or places, and does not sell your information.

- **Location** is read only while you search and the app is on screen. The exact position is used on your phone to calculate nearby stations. For optional station-name matching, the app sends a rounded search-area centre (about 1 km precision, not your exact GPS fix) to the OpenStreetMap Overpass service. That service receives your IP address and approximate search area. This lookup is best-effort; prices never come from OSM.
- **Vehicle profiles** are stored only on your phone. Uninstalling the app deletes them.
- **Saved places** (Home, Work and up to five recent trip addresses) are kept only on your phone. You can clear the recent ones in the trip search. Uninstalling the app deletes them.
- **Saved prices:** the last download is kept on your phone so the app works without a connection. Station names and the rounded area last looked up are kept there too.
- **Price data** is downloaded from the French government service at donnees.roulez-eco.fr. As with any download, that service receives your IP address.
- **In-app map** tiles are downloaded from OpenFreeMap. That provider receives your IP address and the map area shown, which is usually around you.
- **Station names and operators** may be matched from OpenStreetMap data. Coverage is incomplete and names can be missing or out of date. The official government feed remains the source for station coordinates and fuel prices.
- **Trip planning** sends what you type in the trip search, and the start and destination of the route (your position if you start from it), to IGN's Géoplateforme (data.geopf.fr), the French public map service. The route service is also given the position of each suggested stop and nearby points of your route, to measure the detour. The stations suggested as stops are looked up by their position on the OpenStreetMap Overpass service to find their names.
- **Electric trip planning** also sends the areas covering your route to the ODRÉ open data service (odre.opendatasoft.com) to find charging points.
- **Directions** passes the station's position to the map app you choose, which has its own privacy policy.

## Terms of Use

The app asks you to accept its [Terms of Use](https://github.com/BinoyCherian/PureFuel/blob/main/docs/terms-of-use.md) before first use. Only the number of the accepted version is saved, on your phone. It is not sent to the developer or anyone else. Clearing the app's data or uninstalling it removes it.

## Security

Data kept on your phone is in the app's private storage and is left out of Android backup. The app connects to the services above over HTTPS.

## Data retention and deletion

Your vehicles, saved places, settings and saved prices stay on your phone until you change or remove them. Clearing the app's data or uninstalling it deletes all of them. The services above may keep records of the requests they receive, under their own privacy policies.

## Changes and contact

This policy may be updated when the app's functionality changes.

If you email us, we receive your email address and whatever you include, and use it only to answer you. To ask us to delete that email, write to the same address.

Developer: Binoy Cherian. Contact: binoy.cherian.pro@gmail.com
