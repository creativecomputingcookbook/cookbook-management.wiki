For development purposes, the steps are:

1. Get Node.js. LTS please.
2. Set up Google Cloud. See [here](https://github.com/creativecomputingcookbook/cwp-11ty/wiki/Development-Environment-Setup#google-firestore-setup). As an alternative you can also [install and login into the Google Cloud CLI](https://docs.cloud.google.com/sdk/docs/install).
3. Set up the Firebase project.
4. Clone the repository and perform standard steps.

## Google Cloud

1. [Go to Cloud Console.](https://console.cloud.google.com/) Start the free trial if you'd like. The thing might bill you a few cents per month...
2. Set up a new project or navigate to the intended project.
3. Enable Firestore and Cloud Run, if necessary. Try to navigate to the tabs and see if it prompts you anything. (I don't really remember how I did it because it was quite some time ago...)
4. For the Cloud Run, create a new application based on the GitHub repository. This should set up a new CI.

> [!WARNING]
> Right now the Firestore collection names as well as image bucket names are hardcoded. The collections are `allowed-emails`, `ccc-rate-limits` (both for authentication), `cwp-pages`, `cwp-pages-staging` and `cwp-tags` (obvious). The buckets are `cwp-11ty` and `cwp-11ty-staging`.

## Firebase

1. [Go to Firebase Console.](https://console.firebase.google.com/) You **must** be on the Blaze plan (don't worry, it should not bill you).
2. Set up a new project that's linked to your Cloud project, or navigate to the intended project.
3. Go to project settings.
4. In the code example in the default "general" tab, you'll see some credentials. Note that those are public (well, at least not private) because they're exposed on the frontend anyway. Replace the environment variables starting with `NEXT_PUBLIC_` in `.env.development` and `.env.production`.
5. Still in the settings, go to "Service Accounts". Export the private key of the Firebase service account.
6. Extract the service account email and the private key from the JSON, then fill in the remaining two environment variables in `.env.development`. **Do NOT commit them!!!** You do not need to do the same in `.env.production` if you're running in Google Cloud Run as there is a default service account specifically for running inside Google infrastructure.
7. Enable authentication. Email/password is enough. Also enable password-less sign-in.
8. Go to settings and [upgrade to Identity Platform](https://firebase.google.com/docs/auth#identity-platform) (because the blocking functions need it).
9. For the authorized domains, add `localhost` and the domain assigned to the Cloud Run.

## Development

Clone the repo and `npm install`.

To deploy the functions (in the `functions` directory) see [here](https://firebase.google.com/docs/functions/get-started?2nd-gen). Note that you can exclude that folder from the Cloud Run deployment. You cannot really test the functions locally.

To test the web app locally, do `npm run dev`. I assume the GitHub repository still has an appropriate CI, so pushing should trigger a build.