# Creating the plugin
Following this simple steps, you can created the plugin.

## Obtaining the necessary files

First of all, we need the plugin’s files(java and resources). Those files are in a [directory of this repository](https://git.io/vPLEq)

You can download those, clicking the download link or cloning the repository.

![Downloading Files](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/0_DownloadingFiles.png?raw=true)

When you click the link(marked in red) in the README, all necessary files are downloaded in a Zip folder. 

![Downloaded Files](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/1_FilesDownloaded.png?raw=true)

## Creating the Android Studio project

Now, we have to create an Android Studio Project. Enter the ‘Application name’ and ‘Company Domain’ you wanted.

![Creating project](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/2_CreatingProject.png?raw=true)


Select ‘Phone and Tablet’ and ‘Wear’ as platforms. Choose API 21 as minimum SDK in both platforms.

![Selecting Platforms](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/3_SelectingPlatforms.png?raw=true)


Select ‘Add no Activity’ to Mobile.

![Configuring mobile platform](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/4_ConfiguringMobilePlatform.png?raw=true)


Select ‘Add no Activity’ to Wear.

![Configuring wear platform](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/4_ConfiguringWearPlatform.png?raw=true)


Now, we have an empty project with two modules (mobile and wear).

![Created Proejct](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/5_CreatedProject.png?raw=true)

## Modifying the mobile module

Copy the java files located in “Plugins Files.zip\mobile\java” to the mobile module of the project.

![Copying classes to mobile](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/6_CopyingClassesToMobile.png?raw=true)

Copy the classes.jar(Unity library) to mobile/libs. This file is located in “Plugins Files.zip\mobile\libs” or [Unity documentation](https://docs.unity3d.com/Manual/PluginsForAndroid.html).

![Copying files to mobile](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/7_CopyingFilesToMobile.png?raw=true)


Now, we have to add this library to the project.

![Adding library](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/8_AddingLibrary.png?raw=true)


In the files ‘PublicConstants.java’ and ‘MainActivity.java’, change '`*your.package.name*`' to the package name previously chosen.

![Modifying package](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/9_0_ModifyingPackage.png?raw=true)
![Modifying package](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/9_1_ModifyingPackage.png?raw=true)


Change the START_ACTIVITY and STOP_ACTIVITY command in the PublicConstants.java file. Modify '`*ProjectName*`' to your project name.

![Modifying project name](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/10_ModifyingProjectName.png?raw=true)


Now, we have created and modified all necessary files, so we have to compile it. Change the build.gradle, you can replace it by the file located in “Plugins Files.zip\mobile\build.gradle”

![Changing build.gradle](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/11_ChangingBuildGradle.png?raw=true)


Refresh all Gradle project and click to :mobile -> Tasks -> other ->  export jar

![Exporting Jar library](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/12_ExportingJar.png?raw=true)

Right now, we have the jar library. Later, this library will be used in Unity.

![Exported Jar library](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/13_ExportedJar.png?raw=true)



## Modifying the wear module

Copy the java files located in “Plugins Files.zip\wear\java” to the wear module of the project.

![Copying classes to wear module](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/14_CopyingFilesToWear.png?raw=true)

In all copied files, change '`*your.package.name*`' to the package name previously chosen.

![Modifying package](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/9_0_ModifyingPackage.png?raw=true)

Change the START_ACTIVITY and STOP_ACTIVITY command in the PublicConstants.java file. Modify '`*ProjectName*`' to your project name.

Use the same project name used in the mobile module.


![Modifying project name](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/10_ModifyingProjectName.png?raw=true)


Now, we have created and modified all necessary files, so we have to compile it. Change the build.gradle, you can replace it by the file located in “Plugins Files.zip\mobile\build.gradle”

![Changing build.gradle](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/11_ChangingBuildGradle.png?raw=true)


Copy the files located in “Plugins Files.zip\wear\res” to the resources of the project’s wear module.

![Copying resources to the project](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/16_CopyingResourcesToWear.png?raw=true)

Add the activity and the service to the Manifest. Those definitions are in in “Plugins Files.zip\wear\AndroidManifest.xml” 

![Modifying the Manifest.xml](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/17_ModifyingWearManifest.png?raw=true)

Change '`*ProjectName*`' in service android:path to your project name.

![Modifying project name in the service](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/18_ModifyingServiceProjectName.png?raw=true)

Optionally, you can change the icon of the wear app.

![Changing wear icon](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/19_ChangingWearIcon.png?raw=true)

Now, we have created and modified all necessary files, so we have to create the signed apk of the wear module.

![Signing wear app](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/20_SigningWearApp.png?raw=true)

Sign the app with your password and alias.          
Later, you will use the same Key Store, alias and password in Unity. 

![Signing wear app](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/21_SigningWearApp.png?raw=true)

Change the name to  ‘wearable_app.apk’.

![Changing the name](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/22_ChangingNameSignedWear.png?raw=true)



## Next step

Now, we compiled the library and generated the necessary files
(wearable_app.apk and AndroidPlugin.jar)
![Generated files](https://github.com/juanpomares/Unity-Wear-Controller/blob/master/Unity%20Plugin/Documentation%20Images/CompilingPlugin/22_ChangingNameSignedWear.png?raw=true)

You can continue to the next step, [Integrating the plugin](./Integrating-the-plugin)