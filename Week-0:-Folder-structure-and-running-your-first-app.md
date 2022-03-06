## Folder structure and running your first app
So, hopefully you have successfully created your first flutter app, in this module we will look at how the project is structured and then will move on to running your first app on your device or an emulator!

### Project Structure
If you open your project folder in VSCode (or Android Studio) it will look something like this
![image](
<p align="center">
<img  src="https://user-images.githubusercontent.com/34028379/156919198-23eaeafa-cc37-4a1d-98ea-1d1c565511cc.png" alt="drawing" width="800"/>


#### Let's have a deeper look into the folder structure of our project and see the use of each file
<p align="center">
<img  src="https://user-images.githubusercontent.com/34028379/156919163-d2b34abf-46cf-4f23-a529-526d34dbbc5f.png"/>
</p>


* **lib** : This folder will contain all your code files with the `.dart` extension which is used to render your Flutter app.


* **lib\main.dart** : This file will contain the code which launches the app, every time you run the app. You will create Flutter Widgets in this file.


* **pubspec.yaml** - stores a list of packages that are required to run the application, just like package.json does it. You should remember that in Flutter projects you cannot use `pub` directly, but instead, you will use the Flutter command: `flutter pub get <package_name>`. If using VSCode, `pubspec.yaml` page has a download button on the side which runs the above command for all packages you need


* **ios/ & android/ & windows//** - Since flutter is a cross platform tool, you can build apps for iOS, Android and even Windows using the same code. These folders allow us to customise minute things with respect to each platform, including app icons and settings where you set what permissions you’ll need for your application (like access to location, Bluetooth). So to switch app icons or to allow some special features like ARCore to run on your device, you need to changes specifics here.

### Running your app:
Let's (finally!) get to running you app on an Android or iOS device.

There are two ways you can run the app
1. Emulator
2. On your own physical device using ADB

### Running on an Android/iOS Emulator
1. You need to open Android Studio (or Xcode), go to manage devices, and create a virtual device, see detailed steps in this video
    * [Android Studio](https://www.youtube.com/watch?v=DAtWd-wi0oM)
    * [Xcode](https://www.youtube.com/watch?v=Fo1A36RsoCI) (she takes the example of a swift app, you can ignore those bits, focus on creating the virtual device)

2. Open your project in VS Code

3. Go to Run --> Run without Debugging


![image](https://user-images.githubusercontent.com/34028379/156937748-617aadef-4c30-4cf1-8311-4d82679762ac.png)


4. Choose the device that you created in the step 1


![image](https://user-images.githubusercontent.com/34028379/156937777-3d17b20e-5cd3-4e26-9ecc-297237c0c3ac.png)


5. Voila! If you completed all the steps perfectly, then your emulator should show you an app like this!




<img  src="https://user-images.githubusercontent.com/34028379/156938035-81c7ac14-5341-491f-a536-61b2c33dd57c.png" height="400"/>

### Running on a physical device
1. Enable Android debugging on your android phone
    * [Tutorial](https://www.youtube.com/watch?v=v01ISnOIbL8)

2. Your phone should then show up in Step 4 of the previous section, all the rest of the steps remain the same.


Congrats! You have successfully compiled your first react app! There's lots more to come during this bootcamp, sit tight!

