### Requirements

- Your Moodle site must use HTTPS.

- You must use a Google Workspace organizational account. It is possible to create the keys with a personal account, but you will have to go through Google verification before using it in production.

- Teachers who will use the Google Meet™ for Moodle plugin must also have an account with the same organization. If you intend to create the keys with a personal account, this is not necessary.

### Criar um projeto do Google

To set up an OAuth 2 client with Google, log in to the [Google Developers Console](https://console.developers.google.com/project) and click the arrow by 'Select a project'.

![selectaproject](https://ronefel.nimbusweb.me/box/attachment/8668581/pyqeu38fle5wb762xymo/EWMDoZr7kt5EYovI/selectaproject.png)

Click 'Create a new project'

![newproject](https://ronefel.nimbusweb.me/box/attachment/8668585/8coy6q7zeawrtiheo1ip/4Z1VLbv0nYNYeQ7T/newproject.png)

Give it a name. The name is not visible to anyone so you can choose any name you like.

![projectname](https://ronefel.nimbusweb.me/box/attachment/8668587/mww1uumsw1kdckgyktb7/SRb0eYgkWIU7HhqQ/projectname.png)

### Enable Google APIs

For the Google Meet™ for Moodle plugin to work, you need to enable the Google Calendar API and the Google Drive API.

[Open the API library](https://console.developers.google.com/apis/library) in the Google API console. The API Library lists all available APIs, grouped by product family and popularity.

Search the **Google Calendar API** and click the Enable button.

![enablecalendarapi](https://nimbusweb.me/box/attachment/4862998/m3floatnm6dm0d7ckx94/BWqkcGJaRiILrsev/enablecalendarapi.png)

Search the **Google Drive API** and click the Enable button.

![enabledriveapi](https://nimbusweb.me/box/attachment/4863004/fgzh36wg2n0oastq4kal/AzqXiRIXHIIPab9F/enabledriveapi.png)

If prompted, accept the API Terms of Service.

### Get ID and secret key

Open the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs & Services" console.

Click **Create credentials > OAuth client ID**.

![createclientid](https://nimbusweb.me/box/attachment/4863109/viqz7ylh47wnnpizvfwe/mI1aue38yTOccgzU/createclientid.png)

To create an OAuth client ID, you must first set a product name on the consent screen, click **Configure consent screen** button.

If you are creating with a Google Workspace organizational account, select **Internal** in the User type section. Remembering that teachers who will use the Google Meet™ for Moodle plugin must also have an account in the same organization.

> If you don't have an organizational account, you'll need to select **External** and go through the Google verification process. To learn more, visit [Unverified Apps](https://support.google.com/cloud/answer/7454865?hl=en&ref_topic=3473162) and [Verify your site ownership](https://support.google.com/webmasters/answer/9008080?visit_id=638178599854720813-1485838088&rd=1).

In step 1, **OAuth consent screen**, enter your Moodle site data. This is where you provide the public information that is shown to users when they are asked to authorise your application. Setting a product name is the minimum information that is required, but the more information you provide here - the more confidence users will have when granting this authorisation.

![appinformation](https://ronefel.nimbusweb.me/box/attachment/8668599/u3vo0uv83v6clwol5to5/Dhne4GZQJuftg3ak/appinformation.png)

In step 2, **Scopes**, click the **Add or remove scopes** button and add the scopes below:
* https://www.googleapis.com/auth/calendar.events
* https://www.googleapis.com/auth/drive

![addscopes](https://nimbusweb.me/box/attachment/4863249/gs57ei43wa3p09lz4rrm/1vFZWE9rGZbb1rhD/addscopes.png)

Click the **Save and continue** button.

Return to the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs and services" console. Click **Create credentials > OAuth client ID** again.

In Application type, select the Web application.

![selectwebapplication](https://nimbusweb.me/box/attachment/4863100/a6hzyv9oel8q7g3baaqo/ErUefqlpGZHHwsZn/selectwebapplication.png)

Click to add an authorised redirect URI. This must be set to "your moodle site url + /admin/oauth2callback.php". If your Moodle site was accessible at https://lemon.edu/ then this callback URL should be set to https://lemon.edu/admin/oauth2callback.php.

![createoauthclientid](https://ronefel.nimbusweb.me/box/attachment/8668637/83ykv56wh10vt3126c7t/GSkVuuiHJA5lpN6H/createoauthclientid.png)

When you have saved the information on this page, Google will give you the client ID and client secret that you need to enter into Moodle.

![oauthclientcreated](https://ronefel.nimbusweb.me/box/attachment/8668648/we630qdfw6dnyzmoi7ml/TQpfOXWCO4SyJGbg/oauthclientcreated.png)

### Create Google OAuth service

Go to Site Administration > Server > OAuth 2 Services and click to add a Google service.

![oauth2services](https://ronefel.nimbusweb.me/box/attachment/8668743/2evrwx1s1tfetaoauvox/dQB1WV4LV3dWgo2w/oauth2services.png)

Enter the Name, Client ID, Client secret and in the option 'This service will be used' select 'Only internal services'. Do not change the other fields.

![createnewservicegoogle](https://ronefel.nimbusweb.me/box/attachment/8668750/obqhxywdo59ykoo3f9uv/tZa1f0cFohF8f7eN/createnewservicegoogle.png)
