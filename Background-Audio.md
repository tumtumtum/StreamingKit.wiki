Follow the steps below to get background audio working on iOS. Note that background audio only works on devices and not the simulator.

* Update your App-Info.plist file to include the audio in the UIBackgroundModes array. This is easy to do in Xcode 5:
  1. Select your project
  1. Select your project target
  1. Goto the _Capabilities_ tab
  1. Expand the _Background Modes_ pane
  1. Turn _Background Modes_ on and select _Audio and Airplay_

![XCode Background Modes setting](http://www.abstractpath.com/wp-content/uploads/2014/01/XCode-Background-Modes.png)
  
* Initialize your AudioSession somewhere near the beginning of your app. The ExampleApp does this in _AppDelegate::application:didFinishLaunchingWithOptions_.

```objective-c
NSError* error;
    
[[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryPlayback error:&error];
```

In order to successfully resume audio when the app is backgrounded, add the following while initializing your app's AudioSession:

```objective-c
[[UIApplication sharedApplication] beginReceivingRemoteControlEvents];
```