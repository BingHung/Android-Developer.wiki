# Creating Our Own Project


* File > New > New Project
 * Application Name
 * Company Domain (no meaning just identifiers)
 * (fixed) Package name
 * Project Location
 * Minimum SDK (API level) -> for example (Phone and Tablet)
 * Activity to Mobile -> Blank
 * Activity Name
 * Layout Name
 * Title ... Finished

* App
 * manifests -> xml
 * java 
 * res -> (drawable , layout , menu , mipmap . values)

# Running Our Own Hello World Application

* Check -> File > Project Structure > SDK Location
 * JDK (C:\Program Files\jdk1.8.0_65)
 * SDK (C:\Users\###\AppData\Local\Android\SDK)

* Intel Accelerate Package
 * SDK Manager > Appearance & Behavior > System Settings > Android SDK > (SDK Platform , SDK Tools , SDK Update Sites) > SDK Tools > Intel x86 Emulator Accelerator (HAXM installer) (Need BIOS Support...)

* Mobile Phones in Android Studio Settings
 * Settings > Include Device Frames 

* AVD Manager (Android Virtual Device)
 * Keep one original ...
 * Run Emulator > Device Chooser 
 * Test many devices as you can ...(to particular device as many as you wants)

# Overview Of The Interfaces

* Project Explorer
 * app (manifests(xml) , java(logic) , res(drawable(img), layout(xml-> structure of the app), values(color,dimens,strings,styles)))

* Two way Edit app
 * [Design] Palette (Layouts , Widgets , ...) -> Drag and Drop
 * [Text] and Preview ...

* Zoom out / Zoom in
 
# Something to Learn About Android Studio

* Shortcut Keys
 * Help > Default Keymap Reference 

* Theme
 * File > Settings > Appearance & Behavior > Appearance > Theme > (Darcula , IntelliJ , Windows) > Apply > OK

* Encounter Error Detect 
 * Console Below (include line numbers)

* Line Number
 * Right Click On Line and  > Show Line Numbers

* Code Folding 
 * File > Settings > Editor >  Code Folding > Uncheck all Checkboxes 

# How to Create An Android Virtual Device

* AVD Manager > Create Virtual Device > Phone > Nexus 5 ... > Clone Device (RAM ... 1000 MB) > Select Version > Name Our Device 
* Run faster , allocate more memory ...  

# Android Application Overview

* activity (PER PAGE) 
 * appearance
 * logic 

* Plain TextView
 * Aid Line  
 * Component Tree
 * Properties (also can work in TEXT File)

* XML
 * similar to HTML concept
 * android:background  = #006699

# Android Manifests
 * Manage all of your activity and Proper order 