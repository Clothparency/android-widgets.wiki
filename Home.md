Welcome to the android-widgets wiki!

# Install the project in local

- Clone the repos
- Install the last version of Android Studio
- Open it
- Go to `File` > `New` > `Import Project` and use the wizard to import the cloned repos's folder
- The project will be built automatically upon opening Android Studio or importing the project
    The project is made of 2 parts:
        - The `widgets` module: the widget itself, any changes has to be made in it.
        - The `app`: The app which implements the widget for test purposes. 
- Run the App via an emulator
- To enable local networking, run ./set-adb-reverse of the `scripts` repository

# Release a version

- Click on the Release section of the main github page (on the right sidebar)

<img width="354" alt="Screenshot 2023-02-06 at 11 56 01" src="https://user-images.githubusercontent.com/2159699/217048271-56102f51-95ab-410d-b1b3-6cc4a689f909.png">

- Click on `Draft a new release`

<img width="1150" alt="Screenshot 2023-02-06 at 11 56 53" src="https://user-images.githubusercontent.com/2159699/217048464-e994e674-bbd7-407f-8140-a00b9280c82b.png">

- Click on `Choose a tag` and enter a new tag version then create it

<img width="496" alt="Screenshot 2023-02-06 at 11 57 33" src="https://user-images.githubusercontent.com/2159699/217048589-b6e75647-f4de-472c-8794-f727c62f3857.png">

- Set the release title (ex: Clear Fashion Widgets for Android)

- Set the release description (ex: Display your Clear Fashion widgets on your native android app.)

- Click on `Publish release` with `Set as the latest release` ticked

<img width="498" alt="Screenshot 2023-02-06 at 11 59 22" src="https://user-images.githubusercontent.com/2159699/217049199-945851d8-407d-41d0-a812-3de61ee3457a.png">

- Go to https://jitpack.io/#Clothparency/android-widgets

- Monitor the release deployment:
    - If the log icon is green: everything's great man
    - If the log icon is red: click on it and see why it failed

<img width="613" alt="Screenshot 2023-02-06 at 12 00 34" src="https://user-images.githubusercontent.com/2159699/217049410-71a5cab6-8f05-49e8-92ad-ddaf1631082d.png">

- Update the `README.md` with the latest version
