# Differential Swerve Robot

<p align="center"><img src="IMAGES/hero.png" width="520" alt="Differential swerve robot"></p>

*This README was compiled with AI from my spoken notes.*

A four-module differential swerve robot with a turret, almost entirely 3D printed and driven by NEMA 17 steppers.

The mechanical parts cost about $110 to $150. A commercial FRC swerve module costs $500 or more with motors, and that is for one module. With breadboard electronics, the whole robot is under $200.

<p align="center"><img src="IMAGES/cad_top.png" width="520" alt="CAD, top view"></p>

## Cost

| Build | Cost |
|---|---|
| Mechanical parts | $110 to $160 |
| Electronics, breadboard wiring | $57 to $66 |
| Total, breadboard build | $167 to $224 |

These are Amazon prices. The low end uses 38mm motors and 48 U-groove bearings. The high end uses 48mm motors, 64 bearings and better bolts. Filament, the optional turret bearing, the optional slip ring and the optional cover are not included. The full BOM is in [`USEFUL/BOM.xlsx`](USEFUL/BOM.xlsx).

## Printing

Printing everything takes a few days and a few rolls of filament.

The wheels are PLA. TPU should also work, and you can design your own wheel. Any wheel has to touch the ground in a line contact at the center of the wheel. If the contact point moves off center, the control code gets screwed up.

## Motors

The drive uses eight NEMA 17 steppers, two per module. I used 48mm motors, which have more torque than the robot needs. 38mm motors should also work. 23mm pancake NEMA 17s do not work because they are not strong enough.

## Stepper drivers

A4988, DRV8825 and TMC2209 stepsticks all work.

- **TMC2209** is the best of the three and is quiet. My PCB is laid out for A4988s, so TMC2209 UART control is not possible without big changes to the board. The drivers still run in step/dir mode.
- **A4988** is loud and buzzes, but you can play music with it. This is why my PCB was designed for A4988s.
- **DRV8825** shut off on their own in my experience. I don't recommend them.

## Electronics

You can wire the drivers on a breadboard or use a driver PCB. Breadboard wiring is harder but much cheaper.

My PCB is a 4-layer, 12-channel stepper driver board (PCBWay sponsored mine). I designed it as a general-purpose board for future projects, so it is bigger than this robot needs and the middle is empty. Only 9 channels are used here. There is room in the middle to add an MCU.

<p align="center"><img src="IMAGES/wiring.jpg" width="440" alt="Driver PCB under the turret ring"></p>

### Microcontroller

I used an ESP32. Any MCU with about 20 GPIO pins works.

- 16 pins for the 8 drive motors (step and dir each)
- 2 pins for the turret motor
- 1 pin for the global enable on the PCB, which saves a lot of power when the motors are idle

That is 19 pins. A second turret stepper adds 2 more, for 21.

### Battery

With TMC2209s and 48mm steppers, peak current draw is about 2A. A 6S 5Ah Li-ion pack is more than enough. These are safer than LiPos and on Amazon they usually come with a BMS and charger. They are more cube-shaped than a LiPo, which is lower profile.

The MCU can run from a USB power bank. If you want to run it from the main battery, add a 5V buck converter.

## Assembly tips

### U-groove bearing spacing

Each module uses 12 to 16 U-groove bearings, so the robot needs 48 to 64 in total. 8 bearings per module hold the ring gears. Another 4 to 8 per module mount the module in the chassis.

The most important dimension is the spacing of the U-groove bearings, both inside each module and in the wheel frame on the chassis.

- If the spacing is too small, the bearings don't hug the groove on the ring. The ring is too loose and the gears skip all the time.
- If the spacing is too big, there is too much friction. In the worst case you can't mount the ring at all.

The torus bead on the ring has a smaller radius than the groove in the bearing. As the robot breaks in, the bead wears to match the groove and the motion gets smoother.

If your spacing is off, use the included spacing jig to find the right value. The jig steps in 0.1mm increments. Then edit the STEP file to set that spacing and re-export the part.

### Gear skipping

If the modules skip under hard acceleration, fill more of the 8 mounting bearing slots around each module. More bearings hold the module tighter but also add friction.

## Turret

Turret assembly instructions are not included because the wiring depends on whether you use the PCB or a breadboard. The turret is fairly simple to put together. It lifts straight off, so you can reach the electronics underneath.

The turret uses one stepper by default. If you add a second turret stepper, you also need a slip ring so the wires can pass through the rotating joint. A 12-wire slip ring costs about $20, and the adapter plate and turret gear are designed to fit one.

The turret bearing can be 3D printed, and the file is included. You can also buy an equivalent bearing with a 100mm inner diameter and 125mm outer diameter for about $20. This is optional.

## Turret example: gel blaster

<p align="center">
  <img src="IMAGES/gun_side.jpg" height="440" alt="Gel blaster attachment on the turret, side view">
  <img src="IMAGES/gun_firing.jpg" height="440" alt="Gel blaster attachment firing at a target with the tracer unit">
</p>
<p align="center"><em>Gel blaster attachment, one possible use for the turret. Right: firing at a target with the tracer unit.</em></p>

The turret is a platform, and what goes on it is up to you. Mine carries a gel blaster (a toy that shoots water gel balls), a laser and a camera. The files are in [`CAD_STLS/Turret example`](CAD_STLS/Turret%20example). They are provided as-is for reference, with no assembly instructions. Everything is designed around one specific blaster that I took apart and modeled, so expect to edit the STEP file if you use anything else.

| File | What it is |
|---|---|
| `Turret_example.stp` | The turret attachment assembly |
| `ForkLeft.stl`, `ForkRight.stl` | The two pivot forks, as meshes from generative design |

