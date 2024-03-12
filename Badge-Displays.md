# Badge Displays

The 2024 badge has two displays. One 128x128 RGB TFT LCD display and one Pervasive Displays 200x96 Epaper display.

Both these displays share an i2c bus so it's important to keep the i2c bus object around to use it later.

## LCD

TODO

## Epaper Display

The Epaper Display uses a custom driver, but implements a (relatively) easy to use framebuffer interface.

Example code:
```python
>>> import board, displayio, busio
>>> from displayio import FourWire
>>> import pdepd
>>>
>>> displayio.release_displays()
>>> d_spi = busio.SPI(board.EINK_CLKS, board.EINK_MOSI, board.EINK_MISO)
>>> epd = pdepd.EPD(d_spi)
>>>
>>> epd.text("Hello World", 10, 10, 1)
>>> epd.draw()
```

### Drawing methods

0 is a white pixel. 
All other values are black.  


#### Rotation

Get or set the rotation of the display.  
```python
>>> epd.rotation
0
>>> epd.rotation = 1
```

| Value | Rotation |
|-------|----------|
|   0   |     0°   |
|   1   |    90°   |
|   2   |   180°   |
|   3   |   270°   |


#### Fill

Fill the entire FrameBuffer with the specified color.

> fill(color)

```python
>>> epd.fill(1)
```


#### fill_rect
Draw a rectangle at the given location, size and color. The `fill_rect` method draws both the outline and interior.

> fill_rect(x, y, width, height, color)

```python
>>> epd.fill_rect(10, 10, 30, 10, 1)
```


#### pixel

If `color` is not given, get the color value of the specified pixel.  
If `color` is given, set the specified pixel to the given color.  

> pixel(x, y, color=None)

```python
>>> epd.pixel(0,0)
0
>>> epd.pixel(0,0,1)
>>> epd.pixel(0,0)
1
```


#### hline

Draw a horizontal line up to a given length.

> hline(self, x, y, width, color)

```python
>>> epd.hline(1, 1, 100, 1)
```


#### vline

Draw a vertical line up to a given length.

> vline(x, y, height, color):

```python
>>> epd.vline(1, 0, 96, 1)
```


#### circle

Draw a circle at the given midpoint location, radius and color.  
The `circle` method draws only a 1 pixel outline.

> circle(center_x, center_y, radius, color)

```python
>>> epd.circle(10, 10, 5, 1)
```


#### rect

Draw a rectangle at the given location, size and color.  
The `rect` method draws only a 1 pixel outline.  

> rect(self, x, y, width, height, color)

```python
>>> epd.rect(10, 10, 10, 10, 1)
```


#### line

Bresenham's line algorithm.

> line(x_0, y_0, x_1, y_1, color)

```python
>>> epd.line(0, 0, 25, 25, 1)
```


#### scroll

Shifts framebuf in x and y direction.

> scroll(delta_x, delta_y)

```python
>>> epd.pixel(0, 0, 1)
>>> epd.pixel(0,0)
1
>>> epd.pixel(1,1)
0
>>> epd.scroll(1,1)
>>> epd.pixel(0,0)
0
>>> epd.pixel(1,1)
1
```


#### text

Place text on the screen in variables sizes. Breaks on \n to next line.  
Does not break on line going off screen.  

> text(string, x, y, color, *, font_name="font/font5x8.bin", size=1)

```python
>>> epd.text("Hello World", 10, 10, 1)
```

