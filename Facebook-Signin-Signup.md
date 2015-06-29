Facebook Signin
===============

_**Note:** For sake of simplicity, Facebook Signin/Signup can only be used standalone. It can't be used in parallel with normal signin/singup flow._

To activate it:

1. Create a [Facebook Canvas](https://developers.facebook.com/quickstarts/?platform=canvas) page app.
2. Go to the **Dashboard** of your new app on https://developers.facebook.com/ -> **My Apps**
3. Go to **Settings** -> **+ Add Platform** select **Website**. On **Site URL** put the domain of your DemocracyOS instance. _e.g.: https://demo.democracyos.org_
4. Go to **Settings** -> **Advanced** Tab -> **Deauthorize Callback URL** and put your domain plus `/auth/facebook/deauthorize`. _e.g.: `https://demo.democracyos.org/auth/facebook/deauthorize`_
5. Set the environment variables (or edit your `config/{environment}.json` file):
  * `FACEBOOK_SIGNIN`: `true`
  * `AUTH_FACEBOOK_CLIENT_ID`: The **App ID** of your newly created FB app.
  * `AUTH_FACEBOOK_CLIENT_SECRET`: The **App Secret** of your newly created FB app.
