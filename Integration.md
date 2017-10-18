# Integration into existing iOS project
As target for our integration process used [ToDo](https://www.brunophilipe.com/blog/articles/swift-tutorial-mytodo/) application from this tutorial.  
Also drop in chat code required and it can be downloaded from [here](https://gist.github.com/parfeon/084e509d491073055fa0f6fc3df1722e/raw/673e817b4af214c7b9b2d0761c262575f285b18c/react-chat-js.zip).  

1. Create new directory (in our example it will be **ReactChat**). Copy existing project into it and rename it to **ios**
  ![React Project Prepare](https://user-images.githubusercontent.com/794617/31343894-c0824a04-ad19-11e7-8727-050c3a854d52.gif)  
2. Create `package.json` inside of **ReactChat** with following content:  

    ```json
    {
      "name": "ReactChat",
      "version": "1.0.0",
      "private": true,
      "scripts": {
        "start": "node node_modules/react-native/local-cli/cli.js start"
      },
      "dependencies": {
        "chat-engine": "^0.6.0",
        "chat-engine-gravatar": "0.0.7",
        "chat-engine-react-native": "0.0.4",
        "chat-engine-typing-indicator": "0.0.8",
        "react": "16.0.0-alpha.12",
        "react-native": "^0.48.4",
        "react-native-vector-icons": "^4.4.0",
        "react-navigation": "^1.0.0-beta.13"
      }
    }
    ```  
3. Navigate to **ios** directory and create Podfile (or update existing) with following content:  

    ```ruby
    platform :ios, '10.0'
  
    target 'MyToDo' do
        pod 'React', :path => '../node_modules/react-native', :subspecs => [
          'Core',
          'BatchedBridge',
          'RCTText',
          'RCTImage',
          'RCTAnimation',
          'RCTLinkingIOS',
          'DevSupport',
          'RCTNetwork',
          'RCTWebSocket'
        ]
        pod 'yoga', :path => '../node_modules/react-native/ReactCommon/yoga'
    end
    ```  
    **NOTE:** ReactNative at this moment can't be used as dynamic framework, so if there is `use_frameworks!` in `Podfile` - it should be removed.  
4. Drag&Drop `MaterialIcons.ttf` from `node_modules/react-native-vector-icons/Fonts` directory into Xcode project. Add font as bundle as shown below:  
    ![Add Material Icon Font](https://user-images.githubusercontent.com/794617/31344161-803f6ef8-ad1a-11e7-9e89-6d92425c5b42.gif)  
5. Create _dummy_ Objective-C file to make Xcode to show _Bridging header create_ request:  
    ![Bridging Header Create](https://user-images.githubusercontent.com/794617/31344197-a797ccd4-ad1a-11e7-8351-f94c44f9ed64.gif)  
6. Update `MyToDo-Bridging-Header.h` with following code:  
    ```objc
    #import <React/RCTRootView.h>
    ```  
7. Create `ChatViewController.swift` with following content:  
    ```swift
    class ChatViewController: UIViewController {
        override func loadView() {
            self.view = RCTRootView.init(bundleURL: URL.init(string: "http://<ip-address>:8081/index.ios.bundle?platform=ios"),
                                         moduleName: "ChatApplication",
                                         initialProperties: [:],
                                         launchOptions: [:])
        }
    }
    ```
    Where _<ip-address>_ is local machine IP address (since it will run react mative development server):  
    ![Chat View Controller class create](https://user-images.githubusercontent.com/794617/31344350-1d2979de-ad1b-11e7-8dfe-53a30415d66f.gif)  
8. Add view controller in main application interface file:  
    ![Add View Controller Interface](https://user-images.githubusercontent.com/794617/31344400-432530ba-ad1b-11e7-95bc-d974c028576e.gif)  
9. Add navigation button which will open Chat view controller as follow:  
    ![Add Navigation button](https://user-images.githubusercontent.com/794617/31344455-679f7aa4-ad1b-11e7-8b4c-994a318962f9.gif)  
10. Add navigation button action to present Chat view controller:  
    ![Present Modally action add](https://user-images.githubusercontent.com/794617/31344486-84e76a72-ad1b-11e7-9721-2d7081393c22.gif)  
11. Specify view controller's class as follow:  
    ![react-interface-set-view-controller-class](https://user-images.githubusercontent.com/794617/31344517-9e184110-ad1b-11e7-87de-0bf33bda4da1.gif)  
12. Adding demo React Native chat code from `react-chat-js.zip`:  
    ![Copy React Chat example code](https://user-images.githubusercontent.com/794617/31344660-020bbddc-ad1c-11e7-90be-b3bb1e492b5f.gif)  
13. Specify PubNub account keys in `index.ios.js` and replace _<ip-address>_ with local machine address as follow:  
    ![react-change-account-keys](https://user-images.githubusercontent.com/794617/31344721-2857aabe-ad1c-11e7-9be7-16f5247c1f8b.gif)  
14. Replace _publish_, _subscribe_ and _secret_ keys in `node_modules/chat-engine/server.js`
15. Install chat debug server components and launch. Navigate to `node_modules/chat-engine` and run next commands:  
    ```bash
    npm install express
    npm start
    ```
    ![Start Chat Engine server](https://user-images.githubusercontent.com/794617/31347948-bcb3abfe-ad26-11e7-95f3-3075fbb1d7a5.gif)  
16. Launch ReactNative development server in separate _Terminal_ tab from **ReactChat** folder:  
    ```bash
    npm start
    ```
    ![Start ReactNative server](https://user-images.githubusercontent.com/794617/31347996-df3f9264-ad26-11e7-93b1-b670025c2262.gif)
17. Last step is to build and run application in Xcode: `Cmd+R`.  

# Example
This is short demo of application which is built using this tutorial:  
![Demo](https://user-images.githubusercontent.com/794617/31348055-0ea9df8c-ad27-11e7-977b-7dd4312568f4.gif)

# Standalone
To make it possible for device to run application with ReactNative views in it with out launching development server, few changed should be done.  
## Bundle generation
ReactNative has command-line utility which allow to merge all JS files into single file which can be bundled with application.  
To create this file, next command should be performed from **ReactChat** directory in _Terminal_:  
```bash
react-native bundle --entry-file index.ios.js --platform ios --dev false --bundle-output ios/main.jsbundle --assets-dest ios --verbose --reset-cache --max-workers 16
```
Resulting file will be stored in **ios** project directory here `ios/main.jsbundle`.
**NOTE:** Be patient, this command may require a lot of time to complete.
## Adding bundle to application
Drag&drop resulting `main.jsbundle` into Xcode project as follows:  
![Bundle Addition](https://user-images.githubusercontent.com/794617/31459052-9da6c5f2-aeca-11e7-8f2f-8122f480a90e.gif)
## Changing chat view controller
To load from bundle, code in `ChatViewController.swift` should be updated as follows:  
```swift
class ChatViewController: UIViewController {
    override func loadView() {
        let jsCodeLocation = Bundle.main.url(forResource: "main", withExtension: "jsbundle")
        self.view = RCTRootView.init(bundleURL: jsCodeLocation,
                                     moduleName: "ChatApplication",
                                     initialProperties: [:],
                                     launchOptions: [:])
    }
}

```

But chat-engine server still required to handle chats presence for user.