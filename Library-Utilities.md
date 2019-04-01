The Google Ads API Ruby Client Library comes with some utilities built into the GoogleAdsClient to make interacting with the API easier.

All of these utilities are accessible via the GoogleAdsClient, which is your entrypoint into using this library. The code examples below will assume you already have a GoogleAdsClient called `client`.

## FieldMaskUtil

In the Google Ads API, updates are done using a field mask. The field mask lists all the fields you intend to change with the update, and any specified fields that are not in the field mask will be ignored, even if sent to the server. You could create a field mask manually, by creating a `Google::Protobuf::FieldMask`, making an array populated with the names of all the fields you intend to change, and then assigning that to the field mask's `path` field.

If you prefer, you could use our built in field mask utility, which hides a lot of the specific details and allows you to generate field masks automatically by monitoring the changes you make to the entity's fields.

Here's an example for updating a campaign:

    campaign = client.resource(:Campaign)
    campaign.resource_name = client.path.campaign(customer_id, campaign_id)

    mask = client.field_mask.with campaign do
      campaign.status = client.enum(:CampaignStatus)::PAUSED
      campaign.network_settings = client.resource(:NetworkSettings)
      campaign.network_settings.target_search_network = client.wrapper.bool(false)
    end

First we create an empty Campaign object (more on this utility below). Then we set its resource name so that the API will know exactly which campaign it is we are updating (more on this utility below as well).

The block below uses the `client.field_mask.with` method on the campaign. At the end of this block, the utility will compare the current status of the campaign after the block with the initial status of the campaign before the block, and automatically produce a field mask enumerating the changed fields. You can pass the returned mask directly to the update call.

## PathLookupUtil

The path lookup util is a way to construct the resource name of an entity if you know all of the relevant IDs related to that entity. For example, a campaign resource name is in the format `customers/#{customer_id}/campaigns/#{campaign_id}`, so if you knew the customer ID and the campaign ID, you could use the path lookup util to construct the full resource name.

The code to do this is:

    client.path.campaign(customer_id, campaign_id)

You can use other entity names as well, which take different IDs depending on the final form of the resource name.

## ProtoLookupUtil

The proto lookup util allows you to look up and create instances of services, operations, enumerations, and resources without needing to worry about API version numbers or long namespaces.

You don't have to use this utility, and could instantiate a campaign for example like this:

    campaign = Google::Ads::GoogleAds::V0::Resources::Campaign.new

The proto lookup util allows you to shortcut this if you prefer:

    campaign = client.resource(:Campaign)

When fetching a resource, service, or operation, an instance of that entity will be returned to you. When fetching an enumeration, a reference to the class will be returned so that you can then use the `::` operator to fetch the specific value you need:

    client.enum(:CampaignStatus)::PAUSED

It is recommended to use the `client.service` method for fetching services even if you don't use this utility for any other use cases, because there is extra logic built into the `client.service` method to pass along your developer token and authentication details, which you would have to handle manually if you bypassed it.

## WrapperUtil

Most fields in the Google Ads API use wrapper classes rather than primitive value types. For example, the campaign's `name` field is a `Google::Protobuf::StringValue`, not a `String`. This is done because some fields have a meaningful difference between the default value and no value, which is enabled by wrapper classes. They exist on all fields in the API for consistency, so that you can expect each field to work the same.

As usual, you an bypass this utility and use the wrapper classes manually. If you prefer, the built in shortcut can be used like this:

    campaign.name = client.wrapper.string("Example Campaign")