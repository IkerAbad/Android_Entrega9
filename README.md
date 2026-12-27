# Android_Entrega9

Entrega de Android del ciclo de DAM (abril de 2023). Es una app en Kotlin para guardar canciones en una base de datos local con Room: se añaden con su título, grupo o cantante, álbum y año, y se muestran en una lista.

## Qué hay

- `AddSongFragment` y `SongsListFragment`, conectados con el componente de navegación (`res/navigation/navigation.xml`).
- `Song`, `SongDao` y `SongDatabase` con Room (versión 2.5.1). El DAO tiene consultas para añadir, listar, ordenar por año y borrar todas las canciones.
- `SongsViewModel` está empezado: las pantallas usan el DAO directamente.

## Cómo abrirlo

Abre la carpeta en Android Studio, deja que Gradle sincronice y ejecútala en un emulador o en un móvil (`minSdk 21`, `compileSdk 33`). GitHub Actions compila la app en cada cambio.

---

# Android_Entrega9 (English)

Android hand-in from my DAM vocational course (April 2023). A Kotlin app that stores songs in a local Room database: you add them with a title, band or singer, album and year, and they are shown in a list.

## What's inside

- `AddSongFragment` and `SongsListFragment`, connected with Jetpack Navigation (`res/navigation/navigation.xml`).
- `Song`, `SongDao` and `SongDatabase` using Room (version 2.5.1). The DAO has queries to add, list, sort by year and delete every song.
- `SongsViewModel` is only started: the screens use the DAO directly.

## Opening it

Open the folder in Android Studio, let Gradle sync and run it on an emulator or a phone (`minSdk 21`, `compileSdk 33`). GitHub Actions builds the app on every change.
