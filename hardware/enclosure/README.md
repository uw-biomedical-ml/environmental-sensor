# Hardware / Enclosure

This directory contains the design files needed to order the acrylic panels for the sensor enclosure and to 3D-print the component tray.

### 1. Component tray versions (*.stl)

* v1 - original design used by the research project
* v2 - next generation tray to resolve fragility of the SEN55 guides

### 2. Acrylic enclosure (*.dxf)

All 6 *.dxf original files for the enclosure used by the research project.

* "front" -- refers to the side with the cutouts for power, most often in the back of the images we've provided
* "back" -- refers to the side dominated by horizontal vents and connection tabs along the full top edge, most often in the front of the images we've provided
* "sen55" -- the side with the design-guide-compliant openings for the SEN55 input and output ports
* "anti-sen55" -- the side opposite the SEN55
* "bot" -- the bottom
* "top" -- the top L-shaped panel with the cut-out for the touchscreen display
  
Caution: we may swap the front/back naming to align with drawings and photographs in updated versions of this documentation.

### Material & Fabrication Notes
* **Acrylic panels (`*.dxf`):** Laser-cut from **0.118" (3 mm) clear PMMA acrylic** (used in the optical attenuation testing reported in the paper's Supplement S7).
* **Component trays (`*.stl`):** 3D-printed in **PLA or PETG**.
* **Fabrication:** Any laser-cutting service that supports 0.118" clear acrylic and `.dxf` files can be used. While we do not endorse any specific vendor, we used [SendCutSend](https://sendcutsend.com) for small-batch orders that met our specifications. For the PLA/PETG trays, we used [Craftcloud](https://craftcloud3d.com/).
