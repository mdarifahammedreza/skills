# Mobile apps (Flutter, React Native, native)
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- The app never calls bKash APIs directly. App → your backend initiate → open `bkashURL` in an in-app browser/WebView → backend handles callback → app polls or listens for payment status from your backend. Use a deep link / custom URL only to return the user to the app, not to decide payment status.
