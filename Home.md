Welcome to the ADB camera controller wiki!

# Wording

### Device = Phone or tablet

### Computer = computer running the script

# Table of content

[How to run](https://github.com/Juliasmatius/ADB-camera-controller/wiki/#HOW-TO-RUN)

["activity_camera_name" and "activity_video_camera_name"](https://github.com/Juliasmatius/ADB-camera-controller/wiki#activity_camera_name--activity_video_camera_name)

[Wireless control](https://github.com/Juliasmatius/ADB-camera-controller/wiki/#making-it-remote)



This is what the config looks like

![image 1](https://user-images.githubusercontent.com/80146546/235950131-4b822d27-057b-4858-935a-222e47c35f61.png)

# HOW TO RUN
0. Make sure you have developer mode and usb debugging enabled on your device. [Quick guide here](https://www.microfocus.com/documentation/silk-test/210/en/silktestworkbench-help-en/GUID-BE1EA2BA-EFF2-4B2D-8F09-4BEE0947DFB2.html)
1. Set up config
2. Plug your device into your computer with a usb cable
3. Allow usb debugging on your device
4. Open .runme.py


# Configuration
Setting settings starts here

## activity_camera_name & activity_video_camera_name

1. Install the [Activity launcher app](https://play.google.com/store/apps/details?id=de.szalkowski.activitylauncher)
2. Find your camera application. It will have the same icon as the camera app in your launcher(the thing you open apps from)
3. Open it's menu(It's the ˅ icon)
![Image 2](https://user-images.githubusercontent.com/80146546/235952609-485c625a-2628-48f3-a732-3b780e4a2e1a.jpg)
A menu similar to this should open

![image 3](https://user-images.githubusercontent.com/80146546/235952852-e5df7f2a-ac5f-4aae-8991-ccc04c08ab42.jpg)

4. Try them out find which one opens the camera in the correct place.

![image 4](https://user-images.githubusercontent.com/80146546/235953458-788bd877-baef-4b3d-aac0-94438ecdce76.png)

After edit the "config.py" file so that it has the following

```
activity_camera_name = "part1/part2"
activity_video_camera_name = "part1/part3"
```
Remember to add the dot before part 2 and 3 if the is one.



## Making it remote
Wiki WIP