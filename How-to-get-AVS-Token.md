# DEPRECATED

Here is the new way to get an AVS token:

```
$ npm run avs-token-helper
$ npm run avs-refreshToken-helper
```
---------------

**Reference:** https://miguelmota.com/blog/alexa-voice-service-authentication/

> Here I am going to walk you through on how to retrieve an access token in order to be able to interact with the Alexa Voice Service by using cURL.

# Set up AVS Device Type

If you haven't already, go into the [Alexa Developer Console](https://developer.amazon.com/edw/home.html#/avs/list) and register a new Device as Product Type:

![image](https://cloud.githubusercontent.com/assets/2917613/26531601/23986f3c-43e4-11e7-81c7-65e28f3b7b20.png)

Next give your device a unique Device Type ID. I am using `test_device` in this example:

![image](https://cloud.githubusercontent.com/assets/2917613/26531612/398ab052-43e4-11e7-9ff0-1279bb83cde0.png)

Select the Alexa Voice Service Sample App Security Profile as the Security Profile, and take note of the `Client ID` and `Client Secret` since we will be using that later.

![image](https://cloud.githubusercontent.com/assets/2917613/26531616/53260c32-43e4-11e7-922c-31a551189700.png)

In Web Settings we can configure the Allowed Return URLs. For this example the default `https://localhost:9745/authresponse` URL is fine. Take note of it since we will be using it later.

![image](https://cloud.githubusercontent.com/assets/2917613/26531621/668da26c-43e4-11e7-89ef-7053eced1b3d.png)

Fill out the info required in `Device Details` page:

![image](https://cloud.githubusercontent.com/assets/2917613/26531624/7875fd76-43e4-11e7-842a-a8cb64bc367c.png)

We **do not** need `Amazon Music` for this example:

![image](https://cloud.githubusercontent.com/assets/2917613/26531631/98fe076e-43e4-11e7-911d-9ebf9d5109d1.png)

# Retrieve Auth Code

Here we are going to generate the authentication URL which should be opened in a browser and then be prompted to login with Amazon. The user will then be redirected to the redirect URI we have configured after logging in. The redirect URI will contain the authentication `code` as a URL parameter which we will be using later to retrieve our access token.

Here is a bash script to generate the authentication URL. Configure the setting variables to your own. The device serial number can be anything we want.

```bash
CLIENT_ID="amzn1.application-oa2-client.796ab90fc5844fdbb8efc1739..."
DEVICE_TYPE_ID="test_device"
DEVICE_SERIAL_NUMBER=123
REDIRECT_URI="https://localhost:9745/authresponse"
RESPONSE_TYPE="code"
SCOPE="alexa:all"
SCOPE_DATA="{\"alexa:all\": {\"productID\": \"$DEVICE_TYPE_ID\", \"productInstanceAttributes\": {\"deviceSerialNumber\": \"${DEVICE_SERIAL_NUMBER}\"}}}"

function urlencode() {
  perl -MURI::Escape -ne 'chomp;print uri_escape($_),"\n"'
}

AUTH_URL="https://www.amazon.com/ap/oa?client_id=${CLIENT_ID}&scope=$(echo $SCOPE | urlencode)&scope_data=$(echo $SCOPE_DATA | urlencode)&response_type=${RESPONSE_TYPE}&redirect_uri=$(echo $REDIRECT_URI | urlencode)"

open ${AUTH_URL}
```

Sometimes the `open` command doesn't work replace it with available web browser, for instance I have Firefox on my machine and replaced it with a `firefox ${AUTH_URL}`

Make the script executable:

```sh
$ chmod u+x auth_code.sh
```

Run the script:

```
$ ./auth_code.sh
```

We will be asked to log in with Amazon:

![image](https://cloud.githubusercontent.com/assets/2917613/26531648/e639207c-43e4-11e7-848e-bb97c3ab849f.png)

Once logged in, we will be redirected to the redirect URI we have set earlier.

Browser url should look like this:

```
https://localhost:9745/authresponse?code=ANcUMLaDrkMtCwUSrIqc&scope=alexa%3Aall
```

We will not actually see a webpage since we don't have anything running on that port. That's fine since we're just testing and all we need is to get the `code` parameter value from the url. In a real world application we will need a web server with SSL enabled. My Generate Self-Signed SSL Certificate blog post walks you through on how to generate an SSL certificate for testing purposes.

# Retrieve Access Token

Now we trade in that `code` token we got earlier for an access token in order to make requests to the Alexa Voice Service API.

Here is a bash script to do that. Configure the setting variables to your own. Remember to update the code to the `code` we got from the previous step.

In `auth_token.sh`:

```bash
CLIENT_ID="amzn1.application-oa2-client.796ab90fc5844fdbb8efc1739..."
CLIENT_SECRET="1e3a306483c78510d4cdeb05e0a522f7ec3c1629ae1d53c325bfc..."
CODE="ANcUMLaDrkMtCwUSrIqc"
GRANT_TYPE="authorization_code"
REDIRECT_URI="https://localhost:9745/authresponse"

curl -X POST --data "grant_type=${GRANT_TYPE}&code=${CODE}&client_id=${CLIENT_ID}&client_secret=${CLIENT_SECRET}&redirect_uri=${REDIRECT_URI}" https://api.amazon.com/auth/o2/token
```

We should now have an access token and refresh token returned in a JSON response:

```json
{ 
  "access_token":"Atza|IQEBLjAsAhRN1wbDKtAXQ3OyvBspG_jUfn_EtQIUDGVeSG4qNMd9cFD8GOTKCYfQGF82Vd3sbhduBM8Y0_7YfLMmsrWEa5-QX_YvAqDXKszGmunesOPCLFdSlwmfRI6x5RhFRtraVlE6iIjWWus5qm8So4R2WpAls5fVJVpLrEvDt_fn4jpbNG1TTJizHOrpZRuAMd72HDGSYVarzI48BiyjMFZfxRj1TnlGz2rHiKEXTFuTYVkuUNjYseVpMhyzdhw6e_KCZUm-H7Ux9XJ5t0grYlkAjAgb2cpFP8_2NTtJ35kOmV5xKar3J2bfL894CqgTSqAMhidCVlcrAR4TBB52LG4jV29bUwzaht9uN3Mu982qjHpzhlS7ZE6ecfseGM4vbTMYyGlGn3zX7cwg6FVS8w",
  "refresh_token":"Atzr|IQEBLjAsAhQIShi_1Jd-lnnoqHG_vZCoO307PgIUNyEfeDoAFuLIhyBVLAvZBSqexSUiPqEwBYVHRhOwaTbrHEAOcdGuTwW2U_f-BghCMzsbaLadcdFqTPaKeVEoUyCN5Msf3P44lKGZsbteRKteFD4fhAiUGtajvVG_OnDyl3Bcokuv-ApmVgLFwBE5ZpEXhD6f5An-9_ATLy4goMrZAyQoXRiCQseEmytL3B2RWt2NmNKTgAv3pSCXqbX3xbLHeP1vXnMKI8CjVUqSF910J9pIOYT_cD4hJf80WqHCCXPLqpi2BreUOcwvSwNdM4SVc1tnzzN1LCbDLAyCOTXf8CO-3BwtOcOE9MJ2wiiW9EMD9jp051pC1MgRadGRZ42X43fhIozLhXf4J-DVeSZapOa6Cw",
  "token_type":
  "bearer",
  "expires_in":3600
}
```

# Retrieve Access Token from Refresh Token

The refresh token is used to retrieve another fresh access token after it has expired.

`refresh_token.sh`:

```bash
REFRESH="Atzr|IQEBLjAsAhQIShi_1Jd-lnnoqHG_vZCoO307P..."
CLIENT_ID="amzn1.application-oa2-client.796ab90fc5844fdbb8efc1739..."
CLIENT_SECRET="1e3a306483c78510d4cdeb05e0a522f7ec3c1629ae1d53c325bfc..."
GRANT_TYPE="refresh_token"
REDIRECT_URI="https://localhost:9745/authresponse"

curl -X POST --data "grant_type=${GRANT_TYPE}&refresh_token=${REFRESH}&client_id=${CLIENT_ID}&client_secret=${CLIENT_SECRET}&redirect_uri=${REDIRECT_URI}" https://api.amazon.com/auth/o2/token
```

The JSON response will contain the new `access token` and `refresh token`.