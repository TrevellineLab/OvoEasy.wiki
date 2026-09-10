# OvoEasy Incubator Unit Assembly Procedure

## Overview

The OvoEasy incubator framework, designed by Brian Trevelline & John Sanders, is “for axenically-raising oviparous vertebrates for experimental microbiome studies”. 

The units are designed to have a construction process that utilizes affordable 3D printed modules, as well as standardized hardware & components. Each incubation unit has the capability of being networked together & controlled through a central browser access point. 

This document serves as a procedural framework for the construction process of the OvoEasy incubation units.

# Box Preparation

Be aware that heating Styrofoam can & will release toxic fumes, so please try to remain under a hood. Most of the preparation work is to prepare the Styrofoam boxes that the custom PCB board & 3D printed parts will be installed into.

## Bill of Materials
### Tools & Hardware
- Styrofoam Box (20″ × 13 ¼″ × 15 ⅝″) 
- Heat Wand
- 3D Printed Template Frame
- Tile
- Something to prop the frame & tile onto
- [3D Printed Frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Frame/Frame.stl)

### Procedure

1. Place the Styrofoam box into the hood, ensuring that the lid of the box is on top, & ensure that the heat wand is plugged in.

<p align="center">
<img width="126" height="176" alt="image" src="https://github.com/user-attachments/assets/8af161f2-6fe3-4484-a174-804719026d9d" />
</p>

> **Note:**
>
> - We used test tube racks/holders to provide a little more room to align the template frame for tracing the guideline & the tile when cutting.

2. Place the 3D printed template frame aligned with the bottom of the box & centered with the sides, ensuring that the template is taller than it is wide.

<p align="center">
<img width="126" height="176" alt="image" src="https://github.com/user-attachments/assets/c303206c-36ac-4d04-8feb-117f11bb467a" />
</p>

3. Using a Sharpie or similar marker, trace the inside of the template onto the box, creating a guideline to cut.

<p align="center">
<img width="126" height="176" alt="image" src="https://github.com/user-attachments/assets/f66393e5-80d2-4084-af8a-62a480588241" />
</p>

> **Note:**
>
> - Try to keep the line thinner, it will help.

4. Align the tile with the side of the guideline that supports your dominate hand.

<p align="center">
<img width="126" height="176" alt="image" src="https://github.com/user-attachments/assets/f5af813e-f695-432d-bb34-93ba3cf85c53" />
</p>
<p align="center">
<img width="126" height="176" alt="image" src="https://github.com/user-attachments/assets/475e398d-a70a-46e2-9549-e597039e567a" />
</p>

> **Note:**
>
> - The boxes are tapered, meaning you will have to pay attention to ensure that the tile is fully aligned with the guideline.
> - Once in place, push the tile into the box to ensure that it remains in place.

5. Heat the wand by holding in the trigger, ensuring that let it heat for at least 10 seconds (or until the wand is smoking) &, using the tile as a physical guide, begin the cut.

> **Note:**
>
> - How hot the wand is what determines how quickly you’re going to make the cut, so it is important to ensure that it is hot enough.
> - You MUST keep your hand as still as possible, while also ensuring that you keep your hand straight!

6. Once one side is cut, flip the box & cut the line aligned with your dominate hand;  rinse & repeat until all sides are complete.

7. For the corners, cut diagonally into the box and drag the wand into the cutout Styrofoam, NOT into the box itself! Then, clean the edges up as best as you can.

8. Finally, test fit the 3D printed frame.

> **Note:**
>
> - The frame should have a very tight, cumbersome fit, so don’t be worried you need to use a bit of force.
> - Do NOT remove the frame by the middle or you could break it.

# Frame & Door Assembly

The following is a procedural framework for constructing the core of the OvoEasy incubation unit that accounts for humidity control, networking, power regulation, & the general housing framework. Note that the process utilizes soldering, specific component arrangement, & careful attention to detail.

## Bill of Materials
### Hardware

