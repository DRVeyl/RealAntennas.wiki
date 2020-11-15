How to patch antennas in other mods:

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
