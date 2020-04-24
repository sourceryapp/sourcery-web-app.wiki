Hi Firebasers,

Today
 we are rolling out our new Firebase Emulator Suite GUI to Alpha testing and we would love your feedback!  The Emulator Suite GUI is like a mini Firebase console you can use to interact with the Firebase Emulators on your machine.  Right now it includes data
 viewers for both Realtime Database and Cloud Firestore as well as a logs viewer that works for all of the emulators.

To get started you just need to get version 8.0 of the Firebase CLI, which was released publicly:

```bash
npm install -g firebase-tools@latest
```

Then you can "unlock" the new GUI using this top-secret open-sesame command:

```bash
firebase --open-sesame emulatorgui
```

Now whenever you start the emulators using firebase emulators:start you should also see a log message indicating where the GUI is running:

```bash
✔ gui: emulator GUI started at http://localhost:4000
```

For
 detailed usage instructions, see the [Early
 Access Getting Started Guide](https://docs.google.com/document/d/1kvxWBNYSqFCw_qStA-B62F2J70X7dH3lMkLXcmLhVhg/edit?pli=1#heading=h.rnw8er4yllr0).

If you've never used the emulators before or you need a refresher make sure to check out the official docs:

https://firebase.google.com/docs/emulator-suite

If you have feedback on the GUI, feel free to respond here in our testing group or file an issue on the repo firebase-tools-ui.

Happy Hacking!

Tyler and the Firebase Emulator Suite Team