The forks are topology optimized for looks only. A plain bracket would work just as well. The gun shells also have a lot of cosmetic features, and cutouts so you can see the gearbox working.

### Parts

- **Gel blaster:** [amazon.com/dp/B0GTQL427D](https://www.amazon.com/dp/B0GTQL427D). Only the gearbox, the battery cells and the tracer unit are used.
- **Slip ring:** [amazon.com/dp/B07NW9PT4P](https://www.amazon.com/dp/B07NW9PT4P). 12 wires, rated 2A per wire.
- **Powered magazine:** [amazon.com/dp/B0GV4XBP9R](https://www.amazon.com/dp/B0GV4XBP9R).
- **Laser:** Oclaro HL63193, 638nm, 700mW red laser module with driver and 3-element glass lens, from DTR LPF on eBay. It sits in a standard 12mm laser housing, so any 12mm module fits and you can use other wavelengths and powers. You need a driver for it.
- **Camera:** Arducam on top of the barrel, connected to a Raspberry Pi Zero 2 W for computer vision and tracking.
- **MOSFET modules:** 3 standard Amazon modules, one each for the gun, the magazine motor and the laser.
- **Other:** a 5V buck converter, 1N5822 Schottky diode, 10k resistors.

### Mechanical

The gearbox is mounted sideways. Two printed shells bolt onto it and adapt it to the forks. A sector gear and a simple drive gear on a stepper set the elevation.

To get the gearbox out of the blaster, you have to desolder a bunch of stuff from it. Keep the small PCB with the male JST header that the battery plugs into. It is useful for connecting the cells on the turret. Use the stepper D-shaft jig (`USEFUL/StepperShaftClearanceJig.stl`) to get the shaft fit right before printing the drive gear.

The magazine that comes with the blaster does not work here. It is gravity fed: gravity drops the balls onto a screw that pushes them up, so it only works right side up, and on this turret the magazine is mounted on the side. You need a powered, spring-loaded magazine like the one linked above. It fits the socket on the gun shell. You might need to wrap some tape around the top for a better fit.

The kit also comes with a tracer and smoke unit. It needs an adapter to fit on the bare barrel of the gearbox. This adapter is left as an exercise for the reader.

### Slip ring wiring

| Wires | Use |
|---|---|
| 4 | Elevation stepper |
| 4 | Power, two wires in parallel for + and two for - |
| 2 | Signal: one for the laser MOSFET, one shared by the gun and magazine MOSFETs |
| 2 | Spare |

Power is paralleled because a single 2A wire is too thin.

**Be very careful about shorts.** This layout leaves only 2 spare wires. If you burn out more than that, you have to get a new slip ring and redo the whole turret, which is a huge pain.

### Power

Turret power comes from whatever battery runs the robot. I had a 24V Li-ion pack lying around, so I used that. 12V also works, but the current through the slip ring doubles, so be careful.

A buck converter on the turret steps this down to 5V. The 5V rail splits three ways:

- **Laser.**
- **Magazine screw motor.** Keep this around 5V. At higher voltages (12V for example) it shreds the gel balls instead of feeding them. To power it reliably, scratch the electrodes on top of the magazine and solder wires to them. A latching clip with spring-loaded pogo pins would be better, but it was too much work.
- **Pi Zero 2 W.**

The gearbox does not run from this supply. It pulls so much current at startup that it trips the short-circuit protection of every standard Amazon buck converter I tried. Instead, it has its own small battery on the turret, made from the Li-ion cells in the battery that comes with the blaster. That battery is just two cells, not even wired together, ending in a 4-wire JST-XH, so you can set it up for about 4V or 8V. 8V fires faster. I added a third cell and ran it at 12V. Any more than that and the gearbox smokes. The cells are small enough to fit under the gun on the turret.

### Switching

Each MOSFET module switches the negative side of its load.

- Battery positive goes straight to the gearbox motor. Negative goes through the MOSFET module.
- Put a 1N5822 Schottky diode across the motor. Without it, the motor destroys the MOSFET every time it switches off.
- Put a 10k pull-down resistor on each MOSFET module's signal input. Without it you get very annoying issues.
- The gun and magazine modules can share one signal wire.

### Layout

The electronics are crammed into the space between the turret gear and the adapter plate, and mine are messy. The shells have wire management holes built in. For the MOSFETs and the buck converter, you just have to be neat and mount them on the adapter plate. One trick is to heat the pins that stick out under a module with a soldering iron and press it into the top of the gear, where it embeds itself.

It would be pretty easy to design a small PCB for the turret, or to swap in other peripherals.

### Laser safety

A 700mW laser is Class 4 and can cause permanent eye damage instantly, including from reflections. Wear goggles rated for your wavelength and control where the beam can go.

## Cover

The cover is optional and only cosmetic. SendCutSend quoted about $125 to laser cut it from polycarbonate (mine was sponsored). If you have access to a laser cutter, it costs only the material.

You can also 3D print the cover as four segments that lock together. The downside is that it hides the mechanism, which is the interesting part of the robot.

## Known limitations

- Steppers limit top speed and can lose position without encoders.
- The U-groove bearing ring mount has some play.
- The gears can skip at high speed.
- The design works best at low speed. A heavier-duty version would need large ring bearings and encoders.

## Credits

- James Lin reworked the V2 CAD around sideways 48mm motors and bevel gears.
- The Standard Manufacturing Company sponsored the robot. 
- LDO Motors sponsored the stepper motors.
- PCBWay sponsored the driver PCB.
- SendCutSend sponsored the transparent cover.
