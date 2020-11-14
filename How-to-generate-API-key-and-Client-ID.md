### Get a Google Account
First, [sign up](https://www.google.com/accounts){:target="_blank"} for a Google Account if you do not already have one.

### Create a Google project
Go to the [Google API Console](https://console.developers.google.com/project). Click **Create project**, enter a name, and click **Create**.

### Enable Google APIs
Next, decide which Google APIs your application needs to use and enable them for your project. Use the [APIs Explorer](https://developers.google.com/apis-explorer/) to explore Google APIs that the JavaScript client library can work with.
To enable an API for your project, do the following:
1. [Open the API Library](https://console.developers.google.com/apis/library) in the Google API Console. If prompted, select a project or create a new one. The API Library lists all available APIs, grouped by product family and popularity.
2. If the API you want to enable isn\'t visible in the list, use search to find it.
3. Select the API you want to enable, then click the&nbsp;<strong>Enable</strong>&nbsp;button.
4. If prompted, enable billing.
5. If prompted, accept the API\'s Terms of Service.

### Get access keys for your application
Google defines two levels of API access:
<table class="table table-bordered table-condensed table-striped">
  <tbody>
    <tr>
      <th>Level</th>
      <th>Description</th>
      <th>Requires:</th>
    </tr>
    <tr>
      <td>Simple</td>
      <td>API calls do not access any private user data</td>
      <td>API key</td>
    </tr>
    <tr>
      <td>Authorized</td>
      <td>API calls can read and write private user data, or the application\'s own data</td>
      <td>OAuth 2.0 credentials</td>
    </tr>
  </tbody>
</table>
  
### To acquire an API key for simple access, do the following:
1. Open the [Credentials](https://console.developers.google.com/apis/credentials) in the "APIs Services" console.
2. Click **Create credentials > API key** and select the appropriate key type.
To keep your API keys secure, follow the [best practices for securely using API keys](https://support.google.com/cloud/answer/6310037).

### To acquire OAuth 2.0 credentials for authorized access, do the following:
1. Open the [Credentials page](https://console.developers.google.com/apis/credentials) in the "APIs & Services" console.
2. Click **Create credentials > OAuth client ID** and select the appropriate Application type.
For information about using OAuth 2.0 credentials, see the [Authentication](https://developers.google.com/api-client-library/javascript/features/authentication) page.