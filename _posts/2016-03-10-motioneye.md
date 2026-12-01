---
title: "MotionEye on the Pi"
layout: post
date: 2016-03-10
#image: /assets/images/markdown.jpg
headerImage: false
tag:
- technical
- raspberry pi
- motioneye
star: false
hidden: false
category: blog
author: varunmehta
description: MotionEye on the Pi
---

We are on a month-long vacation, leaving the home all by itself. This was the perfect opportunity to put a home surveillance system in place. There was nothing I could do remotely if anything happened, but I would not want to let the jackasses who broke in get away!

## Hardware in use
* Raspberry Pi 2 (will work with 3 too!)
* Logitech 720p old web cam
* Sony PS3 Eye 480p web cam
* 64GB SD card for OS and data capture

![box](/assets/images/posts/motioneye/IMG_7418.jpg)

I tore the "Easy carry Ziplock" box on the sides for the cables to pass through. It was placed near the window, and I did not want to leave the Pi running naked; since I did not have a proper enclosure, I put it in this box. I placed two cameras around the room: one on the lamp, which would monitor 4 entry/exit points in the house, and the other near the porch, to monitor if anyone was approaching the front door.

![camera1](/assets/images/posts/motioneye/IMG_7417.jpg)

![camera1](/assets/images/posts/motioneye/IMG_7419.jpg)

### Steps to install MotionEye

{% gist varunmehta/8b74afc5d5a2ec9779d7 %}

## Outcome

Using frame difference comparison in motionEye, I was able to check when someone arrived and was in my driveway, or when the mailman arrived. The Pi is great, but lacks the processing power to keep up with the processing needed by the application.