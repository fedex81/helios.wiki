### WWF Raw
Use with prefetch0, drc1 -Dhelios.md.pad.wwf32x.hack=true

Enabling prefetch with drc0 breaks it with the message: Controller 1 not found or defective

### Fifa 96
they require a tighter sync, add the following to `helios.properties`  
`helios.32x.sh2.cycles=12`


## Fixed
### Brutal
hack for COMM race conditions, fixed [48cbbe22](https://github.com/fedex81/helios/commit/48cbbe22834437c62d0d79934a378c0437d3e1f4)

### Zaxxon Motherbase
Ingame 3d objects missing, fixed [ed09c394](https://github.com/fedex81/helios/commit/ed09c394dfcae2680199c6cff8d311b014443bee)

### Soulstar X prototype
Md sprite layer is missing, fixed [0e3fc205](https://github.com/fedex81/helios32x/commit/0e3fc205662194ea7dc085625ba21ecc3230e07b)

### Nba Jam TE
Crash before showing the title screen, fixed [04468845](https://github.com/fedex81/helios32x/commit/04468845961bf1025892fcba9c07c6566bfeb82f)

### X-Men prototype
Freezes after selecting a level and pressing start, fixed [cef7ebce](https://github.com/fedex81/helios32x/commit/cef7ebce78844ecdd123243216a5f36280b36e83)

### Fifa 96
Controls are not working, fixed [59b51715](https://github.com/fedex81/helios32x/commit/59b517150e9bbdce54fefb1aada439eb1ef02661)