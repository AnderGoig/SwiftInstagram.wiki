In order to **authenticate** Instagram users you have **two options** ✌️

You can **use the included authentication method** in SwiftInstagram, which will handle the authentication process for you. **Or use your own one** and let SwiftInstagram know the access token.

### SwiftInstagram authentication

SwiftInstagram uses client side (implicit) authentication, so you must **uncheck** the option "**Disable implicit OAuth**" from the _Security_ tab of your [Instagram client](https://www.instagr.am/developer/clients/manage/).

Copy the **Client ID** from your client and paste it inside your `Info.plist` file with `InstagramClientId` as the key. Do the same with your **redirection URI** and the `InstagramRedirectURI` key.

<p align="center">
    <img src="https://rawgit.com/AnderGoig/SwiftInstagram/master/.assets/Info.plist-File.png" alt="Info.plist">
</p>

```swift
let api = Instagram.shared

// Login
api.login(from: navigationController!, success: {
    // Do your stuff here ...
}, failure: { error in
    print(error.localizedDescription)
})

// Returns whether a user is currently authenticated or not
let _ = api.isAuthenticated

// Logout
api.logout()
```

You can also specify the [login permissions](https://www.instagram.com/developer/authorization/) with the optional `withScopes` parameter. By default, it is set to `.basic` access only, however, you can request multiple scopes at once:

```swift
api.login(from: ..., withScopes: [.likes, .comments, .followerList], ... )
```

### Your own way

As I said, is not mandatory to use the previous method. If you already own an access token you could just use the following:

```swift
Instagram.shared.storeAccessToken(<YOUR ACCESS TOKEN>)
```

## Next
Let's go! :sunglasses: Now you can start [[requesting some data|Data-Retrieval]] from Instagram.