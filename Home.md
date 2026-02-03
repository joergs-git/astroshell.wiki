# Enhanced AstroShell Dome Driver and FailSafe Lunatico Cloudwatcher Solo Network integration

Important: see also the [Readme](https://github.com/joergs-git/astroshell/blob/main/README.md) for some more information about this project

All in all this code is a kind of branch of the original code from AstroShell which wasn't really fancy in my opinion.
Additionally all in all I wanted to make sure, that my dome is always - in any case closing automatically when a drop of rain approaches or in case I am not able to detect rain at all. Just not to risk anything. Fail safe to say.

There is also a ASCOM Driver available from AstroShell e.g. for usage with NINA etc. but
I don't use it at all as I don't see any advantages specially of some flaws in the implementation.
So I prefered using some shell-scripts with curl instead for this specific part.

Additionally I added some smart checks and logics so both, the Astroshell Controller and Lunatic Astro Cloudwatcher Solo directly interact with each other. I am not using the "cloud sensor" pins on the controller's board as I prefer the Ethernet Cable instead. Additionally the Solo's Relay output is not fail-safe at all.  So I found a better way.

Also I am currently recording the motor run time duration for each motor in opening/close and collect this including outsides temperature to get a correlation of runtime changes due to different motor oil viscosity to adapt motor timeouts in case a end switch breaks or so. Will post progress here once it's finished.  


![](https://github.com/joergs-git/astroshell/blob/main/astroshelldome-frontend.png)
![](https://github.com/joergs-git/astroshell/blob/main/dome.jpeg)
