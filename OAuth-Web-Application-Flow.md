This guide will walk you through how to setup OAuth2 for API access on behalf of your clients using [web flow](https://developers.google.com/identity/protocols/OAuth2#webserver).

### Step 1 - Creating OAuth2 credentials

[Generate a **client ID and secret**](https://developers.google.com/google-ads/api/docs/oauth/cloud-project) by following the linked instructions, then come back to this page.

### Step 2 - Setting up the client library

1. In your **googleads_config.rb** file, insert your client ID and secret.

    ```
    c.client_id = INSERT_OAUTH2_CLIENT_ID_HERE
    c.client_secret = INSERT_OAUTH2_CLIENT_SECRET_HERE
    ```

1. In a terminal, navigate to the OAuth2 example.

    * [authenticate_in_web_application.rb](https://github.com/googleads/google-ads-ruby/blob/master/examples/authentication/authenticate_in_standalone_application.rb)

1. Use the `googleauth` library to generate an authorization URL from the client id, client secret, scope, and callback url as specified when setting up your cloud project.

    ```
    # Create an anti-forgery state token as described here:
    # https://developers.google.com/identity/protocols/OpenIDConnect#createxsrftoken
    state = SecureRandom.hex(16)

    user_authorizer = Google::Auth::UserAuthorizer.new(
        client_id, SCOPE, nil, callback_uri)
    authorization_url = user_authorizer.get_authorization_url(state: state)
    ```

1. In the code example, it prompts the user to visit a URL, but in a web application, you would likely redirect the user directly so it immediately prompts them to grant access.

  ![Consent screen allow](https://developers.google.com/ads/images/oauth2-consent-allow.png)

1. In your callback method, use `user_authorizer.get_credentials_from_code` to get a user credentials object that contains the `refresh_token`. In the example, it just prints this to the console. However, in your web application, you will likely want to store the user's token along with their ID in your database so you can retrieve it the next time they login to your system, so they do not have to re-grant authorization each time.