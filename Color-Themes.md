## Color Themes

Available themes:

* Default
* Dark
* Custom

Themes to add:

* Green
* Pink
* Purple

## Changing the theme

1. Navigate to `producthud-master\customizations\color_theme.res`
1. Uncomment the lines (remove the // before them) for the theme that you want. For example, below is an image of how it would look if you wanted to select **Dark theme**

![Screenshot 2024-05-24 001617](https://github.com/Kruphixx/producthud/assets/50501742/691dee65-c6d0-4058-821f-610750a74701)

## Modifying the theme / Making your own theme

First, here are two images explaining exactly what each color controls:

![mainscheme](https://github.com/Kruphixx/producthud/assets/50501742/f1c212ec-7baa-4e20-827e-f816ca62ada8)

![sourcescheme](https://github.com/Kruphixx/producthud/assets/50501742/08c0b447-83cf-4633-a98a-82672a122f24)

1. Navigate to `producthud-master\customizations\color_themes` and pick a folder for whatever theme you're using
1. Navigate to the `scheme` folder in the folder of the theme
1. You will see three files - `borders.res`, `colors.res` and `colors_sourcescheme.res`
   * **borders.res** - Controls "borders", aka backgrounds for various elements, such as item panels or tooltips
   * **colors.res** - Controls main colors of the HUD and text colors
   * **colors_sourcescheme.res** - Controls colors of the default VGUI menus and text, such as Settings or Developer Console
4. Have fun! Everything is explained in each file. Note that you will need to restart the game for any changes to take effect.

