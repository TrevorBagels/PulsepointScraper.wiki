All of this is done in `config.json`

## properties
* **apiKey** - The google maps API key to use for googlemaps.
* **pushoverToken** - The token to use for pushover
* **pusheroverUser** - The user to use for pushover (looks similar to the token, but they're different.)
* **headless** - Whether or not to run the program in headless mode (if headless is on, no window is created. Disable this if you want to see all the action.)
* **speed** - The speed multiplier at which sleeping happens. Make this higher if it seems like the program is running faster than the browser.
* **timeout** - The maximum amount of time before the program times out and quits when it can't find certain elements in the browser. Set this to something higher if your browser runs really slowly and you're getting timeout errors in the console.
* **radiusDefault** - The default radius threshold to use when performing distance checks
* **ignoreRecent** - Mostly for testing purposes. Leave this as false if you'd like the program to go over recent incidents every time you start it.
* **skipAnalysis** - Used for testing purposes, turning this off basically removes the whole purpose of the program.
* **scanInterval** - The default amount of time to wait between scans. 
* **typeFilters** - Not implemented!
* **agencies** - An array of options for different agencies. More info here.
* **locations** - An array of the locations you would like to closely monitor. It's ideal that the selected agencies cover these places. More info [here](https://github.com/TrevorBagels/PulsepointScraper/wiki/Agencies).
