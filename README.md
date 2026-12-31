# YorkU Sim

A 3D, multiplayer simulation of York University's Keele campus that runs in your browser. Nothing to install, on a computer or a phone.

**1,500+ real active users in 2 days and growing.**

**[Play it at yorkusim.ca](https://yorkusim.ca)**

![York's Harry W. Arthurs Common and Vari Hall at sunset, seen from above](images/campus.jpg)

> **The source code is private, to prevent copying.** This page shows what the game is and how it was built. Recruiters and hiring managers can ask for a walkthrough of the code. Contact links are on [my profile](https://github.com/NehmanDevelops).

## What you can do

- Walk a campus drawn at real scale from map data: 941 buildings, with the lecture halls, libraries, colleges, residences and both subway stations open to walk into.
- Meet up to 50 people on each server, with text chat, emotes and voice chat that gets quieter with distance.
- Challenge someone in the Break Room to pool, table tennis, air hockey, bowling and more, or play the computer.
- Race to class, play soccer, throw snowballs in winter, ride a scooter, or get chased by the geese.
- Dress your character with free and paid items. Payments go through Stripe.

| | |
| --- | --- |
| ![Two players talking by the fountain, with the game's buttons, map and chat on screen](images/friends.jpg) | ![The Break Room, with pool tables, giant chess and arcade machines](images/breakroom.jpg) |
| Two players by the fountain | The Break Room |
| ![A student sitting in an empty lecture hall](images/lecture.jpg) | ![A student at a desk in the library, with lamps and bookshelves](images/library.jpg) |
| A lecture hall | Scott Library |
| ![A student running across the snow with geese behind](images/geese.jpg) | ![Campus at night in the snow, with lit windows and lamps](images/night.jpg) |
| The geese | Campus on a winter night |

The same game on a phone, with touch controls:

<img src="images/phone.jpg" width="260" alt="The game on a phone, with touch buttons for riding, jumping and chat">

## How it's built

| Part | What it uses |
| --- | --- |
| 3D world | three.js, with my own collision, camera, floor plan and character code |
| Map | OpenStreetMap outlines, checked in tests against York's own campus map |
| Interiors | Floor plans written as data, plus hand-built rooms for the main buildings |
| Multiplayer | WebSockets on Node.js, with rooms of 50 that open and close as people arrive |
| Saves | SQLite on the server, with a code to carry your player to another device |
| Payments | Stripe Checkout, with signed webhooks. A refund takes the item back |
| Sound | Every sound is generated in code, so there are no audio files to download |
| Hosting | One Docker container on Railway |

More than 70 automated tests cover payments, saves, multiplayer, the mini-games and the map.

## Rights

© 2026 NehmanDevelops. All rights reserved. The text and images on this page may not be reused without permission.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), under the Open Database Licence.

This is a fan-made project. It is not affiliated with or endorsed by York University.
