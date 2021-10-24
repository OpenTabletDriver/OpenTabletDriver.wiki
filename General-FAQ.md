**This is out of date, and will be removed as of the v0.6.0 release. The updated wiki can be found [here](https://opentabletdriver.net/Wiki).**

## Application Data Directory

| Operating System | Path                                                 |
| :--------------: | ---------------------------------------------------- |
|     Windows      | `%localappdata%\OpenTabletDriver`                    |
|      Linux       | `~/.config/OpenTabletDriver`                         |
|      MacOS       | `$HOME/Library/Application Support/OpenTabletDriver` |

----------

## Command Line Arguments

### UI
|      Argument       | Description                                  |
| :-----------------: | -------------------------------------------- |
| `--minimized`, `-m` | Starts the application in a minimized state. |

### Daemon
|     Argument      | Description                            |
| :---------------: | -------------------------------------- |
| `--appdata`, `-a` | Specifies the application data source. |
| `--config`, `-c`  | Specifies the configuration directory. |

## Proprietary Driver Area Conversions

This can be performed from the UI, or performed manually.

### From OpenTabletDriver UI

1. Right click the tablet area editor display
2. Click the "Convert area" menu item
3. Insert your area values by which driver you are converting.


### Manually

| Proprietary Driver | Formulas                                                                                                                                                                                     |
| :----------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    Wacom, VEIKK    | `Width = (Right - Left) / 100`<br> `Height = (Bottom - Top) / 100`<br> `X Offset = (Left / 100) + (Width / 2)`<br> `Y Offset = (Top / 100) + (Height / 2)`                                   |
|       XP-Pen       | `Width = W / 3.937`<br> `Height = H / 3.937`<br> `X Offset = (Width / 2) + (X / 3.937)`<br> `Y Offset = (Height / 2) + (Y / 3.937)`                                                          |
|   Huion, Gaomon    | `Width = (Right - Left) * tabletWidth`<br> `Height = (Bottom - Top) * tabletHeight`<br> `X Offset = (Width / 2) + (Left * tabletWidth)`<br> `Y Offset = (Height / 2) + (Top * tabletHeight)` |

> Notes: Huion and Gaomon areas use a "percentage area", which uses a percentage of the tablet's maximum area to calculate the area.
> 
> You must know your tablet's digitizer dimensions in millimeters in order to properly convert these areas.
> This is automatically handled in the UI, for the best results it is recommended to use it for converting from these proprietary drivers.
> 
> Check the configuration file for your tablet [here](https://github.com/OpenTabletDriver/OpenTabletDriver/tree/master/OpenTabletDriver/Configurations) for properly calculated digitizer dimensions in millimeters.