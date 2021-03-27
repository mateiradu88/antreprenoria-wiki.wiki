# Code Walkthrough

## Implementation details

### Database

We are curentlly using Firebase's [Firestore](https://firebase.google.com/docs/firestore) as our database, with plans to implement ***a custom database X for X features***. We are using Firestore to store user data and configurable application data (which may need to be changed on the go, eg. onboarding questions). For more about how our database is structured, check out [this page](./Database).

### Aplication

The application is written in [Flutter](https://flutter.dev/) because it helps us make sure that the app runs well on any mobile device, indifferent of OS, and because out team has had previous experience with this SDK.

### Libraries

The libraries we used are:

- [http: ^0.12.2]()
- [cloud_firestore: ^0.16.0+1]()
- [firebase_core: ^0.7.0]()
- [firebase_auth: 0.20.0]()


***^add links***
## Features

We break down the code for each feature individually on the pages linked below.

- [SignUp System](./SignUp-System)
- [Onbording](./Onboarding)
- [Mentor Dashboard](./Mentor-Dashboard)
- [Mentee Dashboard](./Mentee-Dashboard)
