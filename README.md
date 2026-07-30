# Frontier SP3000 MFC10AY carrier mask encoding flex cable
![KiCad view](assets/cable-blueprint.png)
![cable as made by JLCPCB](assets/actual-cable.jpg)

upper: KiCad PCB layout, bottom: actual flex cable (flipped) manufactured by JLCPCB in 2026

## What this fixes
If your MFC10AY manual carrier is incorrectly detecting masks, it's likely the flex cable that transmits the state of the 5 encoding pins to the scanner is broken.

This project is a reverse-engineered copy of the OEM flex cable. (Fuji doesn't seem to provide a part number for this cable)

## How to order (with specifics for using JLCPCB)
You can use the KiCad project files to export gerber files for your PCB manufacturer of choice.

I used JLCPCB with the gerber files [here](gerbers/frontier-mfc10ay-mask-encoding-flex-cable-1.1-gerbers.zip), with the following configuration details during the order screen:
![](assets/order-screen-1.png)
![](assets/order-screen-2.png)
![](assets/order-screen-3.png)

The most important details are here:
```
Base Material: Flex
Substrate Type: 50μm dielectric thickness
Coverlay Thickness: PI:25um/AD:25um
Gold Fingers: Yes
Gold Fingers thickness: 0.3mm
Stiffener: Polyimide
Polyimide Thickness: 0.25mm
PCB Remark: Stiffener layer is on the F.Adhesive layer.
```

JLCPCB unfortunately will charge an extra fee for the stiffener layer, since the design is not from their EasyEDA software.

## How to install the new cable
We won't provide the full SP3000 service manual here, but these are the relevant pages for the cable:
![](assets/manual-1.png)
![](assets/manual-2.png)
![](assets/manual-3.png)
