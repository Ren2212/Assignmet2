# Movie Discovery Android App

A native Android application built with **Java** that displays popular movies using data from **The Movie Database (TMDB)**. Users can browse a grid of movie posters and ratings, then open a detail screen with a movie overview, release date, rating, backdrop image, and cast information.

The project was developed as an Android coursework assignment and uses AndroidX, RecyclerView, OkHttp, Gson, and Glide.

## Features

- **Popular movie feed** — retrieves a page of popular/discovered movies from the TMDB API.
- **Poster grid** — displays movie posters in a two-column RecyclerView.
- **Movie ratings** — shows each movie's vote average in the list and detail screen.
- **Movie details** — displays title, overview, release date, poster, and backdrop.
- **Cast information** — retrieves the movie credits and displays cast names and profile images in a horizontal list.
- **Image loading** — uses Glide to load poster, backdrop, and cast images from TMDB's image service.

## Screens and Navigation

1. **Main screen (`MainActivity`)** — loads the movie response and presents the results in a grid.
2. **Movie detail screen (`DetailsACtivity`)** — receives the selected movie's information through Intent extras, displays the details, and requests the movie's credits.
3. **Cast list** — a horizontal RecyclerView embedded in the detail screen.

## Technology Stack

- **Java** — Android application logic
- **Android SDK** — compile SDK 31, minimum SDK 21, target SDK 31
- **AndroidX AppCompat 1.3.1**
- **Material Components 1.4.0**
- **ConstraintLayout 2.1.2**
- **RecyclerView** — scrollable movie and cast lists
- **OkHttp 4.9.0** — HTTP requests to TMDB
- **Gson 2.8.9** — JSON response parsing
- **Glide 4.12.0** — image loading and caching
- **Gradle / Android Gradle Plugin 7.0.3**

## Project Structure

```text
Assignmet2/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/cse438movieappfall/
│       │   ├── MainActivity.java
│       │   ├── DetailsACtivity.java
│       │   ├── PopularMovieResponse.java
│       │   ├── Result.java
│       │   ├── CastInfo.java
│       │   ├── Cast.java
│       │   └── CrewInfo.java
│       └── res/
│           └── layout/
│               ├── activity_main.xml
│               ├── movie_info.xml
│               ├── list_item.xml
│               └── cast_info.xml
├── gradle/
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Getting Started

### Requirements

- Android Studio with Android SDK support.
- JDK compatible with the project's Android Gradle Plugin (JDK 11 is a suitable choice for AGP 7.0.x).
- Android SDK Platform 31.
- An Android emulator or physical Android device.
- A TMDB API key.

### 1. Clone the repository

```bash
git clone https://github.com/Ren2212/Assignmet2.git
cd Assignmet2
```

### 2. Configure your TMDB API key

The application requests movie data from TMDB. Before building, configure your own API key and do not commit it to source control.

The current source code contains an API key directly in the Java request URLs. Treat that key as exposed: revoke or rotate it in your TMDB account, then remove the hard-coded value from the source. A safer approach is to place the key in a local, untracked Gradle properties file and inject it into the app's BuildConfig or another private build configuration. Ensure the key is not committed to Git.

The app uses these TMDB endpoints:

- Popular/discover movie listing: `/3/discover/movie`
- Movie credits: `/3/movie/{movie_id}/credits`

Image files are loaded from TMDB's image host using the returned poster, backdrop, and profile paths.

### 3. Open and build

1. Open the cloned `Assignmet2` folder in Android Studio.
2. Allow Gradle to sync and download the declared dependencies.
3. Configure the API key as described above.
4. Select an emulator or connected Android device.
5. Build and run the `app` configuration.

You can also build from the project root using the Gradle wrapper:

On macOS/Linux:

```bash
./gradlew assembleDebug
```

On Windows:

```powershell
.\gradlew.bat assembleDebug
```

The debug APK is normally generated at `app/build/outputs/apk/debug/app-debug.apk`.

## How the App Works

1. `MainActivity` sends an HTTP request to TMDB for a page of popular movies.
2. Gson converts the JSON response into `PopularMovieResponse` and `Result` model objects.
3. A RecyclerView with a two-column GridLayoutManager displays the movie titles, vote averages, and poster images.
4. Selecting a movie starts `DetailsACtivity` and passes the selected movie's ID and display information through Intent extras.
5. The detail screen displays the movie metadata and loads its poster and backdrop with Glide.
6. The detail screen requests the movie's credits from TMDB, parses the response into `CastInfo`, and displays cast profiles in a horizontal RecyclerView.

## Important Implementation Notes

- **Network requests on the main thread:** both activities enable permissive StrictMode policies and perform synchronous OkHttp calls from the UI thread. This can freeze the interface and cause an Application Not Responding (ANR) error on slow connections. Move network work to a background executor or use an asynchronous networking approach.
- **Loading order:** the main screen sets its RecyclerView adapter before the network response is assigned to `movieResponse`. The adapter's methods access `movieResponse` directly, so a slow request or failed request can cause a null-reference crash. Load the data first, then update the adapter, and handle empty/error states.
- **API key exposure:** the API key currently embedded in the source should be considered compromised. Rotate it and keep replacement credentials out of version control.
- **Error handling:** network response status codes, empty response bodies, malformed JSON, and missing image paths should be handled explicitly.
- **API usage:** TMDB may change API requirements, endpoints, or access policies. Check the current TMDB documentation when maintaining the app.
- **Details layout:** the repository includes an `activity_details.xml` layout, while the detail activity currently uses `movie_info.xml`.

## Possible Improvements

- Move all network calls off the main/UI thread.
- Add loading indicators, retry actions, and clear error/empty states.
- Configure API credentials through an untracked local properties file or secure build configuration.
- Add pagination or infinite scrolling for additional movie results.
- Add search, genre filters, and sorting.
- Improve handling of movies or cast members without poster/profile images.
- Add automated tests for JSON parsing, API handling, and RecyclerView behavior.
- Update the Android Gradle Plugin, SDK targets, and dependencies to currently supported versions.
- Rename `DetailsACtivity` to `DetailsActivity` for consistent naming.

## TMDB Attribution

This application uses movie data and images from [The Movie Database (TMDB)](https://www.themoviedb.org/). It is an educational project and is not endorsed or certified by TMDB. Review TMDB's current API terms and attribution requirements before distributing the application.

## License

No license is currently specified in this repository. Unless a license is added, the project remains subject to the applicable default copyright rules.
