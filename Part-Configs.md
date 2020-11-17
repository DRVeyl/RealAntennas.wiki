How to patch antennas in other mods: determine the gain of the omni or base diameter of the directional and include it in MM code shown below.
Modifications such as scaling and mass changes are more extended changes not covered.
Determining the base diameter can be as simple as comparing it to a procedural part tank of similar size.
Determining omni gain can be a very complex endeavor if a historical source is not available, compare to existing antennas and intended roles.
real life example of math involved in uhf antenna gain [NIST resource link](https://nvlpubs.nist.gov/nistpubs/jres/64D/jresv64Dn1p1_A1b.pdf)

***
Omni 
***
Patch configs can contain either

`@PART[partname]:HAS[@MODULE[ModuleDataTransmitter]]`

`{`

       `!MODULE[ModuleDataTransmitter],* {}`

       `%MODULE[ModuleRealAntenna] { %referenceGain = 3.0 }`

`}`

or

`@PART[partname]:HAS[@MODULE[ModuleDataTransmitter]]  `

`{`

`!MODULE[ModuleDataTransmitter],* {}`

    `MODULE`

    `{`

        `name = ModuleRealAntenna`

        `referenceGain = 3.0`

    `}`

`}`

![image of VAB results](https://media.discordapp.net/attachments/329685702247841792/777582022314819594/unknown.png)


***
Directional Antenna
***
Patch configs can contain either

`@PART[partname]:HAS[@MODULE[ModuleDataTransmitter]]`

`{`

       `!MODULE[ModuleDataTransmitter],* {}`

       `%MODULE[ModuleRealAntenna] { %antennaDiameter = 4.80 }`

`}`

or

`@PART[partname]:HAS[@MODULE[ModuleDataTransmitter]]  `

`{`

`!MODULE[ModuleDataTransmitter],* {}`

    `MODULE`

    `{`

        `name = ModuleRealAntenna`

        `antennaDiameter = 4.8`

    `}`

`}`

![sizing dishes](https://media.discordapp.net/attachments/329685702247841792/778070312528904212/unknown.png)