VTube Studio consists of the smartphone app (iOS/Android) and the PC app (Windows/macOS). Both are very similar -- below you can see the main menu for the smartphone app on the left, and the main menu for the PC app on the right.

The very first time you start up VTube Studio on your smartphone, you'll be prompted to grant the app permission to access your media files, to take pictures, and to record video and audio. You must grant these permissions in order for VTube Studio to work properly.

Once the app has started, you will see two pop-up notifications. The first is a warning about potential lag issues when using a 2.4GHz WiFi connection. The second is about the default Live2D models provided with the app. If you don't want to see these notifications every time you open VTube Studio, toggle the "Don't show again" button.

## Understanding the Main Menu

Now you should see the main menu for VTube Studio. The image below shows what each button does:

<p float="left">
  <img src="https://raw.githubusercontent.com/wiki/ebikatsudon/VTubeStudio/img/main_menu_key.png" width="290" /> 
</p>

Some useful things to note about the menu options:

* **Calibrate Camera** starts the camera calibration _without_ showing the camera preview.
  * You can also calibrate by clicking on the camera preview when it's shown.
* **Take Screenshot** opens the screenshot config. This feature allows you to take screenshots directly in the app, save them, and share them on social media.
* **Items** (single star) lets you import items into the scene. See the [Item System](https://github.com/ebikatsudon/VTubeStudio/wiki/Item-System) chapter for more info.
* **Item Scenes** (three stars) lets you set up collections of items that can be turned on/off via hotkeys. See the [Item Scenes](https://github.com/ebikatsudon/VTubeStudio/wiki/Item-Scenes-and-Item-Hotkeys) chapter for more info.
* **Lock Model Position** ensures you won't accidentally move the model around when touching the screen. This does NOT disable the face tracking.
* **Toggle Item Lock** locks/unlocks all items in the scene.

## Importing a Live2d Model

Now let's import a model. Press the "Change VTS Model" icon to bring up the model selection bar.

<p float="left">
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/load_model_1.jpg" width="290" /> 
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/load_model_2.jpg" width="290" /> 
  <img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/load_model_3.jpg" width="290" /> 
</p>

VTube Studio comes with a few Live2D models included, but of course you can also load your own. The "Import your own Model" button will show instructions on how to structure the file path for your models so they show up in the app. 

In the Steam-version, it'll open the folder that you have to put the models into in order to import them. The second button will unload the model if a model is currently loaded.

The items after that are the models currently available in the app. VTube Studio comes with a couple example models for you to play around with. After clicking a model, it'll be loaded into the scene. If the model is not yet configured, you'll be asked to run the **"Auto-Setup"** for iOS/Webcam or Android which will set the model up based on default Live2D parameter names and value ranges. This will be covered later.

Once the model is properly configured, the model will imitate your movement and facial expressions. You can move, rotate and scale the model with the usual touch gestures. When opening a model in the PC app, the controls for moving/rotating/scaling will be shown on the screen.

You can close the camera preview at any time. There is no reason to keep it open. You can click the camera preview window to calibrate the face tracking. While doing this, keep your face at a normal distance from the camera with a neutral expression on your face. This is especially important on Android/Webcam, iOS only needs calibration to reset the face direction.