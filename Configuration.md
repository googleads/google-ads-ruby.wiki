The Google Ads API requires that you specify both a developer token and an access token on each request, to authenticate that you are allowed to make that request.

The developer token indicates to the server that you are allowed to use the Google Ads API. The access token indicates to the server that you are authorized to read data from or make changes to the account on which you are operating. Both are required in order to successfully make a request.

## Using a configuration file

You can specify these in a configuration file that will be automatically loaded when you instantiate your GoogleAdsClient to start using the API. By default, the GoogleAdsClient will look in `~/google_ads_config.rb`.

The file format is:

    Google::Ads::GoogleAds::Config.new do |c|
      c.client_id = 'INSERT_CLIENT_ID_HERE'
      c.client_secret = 'INSERT_CLIENT_SECRET_HERE'
      c.refresh_token = 'INSERT_REFRESH_TOKEN_HERE'
      c.developer_token = 'INSERT_DEVELOPER_TOKEN_HERE'
    end

You can also specify a custom file location by passing it to the GoogleAdsClient as you instantiate it:

    client = Google::Ads::GoogleAds::GoogleAdsClient.new('path/to/config.rb')

## Configuring without a file

If you prefer, you can configure in-line as you instantiate the GoogleAdsClient like this:

    client = Google::Ads::googleAds::GoogleAdsClient.new do |c|
      c.client_id = 'INSERT_CLIENT_ID_HERE'
      c.client_secret = 'INSERT_CLIENT_SECRET_HERE'
      c.refresh_token = 'INSERT_REFRESH_TOKEN_HERE'
      c.developer_token = 'INSERT_DEVELOPER_TOKEN_HERE'
    end

You can also configure after instantiating using the `configure` method:

    client.configure do |c|
      # block body as above
    end