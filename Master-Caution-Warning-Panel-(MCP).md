## General description
The Master Caution/Warning panel (MCP) is a small panel containing two indicators within a push-button switch. There are two of these, which are mirror-images of each other, located at the left and right ends of the glare shield. The upper indicator illuminates red, with the text "WARNING". The lower indicator illuminates yellow, with the text "CAUTION". Pushing the indicator actuates a momentary (non-latching) switch.
 
![master_caution_active_crop](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/da0b4cf2-ee8a-4d6a-883b-ed80a7eba6bc)

## Dimensions
From a photo of the panel I we can see that the fascia is approximately 3" wide, and has a sloping top from a height of four Dzus units (4 x 3/8" = 1-1/2") on the inboard edge to three Dzus units (3 x 3/8" = 1-1/8") on the outboard edge. The aperture for the switch/indicator is approximately 1", and the button is approximately 13/16" (21mm).

![master_caution_dims_crop](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/3d433e8b-3862-4258-92ef-b4d2cb8d5cd3)

## Choice of components
It's fairly easy to fabricate almost any kind of part using 3D printing, laser cutting, and conventional techniques, however, it's often better to find an existing part and adapt it. In this case I evaluated a 33mm square arcade button, and decided it was ideal for this application. They are inexpensive, and easily available. They come apart so that a printed decal can be inserted behind the transparent cover, and they have a switch, a return spring, and a mounting nut.

![33mm_square_dims](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/185e280d-5d34-4217-b413-0b61453b6c82)

The bezel is a lot larger than the original switch, but the actuator is a similar size. I couldn't design the panel until I had a sample of the switch, but I decided that that the bezel could be filed down until the switch assembly would fit into the available area of the panel.

Inside, I removed the existing LED and 3D printed a baffle for the front of the switch, and a holder for three red LEDs in the top half and three yellow LEDs in the bottom. I laser-etched a decal to go over the front of the baffle, and laser-cut two pieces of opal acrylic to diffuse the LED light. I also spray painted the transparent cover with a light coat of clear matt varnish.

The LEDs are wired in series, with a current-limiting resistor allowing them to be driven from 12V. The switch has an optional diode in series to allow it to work in a switch matrix.

## Drawing
I intended to laser cut the pieces from 1.6mm black acrylic and 3mm MDF and laminate everything together, so I made a DXF drawing in QCAD. Later I decided that it was probably easier to 3D print the entire assembly, so I imported the DXF file into OpenSCAD and extruded the various layers to the correct thickness to make a 3D model.

![mcp_dims](https://github.com/andrewerrington/challenger_300_glareshield/assets/3054284/e9f7e778-bd36-41da-b49a-5dd18e0102d3)

