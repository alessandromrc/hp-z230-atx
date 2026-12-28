# HP Z230 tower with a normal ATX PSU

I wanted a standard ATX power supply in my HP Z230 tower. I bought one of those 24 pin to 18 pin adapter cables and it didn't work, so I ended up modding it. It boots now, and I couldn't find a guide for this exact machine, so here's mine.

The fix was replacing the small voltage booster inside the cable with an MT3608 module and setting it to 11.16 V, which is what I measured on the original HP PSU. With the MT3608 at 12.10 V the fans went to full speed and nothing else happened.

This is for the **tower** (18 pin plug). The SFF model has different plugs, so don't use this wiring there.

I only did this on my own PC. Check everything with a multimeter, because the wrong voltage can kill the board. Don't open the PSU itself either, it can hold a dangerous charge even unplugged.

## What I used

- A 24 pin to 18 pin adapter cable, the kind sold for the Z420 and Z620
- An MT3608 boost module
- [MT3608 case](https://makerworld.com/en/models/1678877-mt3608-case) by Leroyd (3D printed)
- [HP Z230 ATX PSU mount](https://www.printables.com/model/1935642-hp-z230-atx-psu-mount) by Lem (3D printed)
- Four #6-32 screws for the PSU, plus the original HP ones for the mount
- Multimeter, soldering iron, 18 to 20 AWG wire, heat shrink

![The adapter cable](images/adapter-cable.jpg)

![The MT3608 module](images/mt3608.jpg)

*Seller photos.*

## What was wrong with the cable

The board wants about 11 V on standby, but an ATX PSU only gives 5 V. The cable has a tiny booster under the black sleeve to deal with that.

Mine showed 12 V on the multimeter, but the PC only started if I fed it 12 V from another supply. A multimeter barely draws any current, so a weak booster looks fine until you plug the board in.

My first try was adding the MT3608 with the old booster still connected. Don't do that, take the old one out.

## Pinout

The pin functions come from a Z420/Z620 diagram. I checked what I could on my cable and on the HP PSU.

| 18 pin plug | What it is | Goes to (ATX 24 pin) |
| --- | --- | --- |
| 1, 10 | 5 V made by the board | Nothing, leave empty |
| 2 to 6, 11 | Ground | Any ground |
| 7, 15 | 12 V | Jumper between the two |
| 8 | Power on | Pin 16 (green) |
| 9 | PSU ID | Nothing, the HP plug has no pin here |
| 12, 14 | 12 V | Pins 10 and 11 (yellow) |
| 13 | 12 V, same as 12 | Empty on my cable |
| 16 | Fan control | Nothing |
| 17 | Standby, 11.16 V | Pin 9 (purple), through the MT3608 |
| 18 | -12 V | Pin 14 (blue) |

What I measured:

- HP PSU without the board: 12.16 V on pin 14, 11.16 V on pin 17, 0 V on pin 10
- HP PSU with the PC on: 5 V on pin 10, so that 5 V comes from the board. Don't feed anything into it.

The black loop between 7 and 15 is meant to be there. Leave it alone.

## Wiring the MT3608

```text
ATX pin 9 (purple)  ->  VIN+    VOUT+  ->  18 pin plug, pin 17
ATX ground          ->  VIN-    VOUT-  ->  18 pin plug, pin 3
```

## Doing it

1. If your HP PSU still works, unplug it from the board, power it and measure pin 17 against pin 3. Use your own number if it isn't 11.16 V.
2. Unplug everything and cut the sleeve open. Find out which purple wire goes to which plug with the continuity mode.
3. Remove the old booster and solder in the MT3608.
4. Make sure VIN+ and VOUT+ aren't shorted to ground.
5. With the 18 pin plug **not** connected to the board, turn the PSU on and set the MT3608. The screw can take a lot of turns before anything changes.
6. Put the module in its case and insulate any loose wire. If you have a spare yellow one, it's 12 V when the PC is on.
7. Mount the PSU, then plug in the 18 pin and CPU connectors.
8. Start with one stick of RAM and no drives or cards. If Caps Lock reacts on a USB keyboard, it's alive.
9. Add the rest one piece at a time.

I got an RTC error on the first boot. That's just the clock after clearing the CMOS, so set the date and time and carry on.

### Printing notes

Print the PSU mount in PETG or something stronger. Print the thin template first to check that it fits your PSU, and countersink the screw holes before mounting it. The fit in the case is loose, so the screws have to hold it. Also check that the PSU fan isn't blocked.

I'd use PETG for the MT3608 case too, since the module gets warm.

## If it doesn't boot

Try the original HP PSU first. If the PC boots with it, the board, CPU and RAM are fine and the problem is in the cable or the ATX PSU.

After that, measure pin 17 with the board connected. If it drops, either the booster or the 5 V standby on your PSU is too weak.

If the disk light stays on, unplug all the drives and try again.

The red blinks on the power light mean something too:

| Blinks | Problem |
| --- | --- |
| 2 | CPU too hot, check the cooler |
| 3 | CPU not detected |
| 4 | Power |
| 5 | RAM (normal if there's none installed) |
| 6 | Graphics card |

## Still not sure about

- Why 12.10 V didn't work. My guess is that standby has to stay below the main 12 V so the PSU takes over once the PC is on. I didn't go back to test it.
- How it holds up under heavy load. I haven't tested that yet.

If you try this on yours, open an issue and tell me how it went.

## Links

- [HP Z230 service manual](https://www.levnapc.cz/ProductsFiles/hp-z230-workstation-manual-en.pdf) (blink codes)
- [Z420 ATX mod](https://watchmysys.com/blog/2022/06/hp-z420-atx-modification/)
- [HP forum thread on the Z420 18 pin plug](https://h30434.www3.hp.com/t5/Business-PCs-Workstations-and-Point-of-Sale-Systems/HP-z420-motherboard-18-pin-layout/td-p/5835021)