- **13** M3 x 0.5 x 16 mm hexagon socket self-tapping screws
- **1** (xx) mm shoulder screw
- **2** 15 mm metal dowel rods
- **1** 30 mm metal dowel rod
- **1** set of small, metal ball bearings
- **1** (xx) mm flanged bushing
- **2** bushings
- Foam chord

### Assembly Pieces

- **1** [frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Frame/Frame.stl)
- **1** [door frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door%20frame%20-%20integrated%20latch.stl)
- **2** [hinge door pieces](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/hinge_door.stl) (hinge_door)
- **1** [door](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door.stl)
- **2** [door frame hinge pieces](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/hinge_frame.stl) (hinge_frame)
- **1** [catch](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Catch.stl)
- **1** [latch](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/latch%20-%20latch%20dog.stl)
- **1** [latch cap](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/latch%20-%20bolt%20cap.stl)

## Frame Assembly Procedure

1. Align the [door frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door%20frame%20-%20integrated%20latch.stl) to the [frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Frame/Frame.stl) & secure using:
    - 9 M3 x 0.5 x 16 mm hexagon socket head cap self-tapping screws

<p align="center">
<img width="126" height="176" alt="image" src="https://github.com/user-attachments/assets/99aca96d-e437-4114-9baa-054cdad6e35f" />
</p>

> **Note:**
>
> - Screw in each of the four corners first.
> - Ensure that the frame is fully screwed in by checking the sides.

2. Insert a bushing & an M3 plastic washer into the [door frame hinge pieces](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/hinge_frame.stl) inserts.

> **Note:**
>
> - This should be completed on the left side of the door frame.

3. On the [door frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door%20frame%20-%20integrated%20latch.stl), insert the 2 [hinge-frame pieces](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/hinge_frame.stl) into the cutouts & secure them using:
    - 4 M3 x 0.5 x 16 mm hexagon socket screws

> **Note:**
>
> - This should be completed on the left side of the frame.

4. Assemble the [latch](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/latch%20-%20latch%20dog.stl) by first placing the sandwiched barring into the [latch cap](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/latch%20-%20bolt%20cap.stl) & then inserting a flanged bushing into the [latch](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/latch%20-%20latch%20dog.stl) itself.

5. Place the [latch](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/latch%20-%20latch%20dog.stl) on the [door frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door%20frame%20-%20integrated%20latch.stl) flanged bushing side down,
then place the [latch cap](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/latch%20-%20bolt%20cap.stl) on the latch aligned with the hole, 
& then secure using:
    - 1 xx mm shoulder screw

6. Stick double-sided tape along the inner rim of the [door frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door%20frame%20-%20integrated%20latch.stl)’s window, remove the protective cover on the acrylic & then install the acrylic.

## Door Assembly Procedure

6. Run foam lining along the interior track of the [door](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door.stl).

<p align="center">
<img width="126" height="176" alt="image" src="https://github.com/user-attachments/assets/232f83fb-e1b0-4d19-9fa6-c61c866d3239" />
</p>

7. Add a touch of super glue & insert 1 15 mm metal dowel rod into the each pair of [hinge door pieces](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/hinge_door.stl) (hinge_door).

<img width="109" height="84" alt="image" src="https://github.com/user-attachments/assets/739a22d0-9eb6-4f01-9bd5-d430981ca9d5" />

8. Insert the 2 [hinge door pieces](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/hinge_door.stl) to the [door](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door.stl) &, using the cut outs as a guide, secure them to it using:
    - 4 M3 x 0.5 x 16 mm hexagon socket screws

<img width="109" height="87" alt="image" src="https://github.com/user-attachments/assets/c0e54b73-6307-4ca3-a780-0472dd01de45" />

9. Add a touch of super glue into the [catch](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Catch.stl) insert & insert 1 30 mm metal dowel rod into the insert. Then, install it into the insert & secure them using:
    - 2 M3 x 0.5 x 16 mm hexagon socket screws

<img width="110" height="97" alt="image" src="https://github.com/user-attachments/assets/86e600a6-c3b3-4991-9572-f141d982698e" />

