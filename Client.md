**Obtain the configuration from your provider then save it as `deblocus.ini` (reference below).**

## Modify the configuration as needed

Custom settings in `[deblocus.Client]` section

| Key     | Required | Description                              | Example                   |
| ------- | -------- | ---------------------------------------- | ------------------------- |
| Listen  | Yes      | Listen [address]:port<br /><sub>(empty address means listen on all NICs)</sub> | :9008<br />127.0.0.1:9008 |
| Verbose | No       | Log verbosity                            | 0-5                       |

The `Listen` entry indicate deblocus will provide these services at that address:

- SOCKS5 Proxy
- HTTP Proxy
- PAC File Service
- Simple Status Info

### Optional Service

Enable PAC [(Proxy auto-config)](https://en.wikipedia.org/wiki/Proxy_auto-config) file service for browser or mobile devices. 

The PAC file URL: `http://{Listen}/wpad.dat`

``` ini
[PAC.Server]     # Uncomment this section
File = mypac.js  # Specify your PAC file path
```

## Run The Client

Run `./deblocus`.

Use option `--help/-h` to learn more about usage.

Recommended for Windows user: use GUI tool [deblocusMonitor](https://f001.backblaze.com/file/lafeng/deblocusMonitor.7z) to manage the client.