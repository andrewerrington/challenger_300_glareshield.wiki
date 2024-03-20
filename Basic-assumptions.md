## Dimensions
To design these parts I had some help from an actual Challenger 300 pilot. He was able to give me some photos from the cockpit with a tape measure alongside, together with a description of how the various controls worked. I also observed the behaviour of the controls in DDen's Challenger 300 model in X-Plane 11.

The assumptions I made about the general dimensions and construction of the panels are based on this document by Hessel Oosten: http://mycockpit.org/tutorials/Panelbuildingfocussedondimensions.pdf. I also read the descriptions in the Challenger 300 manual here: https://www.smartcockpit.com/docs/Bombardier_Challenger_Global_00-Airplane_General.pdf. Other sections of the manual can be found on that site too.

My designs are based on a nominal 1.6mm (1/16") support panel, with a 6mm (1/4") fascia. The Master Warning/Caution panel (MCP) could be made from a laminated block of MDF, but instead I chose to 3D print the whole thing. The Flight Guidance Panel (FGP) and Display Control Panel (DCP) are assembled from a lasercut support panel and a 3D-printed fascia.

In general, aircraft panels are designed using Imperial units (as noted in Hessel Oosten's document). Given a photo it is reasonable to assume that scaling the elements of the panel should result in a round number of "comfortable" units such as 1/8" or 1/16". It is also reasonable to scale horizontal elements using the Dzus fastener size of 3/8", which are usually aligned vertically. For the CAD models and drawings everything is converted to metric using the conversion factor 1" = 25.4mm.

## Connections
Connecting the buttons to the simulator is left as an exercise for the reader, as there are several methods to choose from. However, a design using an Arduino and matrix scanning technique is included for reference. By carefully choosing the matrix layout the two DCP panels can be identical, and connected to the FGP to the right or left.