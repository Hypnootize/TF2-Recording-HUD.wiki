# IMPORTING CUSTOM HUDS KILLFEEDS

Instead of manually customizing the killfeed you can choose to import your favorite HUD's killfeed. 

To do so you want to first import any custom color and font (if any) from the killfeed in question to `resource/customscheme.res`

Next in your HUD navigate to `scripts/hudlayout.res`, copy the whole `HudDeathNotice` code and import it to the recording HUD by replacing it inside `#customization/killfeed.res`