There are 4 components of the Cookbook that are external to the app and are handled by the management interface:

* Users: who can write content into the cookbook.
* Pages: actual content.
* Tags: tags.
* Images: images in pages.

## Users

Proactively creating accounts is a mess, so there is a Firestore collection of "invited users" and a database of actual users. The former is handled by [`/api/admin/allowed-emails`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/admin/allowed-emails/route.ts); the latter directly by Firebase authentication and then [`/api/admin/users`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/admin/users/route.ts) after account creation.

Currently there is a boolean `admin` attribute for users; for the former it is simply a key-value pair in the collection, and for the latter it is an [identity claim](https://firebase.google.com/docs/auth/admin/custom-claims) derived from the identity token. On registration the `admin` attribute from the invited users list will be transferred to the actual account.

[`verifyClaims`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/utils/verifyClaims.ts) is used for the backend (API endpoints) to verify someone's credentials (including the `admin` attribute), whereas [`useClaims`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/utils/useClaims.ts) brings the claims to the frontend so to manipulate the page.

Of note is that we do not want people who are on neither the invited users list or the actual users list to log into the interface. This is achieved by a [blocking function](https://firebase.google.com/docs/auth/extend-with-blocking-functions), implemented [here](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/functions/src/index.ts) and [deployed separately](https://firebase.google.com/docs/functions/get-started?2nd-gen) (it is a Cloud Run function on its own).

## Pages

Each page conforms to a schema, which are defined [here](https://github.com/creativecomputingcookbook/cookbook-management/tree/main/src/schema). Matching pages to schema is based on the presence of certain tags in the page, defined [here](https://github.com/creativecomputingcookbook/cookbook-management/blob/b554a011c24e2dc33c60188efa66678741e3897e/src/app/edit/%5Bslug%5D/page.tsx#L31). The page content as stored in the collection can be obtained from [`/api/page/<title>`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/page/%5Bslug%5D/route.ts).

The [`SchemaForm`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/components/SchemaForm.tsx) component, which then uses other field components in that directory, is used to handle the form part of the content creation/editing page.

There is a [production collection](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/admin/pages/route.ts) and a [staging collection](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/staging/pages/route.ts). They're identical in setup (except that pages in the staging collection have an `user` attribute to identify the author). Non-admin users can only create new pages, or edit pages they've created, in the staging collection; see [`/api/staging/pages`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/staging/pages/route.ts). Admins can [perform CRUD on both collections](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/admin/pages/route.ts), as well as [moving pages from staging to production](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/staging/promote/route.ts).

## Tags

A page has a list of tags, stored as an array of strings, each being the tag name which uniquely identifies the tag. The tags then are stored in another collection that maps them to categories (which is a freeform string).

Only admins can CRUD tags.

## Images

Two Cloud Storage buckets are used to store the images, one for production and the other for staging; see [`/api/upload`](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/upload/route.ts). [Moving pages from staging to production](https://github.com/creativecomputingcookbook/cookbook-management/blob/main/src/app/api/staging/promote/route.ts) involves moving the images from one bucket to the other.