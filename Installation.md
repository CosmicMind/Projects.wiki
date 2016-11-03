## CocoaPods

[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```

> CocoaPods 1.1.0.rc.2+ is required to build the example projects.

To integrate Material and Graph into your Xcode project using CocoaPods, specify it in your `Podfile`:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
use_frameworks!

pod 'Material', '~> 2.0'
pod 'Graph', '~> 2.0'
```

Then, run the following command:

```bash
$ pod install
```

To install all pods, use the following script: 

```bash
$ ./install_all_pods.sh
```
