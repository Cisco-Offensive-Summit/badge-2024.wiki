# Manual Update

1. Pull the repo locally
2. Copy all files from the `src` directory of the repo to the badge
    - ex: `cp -r badge-2024/src/* /Volumes/CircuitPython/`
3. Reboot badge

# Automatic Update

## Pr-requisites

The automatic update requires a few thing in `secrets.py` to operate:
- Network SSID and password
- Code repository, branch, source folder, and optionally a token.

An example file would look like:
```python
# Secrets!

## Wifi Network
WIFI_NETWORK = "badgessid"
WIFI_PASS    = "password"

## Updater
GH_TOKEN     = ""
GH_REPO      = "https://github.com/Cisco-Offensive-Summit/badge-2024"
GH_BRANCH    = "main"
GH_SRC_FOLDER= "src"
```

### Updating

1. Hold down both BTN1 and BTN2
2. Press the Reset button while still holding down the buttons
3. Wait until you see all LEDS go white
4. The badge should now be updating and will reboot when done

### Errors

If all LEDS go red when updating, something went wrong.  
To check what reboot the badge and view the `updater_out.txt` file written to the badge.

Sometimes the badge gets stuck somewhere and does not update as it should, usually trying to update the badge again fixes this.

### Updating secrets

By default the updater code does not update the `/secrets.py` file.  
If you would like the `/secrets.py` file to be updated from the remote repo, simple hold down BTN4 in addition to 1&2. 