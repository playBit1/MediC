# MediC

An Android app that reminds people to take their medication and checks symptoms for COVID-19 and monkeypox. Built with Flutter and Firebase, with a Flask API that serves the machine learning models.

This was a university team project (Applied Project unit, 2022 to 2023).

## Features

- **Accounts:** sign up and log in with Firebase Authentication
- **Medicine manager:** add, edit and delete medications, with quantity, daily intake and time
- **Reminders:** scheduled notifications on the phone
- **Offline access:** medication data is cached on the device
- **Symptom checker:** answer questions about your symptoms and get a predicted result with a low, medium or high risk level

## How it works

The app sends the answers to the Flask API at `POST /model`. The API runs the matching scikit-learn model and returns its prediction and a risk level.

| Path | What it is |
| --- | --- |
| `medicare/` | The Flutter app |
| `MedicareServer/` | The Flask API and the trained models |

## Run it

**API**

```sh
cd MedicareServer
pip install -r req.txt
python rest_api_app.py
```

`req.txt` pins scikit-learn 1.1.3, so use a Python version that it supports, such as 3.10.

**App**

1. Set `apiUrl` in `medicare/lib/rest_api/config.dart` to the address of your API.
2. Connect the app to your own Firebase project, with Authentication and Realtime Database turned on.
3. Run:

```sh
cd medicare
flutter pub get
flutter run
```

## Disclaimer

This is a student project. It does not give medical advice.
