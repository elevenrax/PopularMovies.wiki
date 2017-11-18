# PopularMovies

## Installation

This app is not on the app store as it currently offers barebones features. You can install on your Android 5+ device as follows:

    git clone git@github.com:elevenrax/PopularMovies.git

    cd PopularMovies

    [your_text_editor] local.properties

    # Set a value API_KEY equal to a key you generate here: https://www.themoviedb.org/settings/api 
    for example: API_KEY="blah_blah_blah"

    ./gradlew assembleDebug

    cd app/build/outputs/apk/debug

    # Plug in your Android phone with developer mode on

    adb install app-debug.apk

## Screenshots

![Movies View](https://i.imgur.com/7Klu9al.png)

![Movie View](https://i.imgur.com/AWQxbfl.png)

