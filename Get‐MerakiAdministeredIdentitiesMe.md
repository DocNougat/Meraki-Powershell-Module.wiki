## Get-MerakiAdministeredIdentitiesMe

#### Description

The `Get-MerakiAdministeredIdentitiesMe` function is a PowerShell function that allows you to retrieve information about the user who is authenticated to the Meraki API. This function can be useful for verifying the identity of the user and for obtaining details about the user, such as the name and email address.

#### Syntax

    Get-MerakiAdministeredIdentitiesMe -AuthToken <string>

#### Parameters

*   `AuthToken`: A string representing the API key that will be used to authenticate the request to the Meraki API. This parameter is required and must be specified when calling the function. The API key is used to identify the user who is authenticated to the API, and is required in order to access the API.

#### Return Values

The function "Get-MerakiAdministeredIdentitiesMe" returns a JSON object with the following properties:

*   `name` : A string representing the name of the user associated with the authentication token.
*   `email` : A string representing the email address of the user associated with the authentication token.
*   `lastUsedDashboardAt` : A string representing the date and time the user last accessed the Meraki dashboard.
*   `authentication` : An object containing details about the user's authentication settings.
    *   `mode` : A string representing the authentication mode used by the user.
    *   `api` : An object containing details about the user's API key authentication settings.
        *   `key` : An object containing details about the user's API key, including whether it was created.
    *   `twoFactor` : An object containing details about whether two-factor authentication is enabled for the user.
    *   `saml` : An object containing details about whether SAML authentication is enabled for the user.

#### Examples

    # Retrieve user information using an API key stored in a variable
        $AuthToken = "abc123def456"
        $userInfo = Get-MerakiAdministeredIdentitiesMe -AuthToken $AuthToken
        # Print the user information object
        $userInfo

#### Notes

The `Get-MerakiAdministeredIdentitiesMe` function makes an HTTP GET request to the `/administered/identities/me`endpoint of the Meraki API. The API key provided in the `AuthToken` parameter is passed in the `X-Cisco-Meraki-API-Key` header. The function takes one parameter: the `AuthToken`, which is the API key that will be used to authenticate the request to the Meraki API. The `Get-MerakiAdministeredIdentitiesMe` function processes the response from the API and returns an object containing information about the authenticated user as the output of the function. The object includes details such as the name, email address, and organization ID of the user.

#### Requirements

In order to use the `Get-MerakiAdministeredIdentitiesMe` function, you must have the following:

*   Access to a Meraki dashboard with a valid API key.

#### See Also

*   [Meraki API documentation: Get Administered Identities Me](https://developer.cisco.com/meraki/api-v1/get-administered-identities-me/)