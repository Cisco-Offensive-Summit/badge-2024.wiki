# How to interface with the badge

This page contains information on how to use the badges IO hardware

## REPL

The **R**ead-**E**valuate-**P**rint-**L**oop or REPL allows you to interact with the badge via a friendly python CLI.

To access the REPL, connect your computer to the badge using the USB-C port on the bottom of the badge.
<img src=https://github.com/Cisco-Offensive-Summit/badge-2024/assets/74208575/e5d5c119-9f75-4cba-838b-0b4fe68799da height=50% width=50%>


You should see the badge connect to your computer as a removable drive and as a serial device.  
Connecting to the badge depends on your operating system.

### Mac

The serial device should show up as a device named '/dev/cu.usbmodem<MAC_ADDR>', which you can connect to with:  
```bash
$ screen /dev/cu.usbmodem<MAC_ADDR> 115200
```

If nothing shows up try pressing ENTER a few times, it should drop you into the REPL.

### Linux

The serial device should show up as a device named '/dev/ttyUSB#' or '/dev/ttyAMC#', which you can connect to with:  
```bash
$ screen /dev/ttyAMC# 115200
```

If nothing shows up try pressing ENTER a few times, it should drop you into the REPL.

### Windows

The serial device should show up as a COM device in Hardware Monitor. You should be able to connect to it with [PuTTY](https://www.putty.org/)

If nothing shows up try pressing ENTER a few times, it should drop you into the REPL.

More information on connecting to the REPL on windows [here](https://learn.adafruit.com/welcome-to-circuitpython/advanced-serial-console-on-windows)

## Buttons

There are technically 6 buttons, however the ones in the middle of the badge are reserved as BOOT and RESET buttons.  
The buttons at the bottom of the badge are free to use.  
<img src=https://github.com/Cisco-Offensive-Summit/badge-2024/assets/74208575/09dd6cae-c7f4-478f-83c3-e608c31b2773 height=50% width=50%>

Example code:  
```python
>>> import time
>>> import board
>>> from digitalio import DigitalInOut, Direction, Pull
>>> btn = DigitalInOut(board.BTN1)
>>> btn.direction = Direction.INPUT
>>> btn.pull = Pull.UP
>>>
>>> while True:
...     if not btn.value:
...         print("BTN is down")
...     else:
...         #print("BTN is up")
...         pass
...
BTN is down
```

Button pins can be references with `BTN1/4`.

## NeoPixels
aka [Blinkenlights](https://en.wikipedia.org/wiki/Blinkenlights)!  

There are four NeoPixel RGBW lights the the top of the badge.  
<img src=https://github.com/Cisco-Offensive-Summit/badge-2024/assets/74208575/99a7dfe2-c986-45e8-9964-4d608b871ec6 height=50% width=50%>

Example code:
```python
>>> import board, neopixel
>>> pixels = neopixel.NeoPixel(board.NEOPIXEL, 4, brightness=0.5, auto_write=True)
>>> pixels.fill(0xFF0000)
```

The NeoPixels are the format `0xGGRRBB`

## UART

The default UART pins exist on the left side of the badge under the power switch.  
<img src=https://github.com/Cisco-Offensive-Summit/badge-2024/assets/74208575/fbc6bfbc-5cd7-4c06-9c6f-fd0b03097767 height=50% width=50%>


Example code:
```python
>>> import board
>>> uart = board.UART()
>>> help(uart)
object <UART> is of type UART
  __del__ -- <function>
  deinit -- <function>
  __enter__ -- <function>
  __exit__ -- <function>
  read -- <function>
  readline -- <function>
  readinto -- <function>
  write -- <function>
  reset_input_buffer -- <function>
  baudrate -- <property>
  in_waiting -- <property>
  timeout -- <property>
  Parity -- <class 'Parity'>
```

You can find documentation on the UART object [here](https://docs.circuitpython.org/en/8.2.x/shared-bindings/busio/index.html#busio.UART).

## I2C

The default I2C header is the adafruit 4 pin STEMMA connector on the left of the badge under the Epaper Display.  
<img src=https://github.com/Cisco-Offensive-Summit/badge-2024/assets/74208575/d9c08b3f-c517-4e75-8bb3-5f1747b78cc2 height=50% width=50%>


Example code:
```python
>>> import board
>>> i2c = board.I2C()
>>> help(i2c)
object <I2C> is of type I2C
  deinit -- <function>
  __enter__ -- <function>
  __exit__ -- <function>
  scan -- <function>
  try_lock -- <function>
  unlock -- <function>
  readfrom_into -- <function>
  writeto -- <function>
  writeto_then_readfrom -- <function>
```

You can find documentation on the I2C object [here](https://docs.circuitpython.org/en/8.2.x/shared-bindings/busio/index.html#busio.I2C)

## GPIO

You shouldn't normally have to interact with GPIO directly... unless your doing something cool!  

Example code:
```python
>>> import board
>>> board.GPIO8
board.GPIO8
>>> help(board.GPIO8)
object board.GPIO8 is of type Pin
```

You can see a list friendly pin names [here](https://github.com/Cisco-Offensive-Summit/badge-2024/wiki/Pin-Names)