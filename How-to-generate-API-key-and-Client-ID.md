### Get a Google Account

First, [sign up](https://www.google.com/accounts) for a Google Account if you do not already have one.

### Create a Google project

Go to the [Google API Console](https://console.developers.google.com/project). Click **Create project**, enter a name, and click **Create**.

### Enable Google APIs

For the Google Meet plug-in to work, you need to enable the Google Calendar API and the Google Drive API.

To enable the APIs, do the following:
1. Open the API library in the Google API console. The API Library lists all available APIs, grouped by product family and popularity.
2. Search the Google Calendar API and click the Enable button.
3. Search the Google Drive API and click the Enable button.
4. If prompted, activate billing.
5. If prompted, accept the API Terms of Service.

### Get access keys

To acquire the API key, do the following:

1.  Open the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs & Services" console.
2.  Click **Create credentials > API key**. We'll look at access restrictions in the next topic.

#### To acquire the OAuth client ID, do the following:

1.  Open the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs & Services" console.
2.  Click **Create credentials > OAuth client ID** and select the appropriate Application type.

For information about using OAuth 2.0 credentials, see the [Authentication](https://developers.google.com/api-client-library/javascript/features/authentication) page.