More fonts can be made with [this](https://github.com/adafruit/Adafruit_CircuitPython_framebuf/blob/main/utils/font_to_bin.py) script.


#### image

Draw an bitmap image, must be 1 bit color.

>image(img_path)

```python
>>> epd.image('img/epd_logo.bmp')
```

You can create your own bitmap images in GIMP as long as they are 1 bit color!


#### pretty_print_buffer

Prints what the buffer will look like in ascii text.  
You may need to change your font size to avoid line wrapping.  

```python
>>> epd.fill(0)
>>> epd.image('img/epd_logo.bmp')
>>> epd.pretty_print_buffer()
+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
|                                                                ███                                                                                                                                     |
|                                                                ███                                                                                                                                     |
|                                                                ███                                                                                                                                     |
|                                                                ███            ███                                                                                                                      |
|                                                 ████           ███           ███                                                                                                                       |
|                                                  ███           ███           ███                                                                                                                       |
|                                                  ███           ███          ███                                                                                                                        |
|                                 ██                ███          ███          ███                                                       ██                █                                              |
|                                 ███               ███                       ███          ███                                          ███             ███                                              |
|                                  ███               █                                    ████                                          ████           ████                                              |
|                                   ███                                                  ████                                           █████        ██████                                              |
|                                    ███                        █   █                    ███                                            ███████     ████████                                             |
|                                    ████               █   █   ██ ██   █   █            ██                                             ████████   █████████                                             |
|                                     █             ██  ██  ██ ███ ███████ ██  ██                                                       ████████████████████                                             |
|                                                █  █████████████████████████████  █                                                     ███████████████████                                             |
|                      ██                    █   ████████████ ██ ███ ██ ██ █████████  ██                                                 ███████████████████      ███████                                |
|                     ████                   █████████ ██  ██     █  █  ██ █████████ ███                                                 ██████████████████████████████                                  |
|                      █████              ██ ██████ ██  █                   █ █████████  ██                                   ███████████████████████████████████████                                    |
|                        ████             █████████  █                            ██ █████                              ████████████████████████████████████████████                                     |
|                         ██           ██████ ██                                     █████████                      ██████████████████████████████████████████████                                       |
|                                   █  ██████                                           █████                    ████████████████████████████████████████████████        █                               |
|                                   ██████  ██               █████████                 ██ ██████              █████████████████████████████████████████████████         ██                               |
|                                █   ██████              ███████████████████              ███████  █        ███████████████  ████████████████████████████████         ████                               |
|                                 ██████             █████████ ██  █████████████             ██████        ████████████    ███████████████████████████████████       █████                               |
|                                  ███ ██          █████████  ███   ██  █████ ████          ██ ████      ████████████████  █████████████████████████████████████    ██████                               |
|                               ██████          █████   ███   ██     ██   ███   ████           ██████   █████████████████████████████████████████████████████████ ████████                               |
|                               ██████         ████   ████    ██     ██    ███    ████        ██████        ███████████████████████████████████████████████████████████████                              |
|          ██                ███████          ███     ██     ███     ███    ███     ███          ███████    ██████ ██████████████████████████████████████ █████████████████████████                      |
|          █████████          ████          ████     ███     ███     ███     ███     ███          ████      █████  ██████████████████████████████████     ████████████████████████                       |
|            █████████     ████████        ████     █████████████████████████████     ███         ████████   ███   ███████   ██████████████████████       ██████████████████████                         |
|                 ████       ██████       ████     ████████████      █████████████     ███        ███████    ██    ██████   █████████████████     ██      ████████████████████                           |
|                             ██         ████   ██████      ██        ██       ██████   ███         ███      ██    ████    ███████████████       ████     ███████████████████                            |
|                         ████████       ███ ████████       ██        ███       ███████  ███       ███████         ███     █████    █████         ████    ███████████████████                            |
|                           ███         ████████   ██       ██        ███       ███   ███████         ████                 ███      ██████         ███   █████████████████████                           |
|                          █████        ██████    ███       ██         ██        ██    ██████        ███████              ██         ██████         ██ █████████████████████████                         |
|                          ████         ████      ██        ██         ██        ██      █████            ██████                      ███████       ███████████████████ █████████                        |
|                           ████       ████       █████████████████████████████████       ████               ███████                  █████████████████████████████████         ███                      |
|                        █████         ████ ███████████████████       ███████████████████ ████                 ███████                 ████████████████████████████████                                  |
|                          ████       ██████████ ███        ██         ██        █████████████                █████                    ████████████████████████████████                                  |
|                          ███        ████       ██         ██         ██        ██       ████             █████                       ████████████████████████████████                                  |
|            ███████     █████        ████       ██         ██         ██        ██        ███          █████                         █████████████████████████████████      ██                          |
|            ███████       ██████     ██████     ██         ██         ██        ██     ██████       ██████                  ██       █████████████████████████████████   ████                           |
|                         ████        ██████████████        ███        ██        █████████████         ████            █      ████   █████████████████████████████████████████                           |
|                         █████        ████     ██████████████████████████████████████    ████       ██████            ██      ██████████████████████████████████████████████                            |
|                          █████       █████     ███       ███████████████      ███       ████        ████       █     ████     ██████████████████████████████████████████████                           |
|                        ███████        █████     ██        ███        ██       ███     █████        ██████      ██    █████    █████████████████████████████████████████████████                        |
|                           ████        ██████    ███       ██         ██       ███    ██████        ████        ███   ███████ █████████████████████████████████████████████████████                     |
|                          █████         ████████  ██       ██         ██       ███  ███ ███          ███       █████  █████████████████████████████████████████████████████████                         |
|                           ██████       ███  ████ ██       ███       ███      ███████   ███        ██████      ██████ ██████████████████████████████████████████████████████                            |
|                            ████         ███    ██████      ██       ██     ███████    ███         ████        █████████████████████████████████████████████████████████████                            |
|                           ███████        ███      ███████████ ██ █ ████████████      ███       ████████      ███████████████████████████████████████████████████████████████                           |
|                     ███      ███          ███     ████████████████████████ ████     ███          ███        █████████████████████████████████████████████████████████  █████                           |
|                  █████      ███████        ████    ███     ███     ███     ███     ███        ███████          ██████████████████████████████████████████████████████     ███                          |
|                █████       ██ ████          ████    ███     ██     ███    ███   █████          ███████           ████████████████████████████████████████████████████        █                         |
|             ██████            ██████         █████   ███    ██     ██    ███   █████         █████                   ████████████████████████████████████████████████                                  |
|              ██              ███████           █████  ████  ███   ███   ███  ████            ███████                     ████████████████████████████████████████████                                  |
|                                 ██████           ██████████ ███  ███  █████████            █████                         ████████████████████████████████████████████        █                         |
|                                 ██████  █           ██████████████████████████          ██ ██████                        ████████████████████████████████████████████    ████                          |
|                                    █████            ██████████████████████████          ██████                           ████████████████████████████████████████████  █████                           |
|                                   █████████         ███      ████████      ███        █ ███████                          ██████████████████████████████████████████████████                            |
|                                      ██████  █      ███     ███   ███      ███     █  ██████                             ██████████████████████████████████████████████████                            |
|                                      ██ ██████  █   ███    ███     ███     ███  █  █████████                             ██████████████████████████████████████████████████                            |
|                             █           █████████  ████   ███       ███    ███  ████████                                 █████████████████████████████████████████████████████                         |
|                           ████          ██ ██████ █████  ███         ███   ███████████  █                  ██████████████████████████████████████████████████████████████████████                      |
|                          ████              ██ █████████ ████          ███  ███████  ██                      ███████████████████████████████████████████████████████████████████                        |
|                           █                    █  █████ ███            ███ ████ ██                          ████████████████████████████████████████████████████████████████                           |
|                                                █  ████████              ███████                           ████████████████████████████████████████████████████████████████                             |
|                                                    ██████                ██████                            █████████████████████████████████████████████████████████████████                           |
|                                          ███        █████                █████                              █████████████████████████████████████████████████████████  ██████                          |
|                                          ██         ██████████████████████████                              █████████████████████████████████████████████████████████      ██                          |
|                                         ███         ███       █████        ███                                          █████████████████████████████████████████████                                  |
|                                        ███          ███       █████        ███                                           █████████████████████████████████████████████                                 |
|                                        ██           ███      ███████       ███                                           █████████████████████████████████████████████                                 |
|                                        ██           ███     ███   ███      ███                                           ██████████████████████████████████████████████                                |
|                                                     ███    ███     ███     ███                                            ██████████████████████████████████████████████     █                         |
|                                                     ███   ███       ███    ███                                            ███████████████████████████████████████████████    ██      █                 |
|                                                     ███  ███         ███   ███                                             ███████████████████████████████████████████████   ███   ███                 |
|                                                     ███ ████          ███  ███                                              ███████████████████████████████████████████████  █████████                 |
|                                                     ███ ███            ███ ███                                              ██████████████████████████████████████████████████████████                 |
|                                                     ██████              ██████                                               █████████████████████████████████████████████████████████                 |
|                                                     █████                █████                                                 ████████████████████████████████████████████████████████████            |
|                                                                                                                                                                                                        |
|                                                                                                                                                                                                        |
|                                                                                                                                                                                                        |
|                                                                                                                                                                                                        |
|                                                                                                                                                                                                        |
|   █████████    ██████████  ██████████  ██████████  ████     ███    ████████     ███  ████     ████  ██████████       █████████    ████     ███   ████       ████   ████       █████  ████ ████████████ |
|  ███████████   ██████████  ██████████  ██████████  █████    ███  █████  █████   ███   ████    ███   ██████████       ████   ███   ████     ███   █████     █████   █████     ██████  ████ ████████████ |
| ████     ████  █████       ████        ████        ██████   ███  █████    ███   ███   ████   ████   ███             ████     ███  ████     ███   █████     █████   ██████    ██████  ████      ███     |
|████       ████ █████       ████        ████        ███████  ███   █████         ███    ███   ███    ███             ██████        ████     ███   ██████   ██████   ██████   ███████  ████      ███     |
|████       ████ ██████████  █████████   █████████   ███████  ███    ████████     ███    ███   ███    █████████          ████████   ████     ███   ██████   ██████   ███████  ███████  ████      ███     |
|████       ████ ██████████  █████████   ████        ████ ███████        ██████   ███     ███ ████    ████                 ███████  ████     ███   ███ ███ ███ ███   ███ ███ ███ ████  ████      ███     |
|████       ████ █████       ████        ████        ████  ██████          █████  ███     ███ ███     ███                     █████ ████     ███   ███  █████  ███   ███  ██████ ████  ████      ███     |
| ████     ████  █████       ████        ████        ████   █████  ████     ███   ███     ███████     ████            ████    ████   ████   ████   ███  █████  ███   ███   ████  ████  ████      ███     |
|  ██████████    █████       ████        ██████████  ████   █████   ███████████   ███      ██████     ██████████       ███████████    █████████    ███   ███   ███   ███   ████  ████  ████      ███     |
|      ███                                                             █████                                             ███████        █████                                                            |
+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

This can be used if you are trying to prototype some frame but don't want to wait on the slow draw methods.


#### draw

Draw a frame, takes longer due to full EPD refresh.

> draw()

```python
>>> epd.fill(0)
>>> epd.image('img/epd_logo.bmp')
>>> epd.draw()
```

![image](https://github.com/Cisco-Offensive-Summit/badge-2024/assets/74208575/271935b2-586c-417e-b650-01ed1fd5f5b5)


#### update

Draw frame, may cause ghosting if used too frequently.

> update()

```python
>>> epd.text("Hello World", 10, 10, 1)
>>> epd.update()
```


#### update_partial

Update part of a frame, due to limitations of the display it must be a set of horizontal lines.

> update_partial(line_nums: range)

```python
>>> epd.text("Hello World", 10, 10, 1)
>>> epd.update(range(10,20, 1))
```

--- 

### Speed

The driver contains some settings to try and increase the speed of updating the display, which can be quite slow.  

#### draw() vs update()

The `draw()` function goes through the full 4 stage process of updating the EINK display.

1. Compensate (draw the currently display image in negative)
2. Full white frame
3. Inverse (draw new frame in negative)
4. Normal (draw new frame)

This is great if you want to stop ghosting from occurring, however it is not very useful if you are only changing a small portion of the display.  

The `update()` function skips the first 3 steps and just draws the new frame, this greatly decreases the time to update the display.

#### update_partial

Updating only a set of horizontal lines also decreases update time.

#### Fast Mode

Fast mode is an out-of-spec driving mode to try and reduce the required timing events needed to drive the display.

Specifically, the way the EPD wants to be driven is as such:
1. Turn on the display
    - Minimum 20ms delay
2. Write to display
3. Power off display 
    - Minimum 450ms delay

'Fast Mode' Does not turn off the display, eliminating roughly a half second on every write.  
This, coupled with using `update` instead of `draw`, allows for updating a full frame in about 0.9 seconds.

```python
>>> epd.enable_fast_mode()
>>> epd.disable_fast_mode()
```

Since this is an out-of-spec driving mode, expect some 'strangeness' with the display.  
I'd advise only enabling this for a short amount of time, for something like an animation when launching an app.