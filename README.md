# Mirror Tracker (Minecraft 26.2, Fabric, client-side)

Build (JDK 25):  gradlew.bat build   (Windows)  |  ./gradlew build  (Mac/Linux)
Jar: build/libs/mirror-tracker-1.2.1.jar  (ignore the -sources jar)
Needs Fabric Loader 0.20.1+ and Fabric API 0.161.0+26.2.

Commands
  /mirror fire                       aim at the block in your crosshair and run the sequence
  /mirror instafire                  snap to the instafire angle, then fire one tick later
  /mirror origin X2113 Z2017         set the cannon origin (also: /mirror origin 2113 2017)
  /mirror 1 3 5 / 2 4                run lamps manually (X lamps / Z lamps)
  /mirror landed <x> <z>             after a shot: tell it where the payload landed; the origin is corrected by the miss
  /mirror scale <x> <z>              blocks per 10-TNT batch on X / Z (default 7.82 / 7.82)
  /mirror status                     show origin and scale

Trigger: reel in (pull back) a fishing rod named "stab" = /mirror fire.

Push: one batch = 10 TNT = about 7.82 blocks on X and Z. Lamp n pushes 2^(n-1) batches.

Origin and scale are saved in config/mirror_tracker.properties.
