# DAMAGE CUSTOMIZATION

Recording HUD features three different styles of damage numbers:

* Normal
* Outlined
* Shadowed

as well as three different sizes for each one of them: `Small` `Medium` and `Big`

![](https://i.imgur.com/hB1CzwB.png)

Each one of these damage styles can be enabled from `#customizations/damage.res`, inside the file uncomment the damage style line you want to use by removing the double `//` found before `#base...` 

Once you uncomment a line to activate it make sure to then comment, by adding a `//`, every line that was previously uncommented.

_It is also possible to increase and decrease the size of the font manually by editing the font scheme file found at `resource\scheme` and open the file of the font currently in use._