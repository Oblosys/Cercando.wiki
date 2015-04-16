The Lucy server supports dynamic configuration, meaning that it can be changed while the server is running. The configuration is stored as a JSON object of TypeScript type `DynamicConfig`:

```JavaScript
interface DynamicConfig { positioningInterval : number  // time in ms between computing coordinates of all tags (and purging old signals/tags)
                        ; positionSaveInterval : number // keep this a multiple of positioningInterval to keep time between saves constant (save is only done on positioning)
                        ; smootherRC : number           // filter constant for smoother (closer to 0.0 is more responsive but less stable, above 0.5 is already quite slow)
                        ; staleAgeMs : number           // time before antenna signal is no longer used for positioning
                        ; ancientAgeMs: number          // time before tag is purged
                        ; walkingSpeedKmHr : number     // maximum assumed movement speed of (carriers of) tags
                        ; shortMidRangeSpecs : ShortMidRangeSpec[]
                        }

interface ShortMidRangeSpec { antennaName : string; isShortRange : boolean; serverIp : string }
```

The current configuration can be viewed when logged in on the webserver (http://lucy.oblomov.com) with the 'View Lucy config' button.

To update the configuration, create a file `~/lucy/data/configUpload/config.json` (directory links to `/web/lucyData/configUpload/` on the NAS) and press 'Upload config'. The configuration file will be validated and applied only when correct. A persistent copy of the `DynamicConfig` object is stored at `~/lucy/config/config.json`, but this should never be edited directly, as any parse errors will cause the server to fall back to its default configuration. 