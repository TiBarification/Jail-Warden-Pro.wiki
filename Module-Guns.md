## Description
>Warden can use guns from menu

## Configuration
Config file is located by this path:
[`Jail-Warden-Pro/cfg/jwp/guns.txt`](https://github.com/TiBarification/Jail-Warden-Pro/blob/master/cfg/jwp/guns.txt)

## How to add to menu
Add this section in `warden_menu.txt`. Field `flag` supports admin flags.
```
"guns"
{
	"flag"	""
}
```

### Files that corresponding to this module
- `Jail-Warden-Pro/cfg/jwp/guns.txt` — config file
- `Jail-Warden-Pro/addons/sourcemod/scripting/jwp_guns.sp` — source file
- `Jail-Warden-Pro/addons/sourcemod/plugins/jwp_guns.smx` — binary file
- `Jail-Warden-Pro/addons/sourcemod/translations/jwp_modules.phrases.txt` — translations file