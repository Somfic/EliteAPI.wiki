# EliteVA
EliteAPI is also a [VoiceAttack](http://voiceattack.com) plugin, called EliteVA.

##  Installation
Copy both [`EliteVA.dll`](https://github.com/EliteAPI/EliteAPI/releases) **and** [`Newtonsoft.Json.dll`](https://github.com/EliteAPI/EliteAPI/releases) to a new folder in your VoiceAttack Apps directory. Usually, you can find that directory at these locations: 

Usual installation: `C:\Program Files (x86)\VoiceAttack\Apps`

Steam installation: `C:\Program Files (x86)\Steam\steamapps\common\VoiceAttack\Apps` 

**_Make sure you create a new folder in the Apps folder, you can name it anything. Otherwise the plugin will not be detected by VoiceAttack!_**

You'll also have to Enable Plugin Support in VoiceAttack in order for plugins to be, well, supported. After having enabled this option, you have to restart VoiceAttack.

After having enabled EliteVA, you should see the text `Plugin 'EliteAPI' initialized.` together with a blue dot.

## Usage
VoiceAttack uses variables in the form of [tokens](https://forum.voiceattack.com/smf/index.php?topic=31.0). EliteVA enables you to use a number of tokens. You can find a full list [here](https://github.com/EliteAPI/EliteAPI/wiki/EliteVA#supported-tokens).

### Example: check whether we're mass locked before jumping
Let's say the Commander wants to jump to another system, after having undocked from a station. We could just have VoiceAttack press the `J` key and let the game display the error message, or, we can take matters in our own hands.

To create a new command, press on the **edit profile** button, and then tap **new command**. 

Then, at *when I say*, type something like `charge frameshiftdrive`. 

Navigate to `Other` > `Advanced` > `Execute an External Plugin Function`. Select *EliteAPI*, and press `OK`, this part of the command updates the data and loads it in VoiceAttack.  

Click on `Other` > `Advanced` > `Begin a Conditional (If Statement) Block` > `Single Condition`. Now, you should be in the *True/False (Boolean)* tab, if you're not, navigate to that tab.

Enter `{EliteAPI.MASSLOCKED}` at *Variable Name*, and make sure you've `A Value` and `False` selected. Press `OK`.

Finally, we can add the pressing `J` (or whatever your keybinding for jumping is) part. Go to `Key Press`, record your key, and press `OK`.

Okay, now everything should be set up. This command updates the values, then checks whether we're massed locked by checking the value called `EliteAPI.MASSLOCKED`, and if we're not, it will press our jumping key. If you'd like to you can of course expand this command by having VA respond back to you when we're massed lock using an `else statement`. You could also check `{EliteAPI.Supercruise}` to make sure we're in normal space. 

Now head out into the void and test it out!

## Supported tokens
Note that when working with If Statements, only bools are supported and the Variable name differs: `{BOOL:EliteAPI.Docked}` would become `{EliteAPI.Docked}`.

```
{BOOL:EliteAPI.Docked}
{BOOL:EliteAPI.Landed}
{BOOL:EliteAPI.Gear}
{BOOL:EliteAPI.Shields}
{BOOL:EliteAPI.Supercruise}
{BOOL:EliteAPI.FlightAssist}
{BOOL:EliteAPI.Hardpoints}
{BOOL:EliteAPI.Winging}
{BOOL:EliteAPI.Lights}
{BOOL:EliteAPI.CargoScoop}
{BOOL:EliteAPI.SilentRunning}
{BOOL:EliteAPI.Scooping}
{BOOL:EliteAPI.SrvHandbreak}
{BOOL:EliteAPI.SrvTurrent}
{BOOL:EliteAPI.SrvNearShip}
{BOOL:EliteAPI.SrvDriveAssist}
{BOOL:EliteAPI.MassLocked}
{BOOL:EliteAPI.FsdCharging}
{BOOL:EliteAPI.FsdCooldow}
{BOOL:EliteAPI.LowFuel}
{BOOL:EliteAPI.Overheating}
{BOOL:EliteAPI.HasLatLong}
{BOOL:EliteAPI.InDanger}
{BOOL:EliteAPI.InInterdiction}
{BOOL:EliteAPI.InMothership}
{BOOL:EliteAPI.InFighter}
{BOOL:EliteAPI.InSRV}
{BOOL:EliteAPI.AnalysisMode}
{BOOL:EliteAPI.NightVision}
{INT:EliteAPI.Pips.Systems}
{INT:EliteAPI.Pips.Engines}
{INT:EliteAPI.Pips.Weapons}
{INT:EliteAPI.Firegroup}
{INT:EliteAPI.GuiFocus}
{DEC:EliteAPI.Fuel}
{DEC:EliteAPI.Cargo}
```

# EliteVA.ini
In the case of having your Player Journals in another folder than the default one, you can make use of the EliteVA.ini file.

## Installation
It's rather simple, navigate to your [VoiceAttack installation folder](https://github.com/EliteAPI/EliteAPI/wiki/EliteVA#installation), and create a new file called `EliteVA.ini`. Make sure you've created this file in the same directory as `VoiceAttack.exe`. Open the file, and write `path=Your\Custom\Path\Here` in it. Do not surround the path by `"` or `'`, spaces in the path are supported just fine. Now, the next time EliteVA gets loaded up, it wil detect the EliteVA.ini file and your custom path, and it'll look for the Journals there.

## Update within VoiceAttack
If you want to update the custom path without restating VoiceAttack, that is possible too. Create a new command, and add an `Execute an External Plugin Function` block. Select `EliteAPI` and in the *plugin context* panel, write `updatejournal`. Now, EliteVA will open `EliteVA.ini` again, and look for the custom path.