# Firebase Cloud Functions

To update toolchain, run

```sh
$ npm install -g firebase-tools
```

To update the package dependencies

```sh
$ cd Jigsaw/Jigsaw-functions
$ npm audit fix  # To find the packages that need to be fixed, and fix them automatically (if possible)
$ npm install --save firebase-functions@latest
```

To deploy the functions to Firebase

```sh
$ firebase deploy --only functions
```

---

More to add here

https://firebase.google.com/docs/ios/setup