---
layout: post
title: "THE HEARTBEAT GLOW"
subtitle: "Glow up heartbeat"
gh-repo: Wiz1702/Wiz1702.github.io
gh-badge: [star, fork, follow]
tags: [Arduino, Embroidery]
comments: true
author: Wisdom Akanwe
---

## Blue Heart

The Blue Heart is the third piece in my collection, *A Heart That Glows and Beats *. It uses a LilyTiny to control an LED, with a slide switch to turn the circuit on and off.

This is the piece that underwent the most transformation. It was supposed to initially have a buzzer that sings. However, it metamorphosized into a heartbeat-pattern light glow.

I wanted this piece to combine light and embroidery in a small, self-contained heart, without connecting it to the first ardiuino piece.
## Materials

- 1 LilyTiny microcontroller
- 1 sewable LED
- 1 sewable slide switch
- 1 coin-cell battery holder and compatible battery
- Conductive thread
- Blue felt for the front and back
- Stuffing
- Regular sewing thread
- Green, pink, red, and yellow embroidery floss
- Sewing and embroidery needles
- Scissors
- Alligator clips for testing

## Revised Paper Prototype

My revised prototype shows the battery’s positive terminal connected through the slide switch to LilyTiny positive. Battery negative connects to LilyTiny negative and LED negative. The LED’s positive terminal connects to the selected LilyTiny output.

Keeping these conductive paths separate helps prevent short circuits.

![Revised blue heart paper prototype](/assets/img/lilytiny.png)

## Alligator Prototype

The alligator prototype lets me test the battery, switch, LilyTiny, and LED together before sewing the permanent connections.

![Blue heart alligator prototype working](/assets/img/bluealli.png)

## Two Working States

**Switch Off**

The switch opens the power connection, and the LED remains off.

![Blue heart switched off](/assets/img/Piece_3.jpeg)

**Switch On**

The switch completes the power connection, allowing LilyTiny to run the LED’s pattern.(I am still working on it)


## Embroidery

I decorated the blue felt with a green running-stitch border and groups of angled straight stitches. A pink heartbeat line crosses the front, while small yellow and red stitches around the LED draw attention to the light.

## Two Tips to My Past Self

1. **Test before sewing.** Use alligator clips to check the complete circuit, including the switch and LED polarity.
2. **Check both sides before closing the heart.** Secure connections around the sewing tabs and trim loose conductive-thread ends before adding stuffing.

## Resources

- Professor Iris Howley’s COMP 103 class examples and project instructions.