> **Note:**
>
> - This should be on the right side of the [door](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door.stl).
> - Use any tool to hammer the dowel into the insert if necessary.

10. Stick double-sided tape along the inner rim of the [door frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Door_Module/Door%20frame%20-%20integrated%20latch.stl)’s window, remove the protective cover on the acrylic & then install the acrylic.

# Humidity Module Assembly

## Bill of Materials
### Hardware

- **9** M3 x 0.5 x 8 mm hexagon socket screws
- **3** M3 x 0.5 x 8 mm button head screws
- **8** stud magnets
- **3** square nuts
- **2** 19-size rubber bands (3-1/2” x 1/16”)
- **2** strips of standard wire (~1 ft)
- **1** plastic cup
- Foam chord
- **1** atomizer with water wick
- **1** IR sensor
- **1** peristaltic pump
- **1** vacuum pump

### Assembly Pieces

- **1** [humidity frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_frame.stl)
- **1** [reservoir carrier](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_carrier.stl)
- **1** [reservoir lid](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_lid.stl)
- **1** [vacuum pump cradle](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/370_carrier_print_OvoEasy%20Door_carrier.stl) (370_carrier_print_OvoEasy Door_carrier)
- **1** [humidity cover](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_cover.stl)
- **1** [deflector](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/deflector.stl)

## Module Assembly Procedure

1. Prepare peristaltic pump & vacuum pump by acquiring a little under a foot of wire for each, separate the two strands on both sides, & then strip them on both sides.

<img width="65" height="86" alt="image" src="https://github.com/user-attachments/assets/9277be0f-2b01-4b86-8962-fcab55e0ee03" />

> **Note:**
>
> - Wires should be cut to around ~12 inches.

2. Wrap one side of the exposed wire loosely through the terminals on each pump’s backside & solder the wires to the terminals.

<img width="68" height="91" alt="image" src="https://github.com/user-attachments/assets/23a19ff8-f377-4048-aedf-84698cb0d621" />

3. Glue 4 stud magnets into hexagonal holes along [humidity frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_frame.stl) backside.

<img width="107" height="101" alt="image" src="https://github.com/user-attachments/assets/bdad3470-6ef0-46aa-a4ac-800cdf199339" />

> **Note:**
>
> - Place one of the stud magnets down to use as a template to determine polarity.
> - Once determined, use an X to mark the template, see which side of the magnet connects to the second & mark the second stud with a dot, then glue the magnet into the insert with the dot facing you.

4. Line foam chord through [humidity frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_frame.stl)’s interior track.

<img width="105" height="88" alt="image" src="https://github.com/user-attachments/assets/a5ccd515-fd8d-4327-a3a8-f888f5a89361" />

5. Insert plastic cup into the [reservoir carrier](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_carrier.stl).

<img width="97" height="79" alt="image" src="https://github.com/user-attachments/assets/d5398082-a661-4984-be96-40d7693d8555" />

6. Insert the IR sensor through the right slot of the [reservoir lid](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_lid.stl) & secure it from underneath with the hand screw/nut.

<img width="153" height="91" alt="image" src="https://github.com/user-attachments/assets/d3be86de-1d48-4e43-95b6-d3c89e3017c1" />

> **Note:**
>
> - Keep wires on the left side of the insert.
> - The hand screw is screwed into the sensor already; unscrew it from the sensor & then screw it back in.

7. Put together atomizer using pieces in the bag, ensuring that the wire exits through the side of the top, cut the wick down to 50 mm & insert the water wick;
Insert the completed atomizer into the slot in the [reservoir lid](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_lid.stl) & secure the deflector, ensuring its facing away from the [humidity frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_frame.stl).

<img width="108" height="101" alt="image" src="https://github.com/user-attachments/assets/14639a5b-5ab2-444f-b150-1983364cb902" />

