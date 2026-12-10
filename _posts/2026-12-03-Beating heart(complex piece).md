---
layout: post
title: "THE BEATING HEART"
subtitle: "You are my heartthrob"
gh-repo: Wiz1702/Wiz1702.github.io
gh-badge: [star, fork, follow]
tags: [Arduino, Embroidery]
comments: true
author: Wisdom Akanwe
---


## Beating Heart
The Beating Heart is the second piece in my collection, *A Heart That Glows, Beats and Sings*. It uses a vibration motor to create a repeating double-beat pattern that can be felt through the fabric.

I wanted this piece to bring the heart to life through touch. The embroidered heartbeat line on the front reflects the vibration pattern inside.

## Materials

- 1 LilyPad Vibe Board
- 1 LilyPad USB Plus, shared with the Glowing Heart
- 2 mating snap pairs—four individual halves
- Conductive thread
- Red felt for the front and back
- Stuffing
- Regular sewing thread
- Green and yellow embroidery floss
- Sewing and embroidery needles
- Scissors
- Alligator clips for testing
- USB cable and computer with the Arduino IDE

The shared Glowing Heart also contains four red LEDs and a light sensor.

## Revised Paper Prototype

My revised prototype shows the motor’s positive and negative connections running to separate snaps. Matching snaps on the Glowing Heart provide a removable connection to the shared controller circuit. Keeping the two conductive paths separate is essential.

![Revised Beating Heart paper prototype showing components, polarity, and snap connections](/assets/img/beating_heart_proto.png)

## Alligator Prototype

Before making the permanent connections, I used alligator clips to test the motor and its programmed heartbeat pattern.

![Beating Heart connected to the Glowing Heart through both snap pairs](/assets/img/alligator_clips.jpeg)

## Two Working States

**Connected**

The intended behavior is for the motor to follow the Arduino’s repeating double-beat pattern when both snap pairs are connected. I connected it at the same time I was doing the glowing light since they work together.



**Disconnected**

Opening the snaps breaks the motor circuit and stops the vibration.



Because vibration is difficult to show in a still photograph, I will show it in class and on Demo day.

## Embroidery

I embroidered a heartbeat line across the front using backstitch. Around the edge, I used green running stitch with groups of three angled straight stitches. These details connect the appearance of the piece to its movement.
![Beating Heart Piece](/assets/img/piece_2.png)
## Two Tips to My Past Self

1. **Test the complete connection before sewing.** Check the motor, program, and snaps together with alligator clips so wiring problems are easier to locate.
2. **Plan both sides of the fabric.** Keep conductive paths separate, secure the thread tightly around metal tabs, and check the back for loose ends before adding stuffing.

## Resources

- Professor Iris Howley’s COMP 103 class examples and project instructions.
- SparkFun’s *LilyPad Vibe Board Hookup Guide* for information about motor connections and control. [LilyPad Vibe Board Hookup Guide](https://learn.sparkfun.com/tutorials/lilypad-vibe-board-hookup-guide)

