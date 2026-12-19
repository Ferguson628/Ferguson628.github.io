---
layout: post
title: Project Collection - Piece 2
subtitle: 
tags: 
comments: false
mathjax: false
author: M Ferguson
---

## Piece #2: R2-D2
My second final project piece is an R2-D2 shirt patch (from *Star Wars* (1977)) with a switch, a light sensor, an RGB LED, and a buzzer. When the switch is on and it becomes dark, the LED lights up and buzzer makes random R2-D2 style sounds. This is the second of three movie robots I will make; the first was the [Omnidriod](https://ferguson628.github.io/2026-11-18-projectpiece1/) from *The Incredibles* (2005).

### Materials list
- Fusible fleece
- White fabric
- Blue, black, and white embroidery floss
- 1 small piece of blue fabric
- 1 small piece of blue felt
- Hot glue (minimal, only to attach the felt)
- Conductive thread
- 1 switch
- 1 battery
- 1 RBG LED
- 1 buzzer
- 1 light sensor
- 1 Lilypad ProtoSnap Plus Board

### Paper Prototype
Below is my "paper" protoype. This is slightly different than the version that I originally pitched in a few minor ways: (1) The buzzer no longer shares a ground connection with the LED and sensor; (2) The image has been mirrored to show the view from the back; and (3) the buzzer is connected to A4 rather than A5.

![R2-D2 Paper Prototype](https://ferguson628.github.io/assets/img/r2d2paper.jpg)

### Alligator Clip Prototype
Below is my working prototype made with alligator clips. My apologies for the extremely unhelpful background, I had a better photo of my original prototype, but forget to take a nice picture once I'd had to separate the buzzer's ground connection.

![R2-D2 Alligator Clip Prototype](https://ferguson628.github.io/assets/img/r2d2alligator.jpeg)

### Progress Pictures
Here are some pictures of R2-D2 during the process:

![R2-D2 Progress 1](https://ferguson628.github.io/assets/img/r2d2progress1.jpeg)
![R2-D2 Progress 2](https://ferguson628.github.io/assets/img/r2d2progress2.jpeg)

### Final Result
Though the snaps I sewed on to be able to attach him to my shirt are not pictured, here is essentially the final product!

![R2-D2 Final 1](https://ferguson628.github.io/assets/img/r2d2final1.jpeg)
![R2-D2 Final 2](https://ferguson628.github.io/assets/img/r2d2final2.jpeg)

And here he is on my shirt:
![R2-D2 Final 3](https://ferguson628.github.io/assets/img/r2d2final3.jpg)

### Tips to my past self
My main tip to my past self would be that for some weird reason, if the sensor, buzzer, and LED all share a ground connection before the switch, then the components will continue to do their thing even when the switch is off! And they have no obvious connection to ground! But if the buzzer joins the ground connection after the switch, then everything works as intended. But it must be the buzzer specifically that is separated or the weird behavior continues. I don't know why that was happening, but that's the way to fix it I found through trail and error!

My second tip would be to consider earlier which parts of the decorative sewing will be easier/harder to complete after attaching components. I worked by color, moving on to white, then black, once I was done with blue, but by the time I got to the center grating, I had already attached the board on the opposite side, making it distinctly trickier to sew that part. 

### Citations
I adapted code found on [this website](https://github.com/marcelolarios/R2D2-Sound-Generator/blob/main/r2d2_sound_generator.ino). The code was written by Marcelo Larios.