> **Note:**
>
> - Keep wires on the left side of the insert once installed.
> - VERY tight fit don’t be hesitant to use more force than you’d think.
> - The correct atomizer to use DOES NOT feature Chinese writing.
> - Ensure that the wick is inserted into the flat side in.
> - The atomizer itself should be inserted solder side up.

8. On the face of the [reservoir carrier](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_carrier.stl), secure the completed [reservoir lid](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_lid.stl) by using:
    - 1 square nut
    - 1 M3 x 0.5 x 8 mm button head screw

<img width="116" height="87" alt="image" src="https://github.com/user-attachments/assets/cba699a6-d4cc-425b-903b-a16c1dcfafdd" />

> **Note:**
>
> - Use the 2 mm driver head.

9. Run atomizer & sensor wires through the left side of the [reservoir lid](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/reservoir_lid.stl) & then run foam seal through the track around the entire cup module.

<img width="115" height="109" alt="image" src="https://github.com/user-attachments/assets/aa8750e0-fdf9-4ca4-9f63-68cc577acc3f" />

> **Note:**
>
> - Keep in mind that the foam seal will hold the wires.

10. Insert the entire reservoir module into the frame, cup-side in, & secure to the frame using:
    - 2 square nuts
    - 2 M3 x 0.5 x 8 mm button head screws

<img width="114" height="108" alt="image" src="https://github.com/user-attachments/assets/6d169486-6f2f-4399-a5bc-07afea4191b6" />

> **Note:**
>
> - Using small cutters, trim the very small stands on the top of the atomizer or else the module will not properly insert into the frame.

11. Take the [vacuum pump cradle](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/370_carrier_print_OvoEasy%20Door_carrier.stl) & lace rubber bands along the sides, then push the wire of the vacuum pump itself through the bottom & close.

<img width="62" height="90" alt="image" src="https://github.com/user-attachments/assets/6b6108a4-1908-4ad5-84f3-501a4def8f21" />
<img width="68" height="90" alt="image" src="https://github.com/user-attachments/assets/04b7c959-727e-44d3-8fe2-1cd749582eae" />

> **Note:**
>
> - Use 19-size rubber bands (3-1/2” x 1/16”).

12. Install the completed [vacuum pump cradle](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/370_carrier_print_OvoEasy%20Door_carrier.stl) & peristaltic pump into the bottom hole & secure using:
    - 4 M3 x 0.5 x 8 mm hexagon socket screws

<img width="153" height="115" alt="image" src="https://github.com/user-attachments/assets/6e2dbc7a-160e-48b9-ad22-84523e0da723" />

> **Note:**
>
> - The correct vacuum pump to use has two pins, one black membrane/ring, & runs at 12V.

13. Insert the [humidity frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_frame.stl) in top left portion of the [frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Frame/Frame.stl) & secure using:
    - 5 M3 x 0.5 x 8 mm hexagon socket head cap screws

<img width="153" height="114" alt="image" src="https://github.com/user-attachments/assets/903bf714-43ff-47d9-abe9-31c049554650" />

14. Glue 4 stud magnets with opposing polarity to the [humidity cover](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_cover.stl) into hexagonal holes along [humidity frame](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Humidity_Module/humidity_frame.stl) backside, & then attach the cover.

<img width="127" height="94" alt="image" src="https://github.com/user-attachments/assets/02c61d3c-b81c-4004-8945-c1f2d1149424" />

# Controller Module Assembly

## Bill of Materials
### Hardware

- **1** custom OvoEasy PCB board
- **1** screen insert
- **1** heating unit
- **10** M3 x 0.5 x 16 mm hexagon socket screws
- **5** M3 x 0.5 x 8 mm hexagon socket screw
- **4** 3 mm metal dowel rods
- **1** screw-block terminal
- **1** atomizer chip
- Foam chord

### Assembly Pieces

- **1** [front panel](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/front_panel.stl)
- **1** [back panel](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/back_panel.stl)
- **1** [encoder knob](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/encoder_knob.stl)
- **1** [I/O cover](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/main_cover.stl) (main_cover)
- **1** [USB cover](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/usb_cover.stl)

