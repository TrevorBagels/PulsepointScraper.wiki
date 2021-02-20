Locations are spots you'd like to monitor. These are stored like [agencies](https://github.com/TrevorBagels/PulsepointScraper/wiki/Agencies), although they're a lot more configurable.

## properties
* **name** *(required)* - The name of the location. 
* **coords** - A tiny array of coordinates in `[lat, long]` format. Not required, if supplied an address, this will be automatically generated.
* **address** - An address, in the format that something like Google could interpret. This allows the program to auto-generate coordinates.
* **radius** - Used in conjunction to positional properties, such as `coords` or `address`. This is the distance in which emergency events are considered important. If you wanted to monitor an entire city, you could do something like `"radius": "20mi"`. If you just want to monitor a single house, use something like `"radius": "50m"` (that's 50 meters). That might also log adjacent neighbors; this is where the `match` option is useful.
* **match** - A string used in place of (or alongside) address/coords/positional properties. Basically, if this string is found in the address of an incident, the program will deem the incident important and report it to you. This is useful for people who don't want to set up google maps API, or would like to monitor one address without worrying about the size of the land. Regex support coming soon.