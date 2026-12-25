<img src=".github/banner.jpg" alt="Indoscape, a pocket guide to Indonesia in Flutter: 21 mountains from Kerinci to Puncak Jaya" width="100%">

# Indoscape

Indonesia in one app: its mountains, food, culture and places to go, next to today's weather, the latest earthquake and the news. The home screen has eight tiles, and most of the app sits behind them.

| Tile | What opens |
| --- | --- |
| About | Indonesia as a fact sheet: currency, language, population, borders, time zones |
| Mountains | 21 of them, from Kerinci to Puncak Jaya, each marked active or not, with elevation and range |
| Cultures | Batik, gamelan, kecak, reog and more, with origin and history |
| Travels | Places from Raja Ampat to Tana Toraja, with region and highlights |
| Movies | Now playing, popular, top rated and upcoming |
| Weather | Current weather and forecast for where you are |
| Foods | Traditional dishes, from rendang to rujak cingur |
| Cities | Coming soon |

Two more tabs: **Explore** has the latest earthquake report, with map, magnitude, depth and region, and **News** has headlines by outlet and category.

<img src="screenshot/screenshot2.jpg" alt="Indoscape screens" width="100%">
<img src="screenshot/screenshot.jpg" alt="More Indoscape screens" width="100%">

## Before the first build

The app's own data is not in this repo: `lib/assets` (the JSON files and pictures) and `.env` are gitignored. `pubspec.yaml` lists every file it expects under `assets:`. Add those, then create `.env` in the project root:

| Name | What it is |
| --- | --- |
| `WEATHER_API` | OpenWeather host, without `https://` |
| `WEATHER_API_KEY` | OpenWeather key |
| `MOVIE_API` | TMDB host, without `https://` |
| `MOVIE_API_KEY` | TMDB key |
| `NEWS_API` | full URL of the news API |
| `QUAKE_API` | full URL of the earthquake API |
| `COUNTRY_API` | full URL that returns Indonesia's country data |
| `CHARADES_API` | full URL, not used by any screen yet |

After that, `flutter pub get` and `flutter run`.

Still to come: login and sign up on the Profile tab, and opening a news story from the list.