1. Place the [front panel](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/front_panel.stl) with its backside up,
remove the screen protector from the screen & place it into the middle insert with the pins at the top of the panel,
secure it into the panel using:
    - 4 M3 x 0.5 x 8 mm hexagon socket screws

<img width="65" height="50" alt="image" src="https://github.com/user-attachments/assets/9c64da0e-ed3d-4c64-acb7-043536ce0388" />
<img width="63" height="68" alt="image" src="https://github.com/user-attachments/assets/555090e4-c5b9-422c-908b-45df9da2095e" />
<img width="64" height="53" alt="image" src="https://github.com/user-attachments/assets/b66d50ab-7d5e-42e9-95b7-5276048bdc0c" />

2. Install the [encoder knob](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/encoder_knob.stl) onto the OvoEasy PCB board & then carefully align the screen pins into the OvoEasy PCB board.

<img width="108" height="86" alt="image" src="https://github.com/user-attachments/assets/d99375f1-0dbe-4fb0-bd95-6eca97f17c1f" />
<img width="109" height="102" alt="image" src="https://github.com/user-attachments/assets/f13e548a-0d51-4170-bb08-3af5a08537e5" />

> **Note:**
>
> - Ensure that the pins for the ethernet port are properly cut or else the back panel cannot be secured properly.

3. Install the [back panel](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/back_panel.stl) & secure it ONLY using the screw holes that are on the PCB itself using:
    - 5 M3 x 0.5 x 16 mm hexagon socket screws

<img width="109" height="109" alt="image" src="https://github.com/user-attachments/assets/e291c05e-ebfe-4489-b844-1a1875ec6bae" />

> **Note:**
>
> - To put it another way, do NOT screw into the screw holes on the perimeter/rim as those are used to attach the module to the frame later.

4. Secure the heater into the middle fixture, ensuring that the wires exit from the side of the module with the ethernet port, using:
    - 2 M3 x 0.5 x 16 mm hexagon socket screws

<img width="105" height="83" alt="image" src="https://github.com/user-attachments/assets/c9da773f-5b13-42ae-a17a-d5287b0424c1" />

5. On the backside, prepare a blue screw terminal block for the heater wires to be installed into, & once complete, insert it in the appropriate port on the OvoEasy PCB board.

> **Note:**
>
> - The left side of the block is for the fan wires, while the right side of the block is for the heating element.
> - Red is positive on the left, black is negative on the right.
> - Turn the screws to the left to open each terminal.

6. Run foam along the inner rim of the [back panel](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/back_panel.stl) & then install the module into the frame, securing it using:
    - 5 M3 x 0.5 x 16 mm hexagon socket screws

<img width="121" height="90" alt="image" src="https://github.com/user-attachments/assets/8b96a1c5-ba93-4c1c-9e4e-a4df4a54fba0" />

7. Take a prepared atomizer chip &, first, insert the appropriate wire from the main PCB board to the port on the atomizer chip, then line the pins up on the chip to the port on the main PCB board & install it.

> **Note:**
>
> - There are two ports for this on the main PCB board to ensure full compatibility between the atomizers that can be used.
> - By prepared, that means trimming a connector & soldering it to the chip. 

8. Install the peristaltic & vacuum pump wires into the appropriate green PCB terminal block terminals.

> **Note:**
>
> - Double check that the appropriate wires are being installed into the correct terminals.
> - The right side is for the peristaltic pump, labeled as “WATER”, while the left is for the vacuum pump, labeled as “VACUUM”.

9. Install the [I/O cover](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/main_cover.stl) on the right side of the module by inserting 2 3 mm metal dowel rods into the holes on either side, then place the cover onto them, which will act as a hinge.

10. Install the [USB cover](https://github.com/tanaes/OvoEasy_Assembly/blob/main/STLs/Controller_Module/usb_cover.stl) directly above by inserting 2 3 mm metal dowel rods into the holes on either side, & then place the cover onto them.