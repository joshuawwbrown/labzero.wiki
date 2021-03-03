# Process Overview Docs in Google

Here's google's overview:

[Integrating Google Sign-in](https://developers.google.com/identity/sign-in/web/sign-in)

## Part 1 - Setting up google via the cloud console

* Sign in to your developers console: [Cloud Console](https://console.cloud.google.com)
* Create a project (top left, just to the right of "Google Cloud Platform")
* Select the project
* Create and OAuth client ID
* Configure consent screen and add an authorized domain
* Save the OAuth Consent page
* Choose Web Application
* Add your Javascript origins: http://yourdomain.com, https://yourdomain.com, http://localhost:XXXX (The localhost is if you want to test the app using local development)
* Copy your credentials

## Part 2 - Modifying the oauth credentials

* Sign in to your developers console: [Cloud Console](https://console.cloud.google.com)
* Pick your project from the top left, just to the right of "Google Cloud Platform"
* Type "OAuth" in the search and then pick "API - OAuth consent screen"
* go to "credentials' on the left side


