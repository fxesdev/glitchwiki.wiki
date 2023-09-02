# STAT Sub mode 0 Glitches

See [Stat Sub mode 0](https://github.com/fxesdev/glitchwiki/wiki/FX-Plus-Series-Models#stat-sub-mode-0) in order to enter this mode.

## FX-83GT Plus

### Information
`x̂` or `[xhat]` can be obtained by pressing `Shift` and `1` to enter the STAT menu and pressing `5` for `Reg` and pressing `4`.

`ᴀ` or `a` can be obtained by pressing `Shift` and `1` to enter the STAT menu and pressing `5` for `Reg` and pressing `1`.

`[xhat]` and `a` will be used in this wiki due to display issues on mobile devices.

### Mode menu

1. Enter `Abs(Ran# + 3[xhat]` and then press `M+`
2. A `CONVERSION` Menu will appear. Enter `11` and press Enter. The mode menu will appear.

### Barcode Screen

1. Enter the STAT menu with `Shift` and `1` and select `2` for `Data`.
2. Enter `1` for X1 and X2.
3. In STAT menu, enter `3` for `Sum` and press `1` for `Σ𝑥²`
4. Enter the `a` character.
5. Press `=` on `Σ𝑥²a`. `Math ERROR` will appear. Press `Left` or `Right`
6. Delete the `a` and add an `[xhat]` so you have `Σ𝑥²x̂`.
7. Press `=`, a barcode pattern will appear and the screen will turn off.

### Glitched String

1. Enter `1a`
2. Press `=`. `Math ERROR` will show. Press `Left` or `Right`.
3. Remove the `a` and replace it with `[xhat]` so you have `1[xhat]`.
4. Press `=`. Then press `Left` or `Right` and a glitched string will display.

### Glitched VCT Mode

1. Enter `1200²[xhat]`
2. Press `=`. The calculator will crash, press `ON`.
3. The mode will now be a glitched mode that says `VCT` at the top but appears to behave like COMP LineIO mode as `Shift` and `5` do not enter the Vector menu. This is possibly due to the ROM not containing the Vector features.

### CONVERSION menu glitch

1. Enter `Ran#⁻¹[xhat]` and press `=`.
2. The `CONVERSION` menu will display. Enter any value.
3. A range of glitches may occur as this glitch appears to depend on something that is not static. The value entered seems to have no change.

Glitches that occur may be:
* Returning to the edit area. (Pressing `=` again will show `COMPLETE Press AC` and the calculator will crash).
* Crashing the calculator or turning off (and in some cases failing the integrity check, causing a factory reset).
* Showing a glitched `Ins` or `Norm` selection menu.
* Showing glitch characters on the screen.
* Entering a glitched `VCT` mode (that appears to work the same as COMP LineIO mode)
* Causing the screen to corrupt and a single line to show, before powering off (Much like the FX-ES Non plus series screen corruption glitch).