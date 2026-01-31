# Setup
This guide walks you through setting up the development environment for the RCOS Shuttle Tracker Android app, including Git, Android Studio, and Google Maps API configuration.

## 1. Prerequisites

### 1.1 Install Android Studio
Download Android Studio here: https://developer.android.com/studio.

During setup:
- Click Next on the setup pages unless you want to change default settings
- Click Finish and allow the installation to complete (this may take some time)

### 1.2 Set up WSL (Windows only)
If you are on Windows, install Windows Subsystem for Linux (WSL):
https://docs.microsoft.com/en-us/windows/wsl/install

### 1.3 Install Git
Open your Ubuntu / WSL terminal and run:
```apt-get install git``` or if prompted, use: ```sudo apt-get install git```

Next, sign in to https://www.github.com, or sign up if you do not have an account. Make sure to remember the username you give, this will 
be important for later.  

Configure Git with your username and email:
```
git config --global user.name "your_username"
git config --global user.email "your_emailid"
```
These commands will link your username and email to your computer, so GitHub knows who authored your commits.

## 2. Git & Repository Setup

### 2.1 Clone the repository
Run the following command in your terminal:

```git clone https://github.com/wtg/Shuttle-Tracker-Android.git```

The code will be downloaded into a folder named <b>Shuttle-Tracker-Android</b>.

### 2.2 Open the project in Android Studio
1. Open Android Studio
2. Click Open and navigate to and select the Shuttle-Tracker-Android folder

## 3. Android Project Setup

### 3.1 Create debug resource directories
Inside the project, create the following directory structure:
```ShuttleTrackerAndroid/app/src/debug/res/values```

Create them manually in this order:
- debug
- res
- values

This directory allows you to use your own API keys without committing them to the repository.

### 3.2 (Optional) Fix "Build Tools is corrupted" error
If you complete steps 1 through 6 and you are receiving the build tools is corrupted issue, use this link to Stack Overflow to solve the problem and put yourself back on track because of an error on Google's part: [Here](https://stackoverflow.com/a/68430992).

## 4. Google Maps API Key Setup

### 4.1 Create the Google Maps API resource file
Create a file named ```google_maps_api.xml``` in:
```ShuttleTrackerAndroid/app/src/debug/res/values```

Paste the following content into the file:
```xml
<resources>
    <!--
    TODO: Before you run your application, you need a Google Maps API key.

    Alternatively, follow the directions here:
    https://developers.google.com/maps/documentation/android/start#get-key

    Once you have your key (it starts with "AIza"), replace the "google_maps_key"
    string in this file.
    -->
    <string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">INSERT_KEY_HERE</string>
</resources> 
```

### 4.2 Generate a Google Maps API key
Get your own custom google maps API key. Here's a guide that details how to get one for yourself: [Here](https://developers.google.com/maps/documentation/javascript/get-api-key).

<details>
    <summary>If you have trouble obtaining your debug SHA-1 this might help</summary>

    Run this in a terminal (WSL users on Windows):

    keytool -list -v \
    -keystore /mnt/c/Users/<YOUR_WINDOWS_USERNAME>/.android/debug.keystore \
    -alias androiddebugkey \
    -storepass android \
    -keypass android
</details>

### 4.3 Insert your API key
Paste your Google Maps API key into the ```INSERT_KEY_HERE``` section of ```google_maps_api.xml```.

## 5. Running the Virtual Android Device
1. In Android Studio, open the **Device Manager**, click the **+** button, and select **Create Virtual Device**.
2. Choose **Pixel 5**. When prompted to select a system image, choose **API level 31 (Android S)**.
3. Select the Pixel 5 emulator as your run configuration.
4. Click **Run**.

After completing these steps, the virtual Android device should launch and Google Maps should load correctly.

Once that's all done, congrats. You are now ready to start development for the RCOS Shuttle Tracker Android app.