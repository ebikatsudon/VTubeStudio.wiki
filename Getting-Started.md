On your smartphone, the very first time you start up VTube Studio, you'll be prompted to grant the app permission to access your media files, to take pictures, and to record video and audio. You _must_ grant these permissions in order for VTube Studio to work properly.

On both the mobile and PC versions, once the app has started, you will see two pop-up notifications. The first is a warning about potential lag issues when using a 2.4GHz WiFi connection. The second is about the default Live2D models provided with the app. If you don't want to see these notifications every time you open VTube Studio, toggle the "Don't show again" button.

## Understanding the Main Menu

The main menus for the mobile app and PC versions of VTube Studio are very similar -- you can see the slight differences between both versions below (mobile on the left, PC on the right).

<p float="left">
  <img src="https://raw.githubusercontent.com/wiki/ebikatsudon/VTubeStudio/img/main_menu_key.png" width="290" />
    <img src="https://raw.githubusercontent.com/wiki/ebikatsudon/VTubeStudio/img/main_menu_key_pc.png" width="290" /> 
</p>

The table below describes what each menu option does:

* **Calibrate Camera** starts the camera calibration _without_ showing the camera preview.
  * You can also calibrate by clicking on the camera preview when it's visible.
* **Take Screenshot**  allows you to take screenshots directly in the app, save them, and share them on social media.
* **Items** (single star) allows you to import items into the scene. See the [Item System](https://github.com/ebikatsudon/VTubeStudio/wiki/Item-System) chapter for more info.
* **Item Scenes** (three stars) lets you set up collections of items that can be turned on/off via hotkeys. See the [Item Scenes](https://github.com/ebikatsudon/VTubeStudio/wiki/Item-Scenes-and-Item-Hotkeys) chapter for more info.
* **Web Items (PC ONLY)** allows you to add an item through a Chromium web browser directly into VTS.
* **Lock Model Position** ensures you won't accidentally move the model around when touching the screen. This does NOT disable the face tracking.
* **Toggle Item Lock** locks/unlocks all items in the scene.
* **VNet Settings (PC ONLY)** allows you to set up multiplayer collabs with your Steam friends. This features requires that you purchase the [VNet DLC](https://store.steampowered.com/app/2384550/VTube_Studio__VNet_Multiplayer_Collab/).

You may notice there's no option to toggle the camera preview in the PC version. This is done intentionally for privacy/security reasons.

## Importing a Live2d Model

VTube Studio comes with a few example Live2D models for you to play around with, but of course you can also load your own. The process for importing a model is the same for both mobile and PC app users. Pressing the "Change VTS Model" icon will bring up the model selection bar (leftmost image below).

<p float="left">
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/load_model_1.jpg" width="290" /> 
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/load_model_2.jpg" width="290" /> 
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/load_model_3.jpg" width="290" /> 
</p>

On the model selection bar, pressing the "Import your own Model" button will open a dialog with instructions on how to structure the file path for your models to import them into the app.

> **PC Version Only:** This dialog will have a button that directly opens the folder you'll be putting your models into.

The icons you see after the "Unload Model" button are the default models currently available in VTS. After clicking a model, it will be loaded into the scene.

> **Smartphone Version:** If the model is not yet configured, you'll be asked to run the **"Auto-Setup"** for iOS/Webcam or Android, which will set the model up based on default Live2D parameter names and value ranges.

Once the model is configured, the model will mirror your movement and facial expressions. If you want to move, rotate, or rescale the model, you can do so with touch gestures on your smartphone or the on-screen controls on PC.

At this point, you may want to double-check your camera calibration and note how the tracking is reflected in your model's movements. On smartphone, if you want to re-calibrate the camera, you can either press the "Calibrate Camera" button or directly press the camera preview window.

> **Note:** When calibrating your camera, make sure to keep your face at a normal distance from the camera with a neutral expression on your face. This is especially important for Android/webcam; iOS only needs calibration to reset the face direction.

If you're using VTS on your phone, you can close the camera preview at any time. There is no reason to keep it open.