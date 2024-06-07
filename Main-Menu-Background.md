## Removing the HUD background

1. Navigate to `producthud-master/resource/ui/mainmenuoverride.res`.
1. Search for `MenuBackground` (CTRL+F).
1. Change its `bgcolor_override` to `Blank`. Final result should look like the image below:

![Screenshot 2024-06-07 140725](https://github.com/Kruphixx/producthud/assets/50501742/45c2304a-6e5d-48bb-b15a-e527cc2970f4)

## Adding your own background

**Note that this will require your to do the steps above first.**

**Requirements: [VTFEdit](https://nemstools.github.io/pages/VTFLib-Download.html) or [VTFEdit Reloaded](https://github.com/Sky-rym/VTFEdit-Reloaded).**

1. Open VTFEdit.
1. Navigate to `File > Import` (or CTRL+I).
1. An import menu will pop up, which will look like the image below:

![Screenshot 2024-06-07 141303](https://github.com/Kruphixx/producthud/assets/50501742/337ccb9c-7229-470b-8bec-15eab15f0209)

Normal Format will be set to `DXT1` by default, I changed it to `RGBA8888` because it seemed to work better with gradient backgrounds. If you're planning to use a gradient background, set it to that. However setting it to that for any other background shouldn't cause issues.

4. Additionally, click on Advanced. There, make sure the version is set to 7.4 or lower, as TF2 doesn't support anything above that. Once you've done that, click OK.
5. Under "Flags" make sure to check both `No Mipmap` and `No Level Of Detail`, this will ensure that the background is not affected by the game's graphics quality.

![Screenshot 2024-06-07 141955](https://github.com/Kruphixx/producthud/assets/50501742/aae5c8b8-c30b-40ce-a5b7-6e463e0f4d9b)

6. Save the file as `background_upward`. Then, duplicate that file and rename it to `background_upward_widescreen`. You should now have two files.
7. Navigate to `producthud-master/materials/console` and move those files into that folder.
8. If you've done everything correctly, your custom background will show up in the game.







