This page will teach you through the steps of figuring out why the changes you've made to your VRChat world might not be appearing after building or why you are getting "Last built VRChat Scene could not be found. Please Test/Compile Full Scene (Slow)." when trying to build.

## Setting up your console for general debugging

### Locating the Console
![Locating the console](https://user-images.githubusercontent.com/4764355/104971926-f3ae9b00-59f8-11eb-874f-5695a505f8cc.png)

#### The Console can be either opened from the Unity Menu Bar inside the Window menu category in the General submenu or using the Ctrl + Shift + C shortcut.

***

### Using the Console
![The Console](https://user-images.githubusercontent.com/4764355/104974316-30ca5b80-5a00-11eb-974b-68bc494f16c6.png)

1. Ensure Error Pause is disabled and enable Collapse to have fewer logs to go through.
2. The logs you are looking for usually will be red Errors. Yellow Warnings will not matter in almost every case.
3. You can disable showing Messages and Warnings from showing and just having Errors enabled to find what you are looking for quickly.

***

## Fixing the Problem
![Console after setting it up](https://user-images.githubusercontent.com/4764355/104976140-2eb6cb80-5a05-11eb-878d-7a2efd0f8b03.png)

1. While working with SDK2, you will see "Trigger on *x* was not initialized in time!" in your Console. These do not matter and normally happen with the SDK.
2. The Errors you are looking for will be above an Error, "Error building Player because scripts had compiler errors".

Once you've located the errors stopping the new build from happening, you can inspect them better by selecting them and seeing the full message in the window at the bottom. If the errors are caused by 3rd party script not related to the SDK, and you aren't using them, you can delete them.

If you are using the asset with the problem script:
1. Make sure the asset hasn't been depreciated and is supported on the current Unity version
2. Update to the latest version of the asset
3. Report the bug to the asset author so they can fix it

If the problem is a script inside the SDK:
*  Follow the up to date instructions to reimport the SDK you are using from [https://docs.vrchat.com/docs/updating-the-sdk](https://docs.vrchat.com/docs/updating-the-sdk)

If the problem persists after these steps *ask for help!* Post a proper screenshot of your errors to make the life of the person helping you easier.