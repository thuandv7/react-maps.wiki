I am using react-native-maps to render a Google map on my phone. I was struggling through the documentation and received lots of Xcode errors during implementation, so that spurred me to write this tutorial in order to show you my steps that allowed me to eventually get a Google map on my simulator and phone!
Let’s start from the very beginning. I created a new React Native repo. If you haven’t installed the React Native 

command line tools I would do so now. `npm i -g react-native-cli`
Next I created my project by the following command: 
`react-native init reactmaps`

First I’m going to cover iOS development. Now you will want to cd into your project and run the commandreact-native run-ios, which should open your iOS simulator. If you’re having trouble with running your simulator you might need to install some other packages. Here are the React Native docs to help with that

We’re just going to be putting the map on the home screen of the project, so all the code will be in the index.js file. Now onward to mapping!
As a reference I’m following these docs, but I’ll walk you through all of my steps and include images that will hopefully help with the whole process of implementing a map into your project.
`npm install react-native-maps --save`

I immediately got this horrible red screen yelling at me! Whenever I see that question mark in the white diamond in an error message I know that I need to restart the simulator. After you shut down the simulator and rerun 
react-native run-ios that red screen should be gone.
Now you will want to link your native dependencies with Xcode.
`react-native link react-native-maps`

Now we need to create our Podfile for our CocoaPods within the iOS folder
touch ios/Podfile and you will also need to gem install cocoapods (you might need to sudo install). Below is the code that should go into your Podfile. Replace ‘reactmaps’ with the name of your project.

`platform :ios, '8.0'`
`target 'MapExample' do`
`pod 'yoga', :path => '../node_modules/react-native/ReactCommon/yoga/Yoga.podspec'`
`pod 'GoogleMaps'`
`end`

You don’t need to install a React pod since you already have the React library, Including the React pod could cause conflicts within your Xcode set-up.
Next you will need to install the Pods.
`cd ios` and `run pod install` and then get back out of that folder `cd ..`

Now you will no longer be using your **.xcodeproj** file, and will now be using your workspace **.xcworkspace** file since you have installed CocoaPods.

Open your **.xcworkspace** file because now we need to add **AirGoogleMaps** to the project. Within your Finder go into your **node_modules** in your project and navigate to the **AirGoogleMaps** folder.

Drag the **AirGoogleMaps** folder into your project. After dropping that folder into your project there will be a pop-up window in which you will specify to **Create groups**.

And your libraries in your **Build Phases**
Now navigate to your Build Settings to the Search Paths section. Double click on the file path in the **Header Search Paths**. Another pop-up window will appear and you will want to click on the plus sign to add this line to it:

`$(SRCROOT)/../node_modules/react-native-maps/ios/AirMaps`

And then don’t forget to change the **non-recursive** setting to **recursive**.

In order to use Google maps you will need to create a **Google Maps API key**

==> DONE.
