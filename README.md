# RideForge music player

A one-page YouTube player for the RideForge iPhone app.

iPhone apps built with Capacitor load their pages from inside the app, so YouTube can't tell which site is embedding it and refuses to play (error 153). This page lives on GitHub Pages, a normal website, so YouTube accepts it. The app shows it in a frame and sends it simple commands (play, pause, volume, next song, load a mix); the page reports back what is playing.

It stores nothing and sends nothing anywhere except back to the app that shows it.
