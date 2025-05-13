# **How to update 2024 badge**
 
1. Install the tool `esptool` from the Espressif website or your preferred package manager
	- [https://docs.espressif.com/projects/esptool/en/latest/esp32/](https://docs.espressif.com/projects/esptool/en/latest/esp32/)
	- `brew install esptool`
2. Clone the badge repo and from now on all commands will assume you are in the root directory of this repo
	- `git clone https://github.com/Cisco-Offensive-Summit/badge-2024.git`
3. Plug the badge into your computer, while hold both the `RST` and `BOOT` pins, then release the `RST` but hold onto the `BOOT` pin for about a second. 
4. Run the following command to program the badge
	- `esptool.py --chip esp32s3 --port YOUR_PORT_HERE write_flash -z 0x0 firmware.bin`
	- The port the badge shows up as will differ per operating system
		- Linux: `/dev/tty.usbACM0`
		- Mac: `/dev/cu.usbmodem*`
		- Windows: `COM*`
5. Now copy all of the files from the repo to the badge:
	- `cp /Volumes/CIRCUITPY/secrets.py ~/.badge2024secrets.tmp && cp -rf src/* /Volumes/CIRCUITPY/ && mv ~/.badge2024secrets.tmp /Volumes/CIRCUITPY/secrets.py`
	- The location where the badge is mounted may change based on OS as well
6. Restart the badge by pressing the `RST` button