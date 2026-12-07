# Movie App

Movie discovery app on The Movie Database (TMDB) API. My cleanest MVVM: a Cubit as the
ViewModel, one typed result wrapper for success and failure, and explicit UI states instead
of try/catch inside widgets.

## What's inside

- Splash, then a tabbed home (home, search, watch list)
- Home tab: movie lists from TMDB with cached images
- Search tab: live search against the API, with its own Cubit and state
- Loading skeletons while data arrives
- A no-internet screen
- `ResultApi` (`Success` / `Error`) returned from the API layer, so the widget only renders states

## Stack

`bloc` + `flutter_bloc` 9, `http`, `skeletonizer`, `cached_network_image`, `animate_do`,
`flutter_svg`, Poppins bundled as an asset font

## Structure

```
lib/
  core/
    network/result_api.dart
    common/               # widgets, no-internet screen
    utils/                # app_apis, app_assets, app_colors, app_theme, app_dialog
  feature/test_feature/
    data/                 # api (home, search), models
    view_model/           # cubit + state
    view/                 # screens, tabs, widgets
  main.dart
```

## Running it

1. `flutter pub get`
2. Get a free TMDB API key and put it in `lib/core/utils/app_apis.dart`
3. `flutter run`

## Roadmap

- The watch list tab is a placeholder — persisting saved movies is the next step.
- Add a repository layer between the Cubit and the API.
- Debounce the search field instead of firing on every keystroke.
