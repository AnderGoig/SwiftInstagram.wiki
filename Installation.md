## Installation

### CocoaPods

[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```

> CocoaPods 1.1.0+ is required to build SwiftInstagram 1.0.0+.

To integrate SwiftInstagram into your Xcode project using CocoaPods, specify it in your `Podfile`:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '9.0'
use_frameworks!

pod 'SwiftInstagram', '~> 1.0.2'
```

Then, run the following command:

```bash
$ pod install
```

### Carthage

[Carthage](https://github.com/Carthage/Carthage) is a decentralized dependency manager that automates the process of adding frameworks to your Cocoa application.

You can install Carthage with [Homebrew](http://brew.sh/) using the following command:

```bash
$ brew update
$ brew install carthage
```

To integrate SwiftInstagram into your Xcode project using Carthage, specify it in your `Cartfile`:

```ogdl
github "AnderGoig/SwiftInstagram" ~> 1.0.2
```
### Swift Package Manager

To use SwiftInstagram as a [Swift Package Manager](https://swift.org/package-manager/) package just add the following in your Package.swift file.

``` swift
import PackageDescription

let package = Package(
    name: "HelloSwiftInstagram",
    dependencies: [
        .Package(url: "https://github.com/AnderGoig/SwiftInstagram.git", "1.0.2")
    ]
)
```

### Manually

If you prefer not to use either of the aforementioned dependency managers, you can integrate SwiftInstagram into your project manually.

#### Git Submodules

- Open up Terminal, `cd` into your top-level project directory, and run the following command "if" your project is not initialized as a git repository:

```bash
$ git init
```

- Add SwiftInstagram as a git [submodule](http://git-scm.com/docs/git-submodule) by running the following command:

```bash
$ git submodule add https://github.com/AnderGoig/SwiftInstagram.git
$ git submodule update --init --recursive
```

- Open the new `SwiftInstagram` folder, and drag the `SwiftInstagram.xcodeproj` into the Project Navigator of your application's Xcode project.

    > It should appear nested underneath your application's blue project icon. Whether it is above or below all the other Xcode groups does not matter.

- Select the `SwiftInstagram.xcodeproj` in the Project Navigator and verify the deployment target matches that of your application target.
- Next, select your application project in the Project Navigator (blue project icon) to navigate to the target configuration window and select the application target under the "Targets" heading in the sidebar.
- In the tab bar at the top of that window, open the "General" panel.
- Click on the `+` button under the "Embedded Binaries" section.
- You will see two different `SwiftInstagram.xcodeproj` folders each with two different versions of the `SwiftInstagram.framework` nested inside a `Products` folder.

    > It does not matter which `Products` folder you choose from.

- Select the `SwiftInstagram.framework`.

- And that's it!

> The `SwiftInstagram.framework` is automagically added as a target dependency, linked framework and embedded framework in a copy files build phase which is all you need to build on the simulator and a device.

#### Embeded Binaries

- Download the latest release from https://github.com/AnderGoig/SwiftInstagram/releases
- Next, select your application project in the Project Navigator (blue project icon) to navigate to the target configuration window and select the application target under the "Targets" heading in the sidebar.
- In the tab bar at the top of that window, open the "General" panel.
- Click on the `+` button under the "Embedded Binaries" section.
- Add the downloaded `SwiftInstagram.framework`.
- And that's it!

## Next

After installation, you could import SwiftInstagram to your project by adding the following code to the files in which you want to use this framework:

```swift
import SwiftInstagram
```

Perfect! :smiley: Now you're ready to see how to [[authenticate|Authentication]] your Instagram users.