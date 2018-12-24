# EliteVA configuration
In the case of having your Player Journals in another folder than the default one, you can make use of the `EliteVA.ini` file.

## Usage
It's rather simple, navigate to your [VoiceAttack installation folder](https://github.com/EliteAPI/EliteAPI/wiki/EliteVA#installation), and find the file `EliteVA.ini`. Make sure you're looking in the same directory as `VoiceAttack.exe`, and that you've ran EliteVA at least once. Open the file, and write `path=Your\Custom\Path\Here` in it. Do not surround the path by `"` or `'`, spaces in the path are supported just fine. Now, the next time EliteVA gets loaded up, it wil detect your custom path, and it'll look for the Journals there, if it cannot find then Journals there, it will default back to the standard location.

**_Note that if you do not enter a custom path in the EliteVA.ini, EliteVA will use the standard directory!_**

## Update Journals directory within VoiceAttack
If you want to update the custom path without restarting VoiceAttack, that is possible too. Create a new command, and add an `Execute an External Plugin Function` block. Select `EliteAPI` and in the *plugin context* panel, write `updatejournal`. When you now trigger this command, EliteVA will open `EliteVA.ini` again, and look for the custom path and Journals.