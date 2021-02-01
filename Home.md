_**STILL IN WIP - TEMPORARY WIKI DOCUMENTATION**_

## How to create a new DIAL app for audio/video cast

Go to the `resources/lib/apps/` folder, and copy `dial_app_test` folder to a new folder in the same path,

The name of the new folder must be:
dial_app_ + (last part of your Kodi add-on id, so the name of the add-on)

Example: For add-on id `plugin.video.tubed` the folder name will be: `dial_app_tubed`

After this rename also the file `dial_app_test.py` in same way, at the end the folder and the file will have the same name.

Now you can open with your editor (like PyCharm) the `script.appcast` add-on folder and start edit your files under `resources/lib/apps/` folder.

To test your app, you will have to enable `Load internal DIAL apps only` from Appcast settings and restart the Appcast add-on to apply the change.

## How to include the new DIAL app in to your add-on sources

Appcast add-on is able to load the DIAL app files from your add-on installation folder, from two paths.

You can choose to place your DIAL app files in one of these paths:
- Under `\dial_app_test` the root add-on folder
- Under `\resources\lib\dial_app_test` add-on subfolder

To allow Appcast add-on to discover your files, you have to add the Appcast dependency in to your `addon.xml`
Example:
```
<addon id="plugin.video.tubed" ... >
	<requires>
		<import addon="script.appcast" version="1.0.0" optional="true"/>
```