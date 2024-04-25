## General description
The Master Caution/Warning panel (MCP) is a small panel containing two indicators within a push-button switch. There are two of these, which are mirror-images of each other, located at the left and right ends of the glare shield. The upper indicator illuminates red, with the text "WARNING". The lower indicator illuminates yellow, with the text "CAUTION". Pushing the indicator actuates a momentary (non-latching) switch.
 
![master_caution_active_crop](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/da0b4cf2-ee8a-4d6a-883b-ed80a7eba6bc)

## Dimensions
From a photo of the panel we can see that the fascia is approximately 3" wide, and has a sloping top from a height of four Dzus units (4 x 3/8" = 1-1/2") on the inboard edge to three Dzus units (3 x 3/8" = 1-1/8") on the outboard edge. The aperture for the switch/indicator is approximately 1", and the button is approximately 13/16" (21mm).

![master_caution_dims_crop](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/3d433e8b-3862-4258-92ef-b4d2cb8d5cd3)

## Choice of components
It's fairly easy to fabricate almost any kind of part using 3D printing, laser cutting, and conventional techniques, however, it's often better to find an existing part and adapt it. In this case I evaluated a 33mm square arcade button, and decided it was ideal for this application. They are inexpensive, and easily available. They come apart so that a printed decal can be inserted behind the transparent cover, and they have a switch, a return spring, and a mounting nut.

![33mm_square_dims](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/185e280d-5d34-4217-b413-0b61453b6c82)
![IMG_20240425_172503~2](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/fc033b05-3315-4d5c-badc-0940c6ba0637)

The bezel is a lot larger than the original switch, but the actuator is a similar size. I couldn't design the panel until I had a sample of the switch, but I decided that that the bezel could be filed down until the switch assembly would fit into the available area of the panel.

Inside, I removed the existing LED and 3D printed a baffle for the front of the switch, and a holder for three red LEDs in the top half and three yellow LEDs in the bottom. I laser-etched a decal to go over the front of the baffle, and laser-cut two pieces of opal acrylic to diffuse the LED light. I also spray painted the transparent cover with a light coat of clear matt varnish.

The LEDs are wired in series, with a current-limiting resistor allowing them to be driven from 12V. The switch has an optional diode in series to allow it to work in a switch matrix.

## Drawing
I intended to laser cut the pieces from 1.6mm black acrylic and 3mm MDF and laminate everything together, so I made a DXF drawing in QCAD. Later I decided that it was probably easier to 3D print the entire assembly, so I imported the DXF file into OpenSCAD and extruded the various layers to the correct thickness to make a 3D model.

![mcp_dims](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/e9f7e778-bd36-41da-b49a-5dd18e0102d3)

Note that the hole in the fascia is slightly bigger than the hole in the panel. There is a square moulding on the back of the bezel which fits into the smaller hole, and the bezel itself is filed down until it's only a little bigger than the moulding on the back, thus the bezel fits inside the fascia, but doesn't fall through. The switch is also lifted up by an additional 1mm from the top surface of the panel by a lasercut shim, or as part of the 3D model, otherwise it is recessed too far into the fascia.

![mcp](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/73d2ca7a-c48f-4247-8b83-e25ee865b74f)

# Bill of Materials (BOM)
The BOM for this panel is fairly simple and can be found in [mcp_bom.md](../blob/master/mcp/mcp_bom.md). The source files for this project are included, together with finished files ready for printing/cutting.

# Assembly
Decide on the lasercut or 3D printed version, and acquire the parts for the panels.

## Lasercut version
There are four pieces to cut, but they are symmetrical, so to produce the left and right versions just flip the parts over. Glue the two layers of 1/8" (3mm) MDF together to make the fascia, then use two M3x6 self-tapping screws in the two inboard holes to attach the fascia to the panel. Install the 1mm spacer inside the fascia opening. The other two (outboard) holes will be used with M3x8 self-tapping screws for the perfboard bracket later.

## 3D printed version
The whole panel can be printed from a single STL file. Don't forget to mirror the pieces in the slicer for left and right versions. The two inboard holes in the back of the panel are not used.

## Prepare the switches
Position the two switches on the bench, with the switch terminals at the rear. Arrange the switches so that the terminals are pointing towards the centre. The left and right switch bezels are identical, but the switches themselves are mounted upside-down relative to each other so that the terminals point inboard. Mark the assembly just above the switch _left_ or _right_ and indicate the top of each one.
![IMG_20240425_174754~2](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/e26c3dcf-a282-4594-868b-705e72f5a2ef)

Disassemble each switch and insert the filing jig into the bezel. Mark the orientation of the jig with the top of the bezel if required. This allows the jig to be re-installed in the same position later if further filing is needed. Clamp the jig and bezel in a vice and file the edges of the bezel away until they are flush with the edge of the jig, without removing any material from the jig itself. Round the corners of each bezel and test fit it into its panel.
![IMG_20240425_195724~2](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/0d8480a2-5b54-473f-b619-b81c3aae2a82)
![IMG_20240425_195852~2](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/cb5a9448-4df8-462b-bb92-3a68672155de)

Test fit the switch retaining ring, which will overhang the edge of the switch panel. Mark the retaining ring and file away some of the edge at the bottom and the sloping top so that it will fit into the aperture in the glare shield panel later.

![IMG_20240425_200652~2](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/172275e0-9ba7-42ee-865a-b463377c09fd)

Mark the retaining rings _left_ and _right_. Spray the front face of the bezel with matt black paint. Spray the transparent switch cover lightly with clear matt varnish.

Remove the LED assembly from the switch holder. Remove the two metal prongs from the rear of the switch holder.
![IMG_20240425_174925~2](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/795fe22d-b566-42f7-85ac-686da1974c67)

## LEDs
Assemble the LED holder by inserting three red LEDs on the top side of the LED holder (marked with a recessed circle). Solder the LEDs in series and trim the leads. Insert about 15cm of thin wire through the holes in the centre of the LED holder and solder them to each end of the LED chain, noting the colour of wire for positive and negative. Repeat the process for the other side of the LED holder with yellow LEDs. Insert the LED holder into the bezel, routing the wires through the space where the metal prongs were.

## Switch front
Insert the laser-cut opal acrylic into the baffle. Insert the baffle into the switch shroud. Place the decal on top of the baffle and clip the switch cover in place. Install the switch to the rear of the bezel. Attach 4.8mm spade connectors to the switch terminals, or solder a piece of wire to them.

## Circuit board
The pieces for both left and right assemblies can be cut from either end of one 2x8cm perfboard. 
![IMG_20240426_100527~2](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/7bfc4767-7311-4a9a-a739-59e713a1e51c)

Assemble the perfboard with two resistors, a diode (optional, for switch matrix) and the four-pin and two-pin connector. These are identical for left and right panels, but are installed in an upside-down orientation relative to each other. Insert the perfboard into the perfboard mount, and use two scrap pieces of 3D printing filament to hold the perfboard in place. Solder the two wires for the red LEDs to the perfboard. Solder the two wires for the yellow LEDs to the perfboard. Solder the two wires for the switch to the perfboard.

Attach the perfboard mount to the back of the panel using M3x6 self-tapping screws. The panel is ready to be installed!
