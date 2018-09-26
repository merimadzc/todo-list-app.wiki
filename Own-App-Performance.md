# Performance
## Loading

Range: 110 ms – 525 ms (415 ms)
* Loading: 56.7 ms
* Scripting: 74.4 ms
* Rendering: 31.5 ms
* Painting: 26.9 ms
* Other: 174.8 ms
* Idle: 51.0 ms

## Network

* Requests: 11
* Transferred: 0 B
* Finish: 265 ms
* DOM Content Loaded: 196 ms
* Load: 251 ms

## Resources

* JavaScript: 8
* CSS: 2
* Image: 1

## Possible optimizations

* Make the short_name property in Web App Manifest less than 12 characters. If the short_name is longer than 12 characters, it'll be truncated on the homescreen.