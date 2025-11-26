> [!WARNING]
> Right now the Firestore collection names as well as image bucket names are hardcoded. The collections are `allowed-emails`, `ccc-rate-limits` (both for authentication), `cwp-pages`, `cwp-pages-staging` and `cwp-tags` (obvious). The buckets are `cwp-11ty` and `cwp-11ty-staging`.

> [!NOTE]
> I pretty much don't remember how service accounts were set up... The current setup looks like the following:
>
> <img width="726" height="185" alt="Screenshot 2025-11-26 at 01 16 26" src="https://github.com/user-attachments/assets/d4b92ac6-c9e5-43cb-81b7-f66a7b07da8a" />
> 
> Both accounts were automatically created. Roles of the first account:
> 
> <img width="261" height="601" alt="Screenshot 2025-11-26 at 01 19 49" src="https://github.com/user-attachments/assets/d73b5fe5-3907-4a60-8cb1-c9fab45aacc0" />
> 
> Roles of the second account:
> 
> <img width="278" height="502" alt="Screenshot 2025-11-26 at 01 18 34" src="https://github.com/user-attachments/assets/3ab7d832-a91a-47b7-b87d-79a56ee778e0" />
>
> You are not required to create service accounts (unless you want to have a fine-grained account for frontend development).
>
> To change permissions, look up "service accounts" in the search box, click the service account, then the "permissions" tab, finally "manage access."
> 
> When in doubt, use search engines.


For development purposes, the steps are:

1. Get Node.js. LTS please.
2. Set up Google Cloud. For the developer I recommend you to [install and login into the Google Cloud CLI](https://docs.cloud.google.com/sdk/docs/install), but you could also consider [setting up a service account](https://cloud.google.com/iam/docs/service-accounts-create) and [use a key file](https://github.com/creativecomputingcookbook/cwp-11ty/wiki/Development-Environment-Setup#google-firestore-setup).
3. Set up the Firebase project.
4. Clone the repository and perform standard steps.

## Google Cloud

1. [Go to Cloud Console.](https://console.cloud.google.com/) You must enable billing, so it will be wise to start a free trial if it is still available.
2. [Set up a new project](https://www.geeksforgeeks.org/devops/how-to-create-a-gcp-project/) or navigate to the intended project using the project picker above.
3. You can search for the name of the following products in the search box on the top to set them up.

You will be billed for around 20 cents per month but the precise cause is unknown.

### Cloud Storage

Go to "buckets" on the sidebar. Create 3 buckets:

* `cwp-11ty` and `cwp-11ty-staging`. Standard & multi-region US, publicly accessible.
* a bucket that should temporarily store the database backup. Nearline & single-region (should be the same as the region you want to use for the Cloud Run - we use `us-central1`), not publicly accessible.

Upload the database backup into the latter bucket. Should look like the following:

<img width="389" height="238" alt="Screenshot 2025-11-26 at 01 00 54" src="https://github.com/user-attachments/assets/8a8fcba2-b33b-4946-bcbc-9e60fb309017" />

### Firestore

Go to the Firestore page. If the `(default)` database doesn't exist yet, create one. Set region to `nam5`; do not change anything else.

Then go into the database, then Import/Export, then import from the backup bucket you just created.

### Cloud Run

[Create a new application](https://cloud.google.com/run/docs/quickstarts/deploy-continuously) based on the GitHub repository (replace the template repository with this repository). The region should be the same as the one for `cwp-11ty` and `cwp-11ty-staging` buckets. Allow public access. This should set up a new CI. Note down the domain and check if it works after the build process is completed (takes a few minutes).

## Firebase

1. [Go to Firebase Console.](https://console.firebase.google.com/) You **must** be on the Blaze plan (this should not bill you).
2. Set up a new project that's linked to your Cloud project, or navigate to the intended project.
3. Go to project settings.
4. In the code example in the default "general" tab, you'll see some credentials. Note that those are public (well, at least not private) because they're exposed on the frontend anyway. Replace the environment variables starting with `NEXT_PUBLIC_` in `.env.development` and `.env.production`.
5. Still in the settings, go to "Service Accounts". Export the private key of the Firebase service account.
6. Extract the service account email and the private key from the JSON, then fill in the remaining two environment variables in `.env.development`. **Do NOT commit them!!!** You do not need to do the same in `.env.production` if you're running in Google Cloud Run as there is a default service account specifically for running inside Google infrastructure.
7. Enable authentication. Email/password is enough. Also enable password-less sign-in.
8. Go to settings and [upgrade to Identity Platform](https://firebase.google.com/docs/auth#identity-platform) (because the blocking functions need it).
9. For the authorized domains, add the domain assigned to the Cloud Run. For local development add `localhost`, but note that there are security considerations for this and you should not keep it there for too long.

## Development

Clone the repo and `npm install`.

To deploy the functions (in the `functions` directory) see [here](https://firebase.google.com/docs/functions/get-started?2nd-gen). Note that you can exclude that folder from the Cloud Run deployment. You cannot really test the functions locally.

To test the web app locally, do `npm run dev`. I assume the GitHub repository still has an appropriate CI, so pushing should trigger a build.