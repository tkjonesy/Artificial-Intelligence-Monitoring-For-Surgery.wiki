
The `ProgramSettings` is responsible for handling all of the customization options the end-user can edit to their liking. \
These include the camera device, the rotation, mirroring, which model and names file to use, save location, and many more. \ 

## Loading the settings

When the program launches, it runs `loadSettings()` from `SettingsLoader` that will load the `settings.json` from the User/NAME/AIMs directory. If one does not exist, it will use the `DEFAULT_SETTINGS` (which come from `defaultSettings.json`) to make a new file.
This is done by using Jackson `ObjectMapper` Object to map a .json to an Object.

## Accessing the settings

Throughout the application, the programs are grabbed from the static instance `currentSettings`. When getting a setting, you will do `ProgramSettings.getCurrentSettings().get{VARIABLE}();`. All variables are equipped with a Getter method that automatically generates during the build process. \

## Adding a Setting

To add a setting to the `ProgramSetting` Class, you must first make a non-static variable in the class. If it is a variable that can totally crash the program if null or 0, initialize it to some default value. Then, add the custom annotation `SettingsLabel` to link that variable to the "value" and "type". The "value" in the annotation is name of the variable/setting. The "type" is the data type so like Integer, String, Boolean, etc.

Make sure to use the correct "value" for the variable when you are adding it to a setting GUI.

## Updating a Setting

In order to update a setting, there are to options.
1. Use the `updateSettings` method that takes in a HashMap of a String (value/setting to change) and Object (type/the data). The loop within that method will iterate through that map and change any variable that has a matching "value" (from the annotation) with the String and update it to whatever Object was passed in. \
Within the settings gui of the new setting, add the listener `addSettingChangeListener` to your component. In this listener, grab the new value, add the `settingName`:`newValue` to the HashMap. Compare that newValue with the current value and remove accordingly. \
If you do not use this listener, then you must manually call the `updateApplyButtonState()` method to ensure the "Apply" button is enabled or not.


2. Add a `@Setter` annotation above the variable if you want to change it from anywhere else in the program. **This should only be used for settings that must be changed OUTSIDE the regular settings pipeline**. 

