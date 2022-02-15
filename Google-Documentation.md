## Overview

Sign in with Google allows the user to use their premade google account while sharing their profile information with our platform.

> **Important note:** *IE is not listed as a supported browser, google sign-ins one-tap feature is not compatible with IOS with any browser or macOS with safari.*

## Setup

We'll need to get a client ID from Google for use with their API. This can be done at https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid 

both http://localhost and http://localhost: "port" must be added to the Authorized **Javascript origins box** for local testing.

> **Note:** Google One Tap can only be displayed in HTTPS domains.

## Load the Library

On any page, the user might sign in on you must include the following snippet.

> \<script src="https://accounts.google.com/gsi/client" async defer>\</script> 

> We recommend that you set up your components as follows: 
>- Add a Sign In With Google button on your main login pages.
>- Add Google One Tap to all pages on your site and enable its Automatic sign-in option.

#### Button Rendering

Can be done with HTML or JS

**HTML**
```
<div id="g_id_onload"
    data-client_id="YOUR_GOOGLE_CLIENT_ID"
    data-login_uri="https://your.domain/your_login_endpoint"
    data-auto_prompt="false">
</div>
<div class="g_id_signin"
    data-type="standard"
    data-size="large"
    data-theme="outline"
    data-text="sign_in_with"
    data-shape="rectangular"
    data-logo_alignment="left">
</div>
```

**Javascript**
```
<script>
        function handleCredentialResponse(response) {
          console.log("Encoded JWT ID token: " + response.credential);
        }
        window.onload = function () {
          google.accounts.id.initialize({
            client_id: "YOUR_GOOGLE_CLIENT_ID",
            callback: handleCredentialResponse
          });
          google.accounts.id.renderButton(
            document.getElementById("buttonDiv"),
            { theme: "outline", size: "large" }  // customization attributes
          );
          google.accounts.id.prompt(); // also display the One Tap dialog
        }
    </script>
    <div id="buttonDiv"></div> 
```

#### Credential Handling

After user consent is given, Google returns a JSON Web Token (JWT) credential known as an ID token to either the user's browser or directly to a login endpoint hosted by your platform.

Where you choose to receive the JWT depends upon if you render the button using HTML or JavaScript and if popup or redirect UX mode is used.

**HTML you can set either:**

- data-callback to return the JWT to your callback handler, or
- data-login_uri for Google to send the JWT directly to your login endpoint using a POST request.
  
If both values are set, data-callback takes precedence over data-login_uri. For example, this may be useful when a callback handler is used during debugging.

**Javascript**
- you must set a callback, popup mode does not support redirects when rending the button in JavaScript. If set, login_uri is ignored.

**EX:**

```
<div id="g_id_onload"
     data-client_id="YOUR_GOOGLE_CLIENT_ID"
     data-callback="handleCredentialResponse">
</div>
<script>
  function handleCredentialResponse(response) {
     // decodeJwtResponse() is a custom function defined by you
     // to decode the credential response.
     const responsePayload = decodeJwtResponse(response.credential);

     console.log("ID: " + responsePayload.sub);
     console.log('Full Name: ' + responsePayload.name);
     console.log('Given Name: ' + responsePayload.given_name);
     console.log('Family Name: ' + responsePayload.family_name);
     console.log("Image URL: " + responsePayload.picture);
     console.log("Email: " + responsePayload.email);
  }
</script>
```

> **Note:** You cannot set both the data-login_uri attribute and the data-callback attribute.

```
```

**Redirect mode**

Using ***redirect*** UX mode performs the sign-in UX flow using full-page redirection of the user's browser, and Google returns the JWT directly to your login endpoint using a POST request. This is generally a more intrusive experience for users but is considered to be the most secure sign-in method.

When rendering the button using
- **HTML** optionally set data-login_uri to the URI of your login endpoint.
- **JavaScript** optionally set login_uri to the URI of your login endpoint.

>**Note:** Use HTTPS and an absolute URI when setting data-login_uri or login_uri. For example, https://example.com/path

> HTTP is only allowed when using localhost during development

```
```
For additional information visit [Googles Documentation](https://developers.google.com/identity/gsi/web/guides/overview)

Google also provides a [code generator](https://developers.google.com/identity/gsi/web/tools/configurator) for ease of use.