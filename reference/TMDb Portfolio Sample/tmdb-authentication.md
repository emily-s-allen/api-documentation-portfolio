---
title: TMDb Authentication
excerpt: Learn the basics of TMDb authentication and get an API Key
deprecated: false
hidden: false
metadata:
  robots: index
---
Before making any API calls with TMDb, you'll need to authenticate. TMDb's default authentication method for all requests is a bearer token. In the TMDb account settings interface, this token is called an API Read Access Token.

To obtain a token, log in to your account and navigate to your <Anchor target="_blank" href="https://www.themoviedb.org/settings/api">Account Settings</Anchor>. Open the API Settings section, and you should see a field for your API Read Access Token.&#x20;

Your API Read Access Token should always be kept secret from other users, client-side code, and public repositories. If you need to generate new credentials, you can do so from your <Anchor target="_blank" href="https://www.themoviedb.org/settings/api">TMDb API Settings page</Anchor>.

&#x20;

***

The API Read Access token should be sent as an Authorization header.

```text Authorization Header
Authorization: Bearer <your_access_token>
```

***

The base URL for all TMDb endpoints is: [https://api.themoviedb.org/3](https://api.themoviedb.org/3)

A real sample request will look like this:

```curl
curl --request GET \
	--url https://api.themoviedb.org/3/discover/movie \
	--header 'Authorization: Bearer <your_access_token>'
```

<br />
