SwiftInstagram uses client side (implicit) authentication, so you must **uncheck** the option "**Disable implicit OAuth**" from the _Security_ tab of your [Instagram client](https://www.instagr.am/developer/clients/manage/).

Then, copy the **Client ID** from your client and paste it inside your `Info.plist` file with `InstagramClientId` as the key. Do the same with your redirection URI for the `InstagramRedirectURI` key.

<p align="center">
    <img src="https://rawgit.com/AnderGoig/SwiftInstagram/develop/.assets/Info.plist-File.png" alt="Info.plist">
</p>

### Authentication

```swift
let api = Instagram.shared

// Login
api.login(navController: navigationController!, redirectURI: "YOUR REDIRECTION URI GOES HERE", success: {
    // Do your stuff here ...
}, failure: { error in
    print(error)
})

// Returns whether a session is currently available or not
let _ = api.isSessionValid()

// Logout
api.logout()
```

You can also specify the [login permissions](https://www.instagram.com/developer/authorization/) with the optional `scopes` parameter. By default, it is set to basic access, however, you can request multiple scopes at once:

```swift
api.login(navController: ..., scopes: [.likes, .comments], redirectURI: ... )
```

## Next
Let's go! :sunglasses: Now you can start [[requesting some data|Data-Retrieval]] from Instagram.