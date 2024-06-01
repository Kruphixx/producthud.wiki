## Transparent Viewmodels

![20240523230343_1](https://github.com/Kruphixx/producthud/assets/50501742/48bf6408-e65f-4414-8737-621bf62431b5)

## Enabling transparent viewmodels

1. Navigate to `producthud-master\customizations\transparent_viewmodels.res`.
1. Uncomment the "#base" line (remove // before it). Final result should look like the image below:

![Screenshot 2024-05-24 002209](https://github.com/Kruphixx/producthud/assets/50501742/1377f0cd-229b-4e06-a252-38c9e1763982)

## Transparent viewmodels requirements

* You must be running TF2 at -dxlevel 90 or above. Anything below that will not work
* Add the following commands to your config or input them into console to make sure everything works perfectly:

   * `mat_motion_blur_enabled "1"`
   * `mat_motion_blur_strength "0"`
   * `mat_disable_bloom "1"`
   * `mat_hdr_level "0"`
   * `mat_colcorrection_disableentities "1"`
   * `mat_colorcorrection "0"`

You might need to rejoin the server (if you're on one) if you change `mat_hdr_level`, otherwise it won't have any effect.
