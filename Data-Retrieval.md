All of the following functions are very similar and straightforward, here's an example of retrieving recent media:

```swift
let api = Instagram.shared

api.recentMedia(fromUser: "self", count: 5, success: { (mediaSet) in
    // Do your stuff here ...
}, failure: { (error) in
    print(error.localizedDescription)
})
```

#### Users - [SwiftInstagram docs](https://andergoig.github.io/SwiftInstagram/Classes/Instagram.html#/User%20Endpoints) - [Official docs](http://instagr.am/developer/endpoints/users/)

```swift
api.user(_ userId: String, success: SuccessHandler<InstagramUser>? = default, failure: FailureHandler? = default)
api.recentMedia(fromUser userId: String, maxId: String = default, minId: String = default, count: Int = default, success: SuccessHandler<[InstagramMedia]>? = default, failure: FailureHandler? = default)
api.userLikedMedia(maxLikeId: String = default, count: Int = default, success: SuccessHandler<[InstagramMedia]>? = default, failure: FailureHandler? = default)
api.search(user query: String, count: Int = default, success: SuccessHandler<[InstagramUser]>? = default, failure: FailureHandler? = default)
```

#### Relationships - [SwiftInstagram docs](https://andergoig.github.io/SwiftInstagram/Classes/Instagram.html#/Relationship%20Endpoints) - [Official docs](http://instagr.am/developer/endpoints/relationships/)

```swift
api.userFollows(success: SuccessHandler<[InstagramUser]>? = default, failure: FailureHandler? = default)
api.userFollowers(success: SuccessHandler<[InstagramUser]>? = default, failure: FailureHandler? = default)
api.userRequestedBy(success: SuccessHandler<[InstagramUser]>? = default, failure: FailureHandler? = default)
api.userRelationship(withUser userId: String, success: SuccessHandler<InstagramRelationship>? = default, failure: FailureHandler? = default)
api.follow(user userId: String, success: SuccessHandler<InstagramRelationship>? = default, failure: FailureHandler? = default)
api.unfollow(user userId: String, success: SuccessHandler<InstagramRelationship>? = default, failure: FailureHandler? = default)
api.approveRequest(fromUser userId: String, success: SuccessHandler<InstagramRelationship>? = default, failure: FailureHandler? = default)
api.ignoreRequest(fromUser userId: String, success: SuccessHandler<InstagramRelationship>? = default, failure: FailureHandler? = default)
```

#### Media - [SwiftInstagram docs](https://andergoig.github.io/SwiftInstagram/Classes/Instagram.html#/Media%20Endpoints) - [Official docs](http://instagr.am/developer/endpoints/media/)

```swift
api.media(withId id: String, success: SuccessHandler<InstagramMedia>? = default, failure: FailureHandler? = default)
api.media(withShortcode shortcode: String, success: SuccessHandler<InstagramMedia>? = default, failure: FailureHandler? = default)
api.searchMedia(lat: Double = default, lng: Double = default, distance: Int = default, success: SuccessHandler<[InstagramMedia]>? = default, failure: FailureHandler? = default)
```

#### Comments - [SwiftInstagram docs](https://andergoig.github.io/SwiftInstagram/Classes/Instagram.html#/Comment%20Endpoints) - [Official docs](http://instagr.am/developer/endpoints/comments/)

```swift
api.comments(fromMedia mediaId: String, success: SuccessHandler<[InstagramComment]>? = default, failure: FailureHandler? = default)
api.createComment(onMedia mediaId: String, text: String, failure: FailureHandler? = default)
api.deleteComment(_ commentId: String, onMedia mediaId: String, failure: FailureHandler? = default)
```

#### Likes - [SwiftInstagram docs](https://andergoig.github.io/SwiftInstagram/Classes/Instagram.html#/Like%20Endpoints) - [Official docs](http://instagr.am/developer/endpoints/likes/)

```swift
api.likes(inMedia mediaId: String, success: SuccessHandler<[InstagramUser]>? = default, failure: FailureHandler? = default)
api.like(media mediaId: String, failure: FailureHandler? = default)
api.unlike(media mediaId: String, failure: FailureHandler? = default)
```

#### Tags - [SwiftInstagram docs](https://andergoig.github.io/SwiftInstagram/Classes/Instagram.html#/Tag%20Endpoints) - [Official docs](http://instagr.am/developer/endpoints/tags/)

```swift
api.tag(_ tagName: String, success: SuccessHandler<InstagramTag>? = default, failure: FailureHandler? = default)
api.recentMedia(withTag tagName: String, maxTagId: String = default, minTagId: String = default, count: Int = default, success: SuccessHandler<[InstagramMedia]>? = default, failure: FailureHandler? = default)
api.search(tag query: String, success: SuccessHandler<[InstagramTag]>? = default, failure: FailureHandler? = default)
```

#### Locations - [SwiftInstagram docs](https://andergoig.github.io/SwiftInstagram/Classes/Instagram.html#/Location%20Endpoints) - [Official docs](http://instagr.am/developer/endpoints/locations/)

```swift
api.location(_ locationId: String, success: SuccessHandler<InstagramLocation>? = default, failure: FailureHandler? = default)
api.recentMedia(forLocation locationId: String, maxId: String = default, minId: String = default, success: SuccessHandler<[InstagramMedia]>? = default, failure: FailureHandler? = default)
api.searchLocation(lat: Double = default, lng: Double = default, distance: Int = default, facebookPlacesId: String = default, success: SuccessHandler<[InstagramLocation]>? = default, failure: FailureHandler? = default)
```