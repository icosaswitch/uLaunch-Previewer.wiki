# uLaunch Previewer wiki

## How to use

All Application folders is on `Documents\uLaunch-Previewer`

The screenshot is save in the folder `screenshot`

The sdmc is in the folder `sdmc`

The previewer settings is in the folder `testersettings`

(For homebrew's entries put your image in the sdmc and set the icon to `sdmc:/path/to/img`)

## How to configure the previewer

### menuitems.json

you have an Object `folders` and an Array `hb` (all can do automatically with Multiselect)

`folders` is the object with the key as the folder name and the value of the key as titles are in the folder

Example with Folder Text with Mario Odyssey:
```
"folders": {
  "Games": [
    "0100000000010000"
  ]
}
```

`hb` is an array with names of the entries json, json in this array will be in the Game MainMenu

Example with Hbmenu:
```
"hb": [
  "hbmenu"
]
```

### ulaunch.json

`skipstartup`: `false`|`true` : Is if you want to skip the startup menu with users when the app start or restart<br>
`isthemerestart`: `false`|`true` : Automatically set by theme change, automatically set to false when app start<br>
`volume`: `number` : Is the app volume, you can change it but i don't know if the volume in the app will work after<br>
`currenttheme`: `default`|`foldername` : The theme of the app<br>
`lang`: `lang` : The lang of the app, automatically change to `en-US` when language is not in the switch<br>
`connected`: `false`|`true` : if Connection Icon is `NoConnectionIcon.png` or `ConnectionIcon.png`<br>
`charging`: `false`|`true` : if Connection Icon is `BatteryNormalIcon.png` or `BatteryChargingIcon.png`<br>
`time`: `auto`|`XX:XX` : if time is auto, the app take the current time, if you want change the time just change to XX:XX, example: 02:50<br>
`battery`: `perc%` : the battery percent show<br>
`firmware`: `x.x.x` : The Switch Firmware<br>
`consolename`: `name` : The Switch name<br>
After is all uLaunch Settings<br>
`joyconleft`: `#00c3e3`<img width="15" height="15" src="https://img.shields.io/badge/--%2300c3e3?style=for-the-badge"/>: The Joycon right color<br>
`joyconright`: `#ff4554`<img width="15" height="15" src="https://img.shields.io/badge/--%23ff4554?style=for-the-badge"/>: The Joycon right color

### users.json

is the startup show for users<br>

in the all user object you have:<br>
`username`: `name` : the name of the user<br>
`usericon`: `default`|`path/to/icon` : the user icon (256x256) (`default` is gray)<br>
`password`: `false`|`pwd`: the user password<br>

### for uLaunch Themeing see [uLaunch Themeing](https://github.com/XorTroll/uLaunch/wiki/Themeing) and for uLaunch Entries see [uLaunch Entries](https://github.com/XorTroll/uLaunch/wiki/Entries#homebrew-specific-type-2) (ONLY TYPE 2 IS COMPATIBLE)

### For more details on the UI.json see the [UI Page](https://github.com/IcosaSwitch/uLaunch-Previewer/wiki/UI)