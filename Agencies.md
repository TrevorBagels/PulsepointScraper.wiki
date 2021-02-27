An agency is basically a department or something that covers a specific area. Unfortunately, [PulsePoint](https://web.pulsepoint.org){:target="_blank"} doesn't cover the entire U.S, but there are some areas (like where I live) that they cover. The **agencies** part of the config file consists of an array containing the agencies to be scanned. Each agency is another object, with these properties:

## properties
* **name** *(required)* - The name of the agency to scan. This should match a valid agency name on the [PulsePoint website](https://web.pulsepoint.org).
* **scanInterval** - Overrides the default scan interval set by the configuration file, allowing you to prioritize certain agencies over others by scanning them more frequently.

## example
```
        "scanInterval" : "5m",
	"agencies" : [
		{
			"name" : "Tualatin Valley Fire & Rescue (OR)"
		},
		{
			"name" : "Portland Fire & Rescue (OR)",
			"scanInterval" : "30s"
		}
	]
```
This will scan the "Tualatin Valley Fire & Rescue (OR)" agency every 5 minutes (300 seconds) because that's what the default scan interval is. Portland Fire & Rescue, on the other hand, will be scanned every 30 seconds, since the scanInterval is being overridden.