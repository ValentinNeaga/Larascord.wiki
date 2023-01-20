# `Invalid OAuth2 redirect_uri`
This error occurs when your `redirect_uri` is not listed in your application's OAuth2 redirects.
If you are sure your `redirect_uri` is correct, make sure that `APP_URL` is correct in `.env`.

# `cURL error 60: SSL certificate problem: unable to get local issuer certificate`
This issue is not caused by Larascord. You can find a fix in [#27](https://github.com/JakyeRU/Larascord/issues/27).

# `The Authorization Code is Invalid`
This error usually occurs when the variable `LARASCORD_CLIENT_SECRET` in the `.env` file is invalid.

Note that `LARASCORD_CLIENT_SECRET` is not the access token. This secret can be found in the `OAuth2` tab of the application.