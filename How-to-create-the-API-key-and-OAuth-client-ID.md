### Requirements

- Your Moodle site must use HTTPS.

- You must use a Google Workspace organizational account (formerly G Suite) to create the keys. It is possible to create the keys with a personal account, but you will have to go through Google verification before using it in production.

- Teachers who will use the Google Meet™ for Moodle plugin must also have an account with the same organization. If you intend to create the keys with a personal account, this is not necessary.

### Create a Google project

Go to the [Google API Console](https://console.developers.google.com/project). Click **Create project**, enter a name, and click **Create**.
![createproject](https://nimbusweb.me/box/attachment/4862985/crqyqsydxizgy2z6n8ln/42DZLY3WHTgpEzrl/createproject.png)

### Enable Google APIs

For the Google Meet™ for Moodle plugin to work, you need to enable the Google Calendar API and the Google Drive API.

To enable the APIs, do the following:
1. [Open the API library](https://console.developers.google.com/apis/library) in the Google API console. The API Library lists all available APIs, grouped by product family and popularity.
2. Search the **Google Calendar API** and click the Enable button.
![enablecalendarapi](https://nimbusweb.me/box/attachment/4862998/m3floatnm6dm0d7ckx94/BWqkcGJaRiILrsev/enablecalendarapi.png)
3. Search the **Google Drive API** and click the Enable button.
![enabledriveapi](https://nimbusweb.me/box/attachment/4863004/fgzh36wg2n0oastq4kal/AzqXiRIXHIIPab9F/enabledriveapi.png)
4. If prompted, accept the API Terms of Service.

### Get access keys

To acquire the API key, do the following:

1.  Open the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs & Services" console.
2.  Click **Create credentials > API key**.
![createapikey](https://nimbusweb.me/box/attachment/4863017/cn73dp9stlph2gfci0oy/gptPL6uVTz7Xscwl/createapikey.png)
3.  Edit the newly created API key.
4.  Select HTTP referrers (web sites) in the Application restrictions section.
5.  Input at least one restriction in the Website restrictions section. To learn more visit [Adding HTTP restrictions](https://cloud.google.com/docs/authentication/api-keys?hl=en&visit_id=637409763149561891-468274355&rd=1#adding_http_restrictions)
![restrictapikey](https://nimbusweb.me/box/attachment/4863118/hc9uy2vivgr2omszcb3h/399KsrQEFwlYE4Vk/restrictapikey.png)
6.  Click the **Save** button.


To acquire the OAuth client ID, do the following:

1.  Open the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs & Services" console.
1.  Click **Create credentials > OAuth client ID**.
![createclientid](https://nimbusweb.me/box/attachment/4863109/viqz7ylh47wnnpizvfwe/mI1aue38yTOccgzU/createclientid.png)
1.  To create an OAuth client ID, you must first set a product name on the consent screen, click **Configure consent screen** button.
1.  If you are creating with a Google Workspace organizational account, select **Internal** in the User type section. Remembering that teachers who will use the Google Meet™ for Moodle plugin must also have an account in the same organization.
    > If you don't have an organizational account, you'll need to select **External** and go through the Google verification process. To learn more, visit [Unverified Apps](https://support.google.com/cloud/answer/7454865?hl=en&ref_topic=3473162).
1.  In step 1, **OAuth consent screen**, enter your Moodle site data.
1.  In step 2, **Scopes**, click the **Add or remove scopes** button and add the scopes below:
    * https://www.googleapis.com/auth/calendar.events
    * https://www.googleapis.com/auth/drive
![addscopes](https://nimbusweb.me/box/attachment/4863249/gs57ei43wa3p09lz4rrm/1vFZWE9rGZbb1rhD/addscopes.png)
1.  Click the **Save and continue** button.
1.  Return to the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs and services" console.
1.  Click **Create credentials > OAuth client ID** again.
1.  In Application type, select the Web application.
![selectwebapplication](https://nimbusweb.me/box/attachment/4863100/a6hzyv9oel8q7g3baaqo/ErUefqlpGZHHwsZn/selectwebapplication.png)
1.  Enter the URL of your Moodle site in the Authorized JavaScript origins section.
![authorizedorigins](https://nimbusweb.me/box/attachment/4863136/eu6z1ubxdazblv8mqw1m/3S1dCTeKXq9mF29J/authorizedorigins.png)
1.  Click the **Save** button.


Return to the [Credentials page](https://console.developers.google.com/apis/credentials) to view the keys.

> ©2018 Google LLC All rights reserved.<br/>
> Google Meet and the Google Meet logo are registered trademarks of Google LLC.