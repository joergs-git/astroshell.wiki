# Enhanced AstroShell Dome Driver and FailSafe Lunatico Cloudwatcher Solo Network integration

Important: see also the [Readme](https://github.com/joergs-git/astroshell/blob/main/README.md) for some more information about this project

All in all this code is a kind of branch of the original code from AstroShell which wasn't really fancy in my opinion.
Additionally all in all I wanted to make sure, that my dome is always - in any case closing automatically when a drop of rain approaches or in case I am not able to detect rain at all. Just not to risk anything. Fail safe to say.

There is also a ASCOM Driver available from AstroShell e.g. for usage with NINA etc. but
I don't use it at all as I don't see any advantages specially of some flaws in the implementation.
So I prefered using some shell-scripts with curl instead for this specific part. They are provided in this project as well.

Additionally I added some smart checks and logics so both, the Astroshell Controller and Lunatic Astro Cloudwatcher Solo directly interact with each other. I am not using the "cloud sensor" pins on the controller's board as I prefer the Ethernet Cable instead. Additionally the Solo's Relay output is not fail-safe at all.  So I found a better way I think.

Also I am recording the motor run time duration for each motor in opening/close and collect this including outside temperature to get a correlation of runtime changes due to different motor oil viscosity to adapt motor timeouts in case an end switch breaks or so.

### Motor Tick Statistics Collection

To collect enough data points I wrote a batch runner script (`motortick-statistic-batchrun.sh`) that automates the dome cycling. It runs on the Cloudwatcher Solo Pi and repeatedly opens and closes the dome — one "run" means: start at closed endpoints → open → close back to endpoints. Default is 20 runs per session.

Rest periods between direction changes are **randomized between 5 and 30 minutes**. Short rests keep the motor oil warm, long rests let it cool to ambient — this gives data points across the full oil viscosity/temperature curve. The script verifies that both shutters actually reach their limit switch endpoints after every move by parsing the Arduino's web page. If any shutter ends up in an intermediate position, it sends a Pushover alert and the run doesn't count.

Weather is only checked before opening (closing is always safe). During the open rest the script monitors rain every 60 seconds. If rain starts, the dome closes immediately. If the rain checker or someone manually closes the dome during a rest period, the script detects it and moves on gracefully. Every Pushover notification includes "Run X/Y" so you always know where you are. Ctrl+C closes the dome safely and sends a summary.

The Cloudwatcher Solo is constantly checking if the dome is available and responding and also checking if it's open or closed and if after rain-alert the dome is closed within around 2-3 minutes after issueing this command. So all in all not much missing. The whole setup ist running since a year with a lot of openings and closings and astro photo sessions. Even if the windows computer is "freezing" or shutting down, I don't have to worry about rainy clouds as all worked super smoothly.

![](https://github.com/joergs-git/astroshell/blob/main/astroshelldome-frontend.png)
![](https://github.com/joergs-git/astroshell/blob/main/dome.jpeg)
