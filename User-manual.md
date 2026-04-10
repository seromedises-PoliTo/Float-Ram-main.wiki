## 1.1 System Components and Hardware Overview
The Float-Ram is a manual press designed to produce stabilized compressed earth blocks (CEBs). The machine is designed to be cost-effective, easy to use, and easy to transport. It weighs around 240 kg, and it is shipped as a box of 800x900x1250 mm. It can achieve compression forces of about 80 kN by applying maximum 300 N of force on the handle thanks to the transmission ration achieved using the cam-follower transmission system. The machine produces Lego-type brick, called “Blocco Mattone”, from his inventor Prof. Roberto Mattone. The machine to produce “Blocco Mattone” was completely redesigned with the collaboration of Professors Quaglia, Franco and Ferraresi from the Politecnico di Torino, along with senior engineer Matteo Astegiano.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_CAD%26Prototype.png)

The main components of Float-Ram are:
* **Frame ** (CAD file: _Assembly_2nd_Frame.SLDASM_): base of the press machine, it is made of structural carpentry steel profiles and plates welded together. It has two wheels for easy transportation, attachments holes for the other subsystem and two rollers (red in the Figure) for the cam-transmissions for the expulsion and compression phases.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_Frame.png)

* **Lateral Foot** (CAD files: _LateralFoot.SLDPRT_ and _LateralFootAxis.SLDPRT_):  it is a lateral support designed to improve stability during the expulsion phase. It is made of structural carpentry steel profiles and plates welded together, and it has a swivel axis to reduce the encumbrance of the system while not in use or for shipping.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_LateralFoot.png)

* **Central Column** (CAD file: _Assembly_2nd_Shaft.SLDASM_):   this is the main kinematic pair of the machine, it is made of ground and chrome-plated special steel, the same material used for the shaft of the hydraulic cylinders for the heavy-duty machines. On this column, there are two sliding mechanical systems that move on bronze bushings protected by seals. In the upper part, there is a more complex system composed of an iron ring, a stainless-steel spring, and a bronze bushing. The sprin supports the weight of the mold’s lateral walls and makes it easier to insert the mold at the beginning of operations. The preload of the spring is adjusted during the assembly phase so that the mold pops inside the ceiling before compressing the material.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_Shaft.png)

* **Mould Assembly** (CAD file: _Assembly_2nd_FloatingMold.SLDASM_): it is composed by the four lateral mold plates and by the sliding cylindrical support that in mounted on the central column, constraining the motion of the floating mold. Bushings and gaskets are used to ensure low friction in the cylindrical pair. This element is a key element in the design of the machine. In fact, since the mold can float vertically, the compression of the earth inside the mold is almost (friction between the earth and the lateral mold plates has an influence) bi-directional even if only the bottom plate is moving.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_FloatingMold.png)

* **Cam-follower mechanism** (CAD file: _Assembly_2nd_CamFolowerMech.SLDASM_): this sub-assembly is the core of the human-powered system to provide the high forces needed to compress the material and extract the compressed brick from the mold. The operator uses the leaver as the only input element both to apply the input force (by lowering the lever when the cams are in contact with the rollers fixed to the frame) for compression and expulsion and to change from the expulsion configuration to the compression configuration by rotating this subassembly around the central column. Using a locking pin in the frame the lever can be blocked in the lowered configuration to be used as a handle to move the machine using the wheels. The bottom of the mold is attached to this subsystem through an adjustment mechanism to ensure the centering and the parallelism with respect to the ceiling of the mold that is fixed to the frame. Its position can be adjusted to center the ceiling with respect to the other mold parts. The lever can be folded when not used or for shipping.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_Lever%26Cams.png)

* **Dosing Tray** (CAD file: _Assembly_2nd_MeteringBox.SLDASM_): The dosing box has an adjustable floor, allowing you to determine the right quantity through a few attempts. The soil mixture is poured into the dosing box, filled to the top, and then quickly overturned into the mold.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_MeteringBox.png)

## 1.2 On-Site Setup and Preparation

Proper machine deployment is important to ensure correct functioning and ensure brick uniformity. When shipped the system is partially disassembled and folded as shown in the figure below.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/FloatRam_FoldedPrototype.png.jpg)

To set up the machine, the following steps should be followed:
1. **Dosing Tray**: Insert the pivot pin into the frame housing and secure it with the provided screw.
2. **Lever Extension:** Unfold the lever from its transport configuration and lock the joint using the designated bolt.
3. **Lateral Support**: Deploy the lateral support foot and secure it with the ring pin.
4. **Leveling and Stability**: The machine must rest horizontally on four points: the two main wheels, the lateral foot, and the frame main foot. Use wooden planks for leveling. It is important to notice that the wheels are designed for transport, not for absorbing the lateral forces generated during the expulsion of the brick. Therefore, it is important to make sure that the lateral foot is in contact with the ground during this operation and that the wheels are not loaded in this phase. 

## 1.3 About Blocco Mattone

The machine produces Lego-type brick, called “Blocco Mattone”, from his inventor Prof. Roberto Mattone. The block is made from raw earth and a small quantity of concrete which makes it more resistant to mechanical stress to harsh weather conditions and more long lasting. The brick overall dimensions are 140x280x95 mm. The block has two interlocks in the upper part and two hollows in the bottom part, and a male and female interlocks on the sides (about 1/3 of the width). These interconnecting geometries help position the blocks in a precise manner, making it easier to build walls, corners, pillars, and other elements of a building. To construct a building with these blocks, a dedicated project is required. The building dimensions must be calculated so that they are multiples of the block size. More information can be found in the document “LibrettoBloccoMattone.pdf”.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/BloccoMattone.png)

The “Blocco Mattone” was originally designed by Professor Roberto Mattone, a professor of architecture at the Politecnico di Torino, who passed away prematurely. Professor Gloria Pazero, his wife, decided to continue the development of the block. She has carried out this project mainly in developing countries, where the “Blocco Mattone” represents an easy and affordable construction method. Moreover, its use helps reduce the environmental impact of construction by avoiding deforestation associated with traditional brick production.

To produce these blocks, perfectly dry soil is required. The soil must be sieved to remove organic material, roots, stones, gravel, and similar impurities. A small amount of cement, typically between 6% and 12%, is mixed with the earth. Water is then added gradually until the mixture reaches the optimal consistency. The mixture is then compressed using a machine.

## 1.4 Brick Production Procedure

Maximum efficiency is achieved through a 5-person "assembly line" logic. Three team members prepare the mixture while two operate the press; this ensures a continuous workflow. The brick procedure follows five main steps:

1. **Filling**: While in the ejection configuration, fill in the dosing tray and rotate the dosing tray rapidly to dump the mixture into the mold.
2. **Manual Leveling**: Use your hands to compact the mixture firmly into the four corners of the mold. Level the top surface to ensure even pressure distribution.
3. **Compression**: Rotate the lever around the central column to move from the ejection configuration to the compression configuration. Make sure that the compression cam is properly in contact with the compression roller fixed to the frame. Then, lower the lever to its full stroke. During this operation the operator should not apply more than 300 N to the end of the lever (300 N is the force needed to lift a 30 kg weight). A critical aspect is the correct amount of soil used for each block. If too little soil is used, the lever will move too easily (forces lower than 100 N), and the block will not be properly compressed, even though it may have the correct height. Such a block is unusable and must be discarded. If too much soil is used, it will be very difficult to push the lever arm down. Forcing it by applying excessive effort can damage the machine. In such cases, it is better to stop, eject the block, and discard it. To get a sense of this force, you can practice by pushing on a weighing scale.
4. **Ejection**: Raise the lever and rotate back to the starting position, the ejection configuration. Make sure that the expulsion cam is properly in contact with the roller fixed to the frame. Then, lower the lever fully to extract the brick.
5. **Handling**: Lift the brick by the base. CEBs are fragile before curing; avoid any contact with the edges to prevent crumbling.

These steps are also explained in the video tutorial by Studio Ing. Matteo Astegiano called [
Manual press for brick block in raw earth called "Blocco Mattone"](https://youtu.be/PKB869OW57I?si=gBgsj77_w9EqLJOu). The video is available in [English](https://youtu.be/PKB869OW57I?si=gBgsj77_w9EqLJOu), [Italian](https://www.youtube.com/watch?v=wzzpoHCKiiE) and [French](https://www.youtube.com/watch?v=JhLaGt29zfQ). 

Half blocks are often required, so the machine includes two brackets. One bracket is used to create a female half block by placing it in the mold before filling it with the mixture. The portion inside the bracket will be removed, leaving the desired shape. The other bracket is used similarly to create a male half block.

## 1.5 Soil Selection and Field Testing

Engineering-grade bricks require specific soil properties. Perform these 12 field tests on-site:

1. Visual: Identify sand vs. fine particles (>0.08mm).
2. Smell: Must be free of organic/decaying matter.
3. Touch: Rub soil between fingers. Sand feels rough; silt feels smooth but not sticky; clay feels greasy and plastic.
4. Color: Evaluate only on dry soil. Grey = calcium carbonates; Yellow/Ochre = iron hydrates; Red/Dark Brown = iron oxides.
5. Hand Wash: Clay leaves a "soapy" film that is difficult to wash off.
6. Shine: A knife-cut through a damp soil ball will appear shiny if clay content is high.
7. Sedimentation: Layering in a 24-hour water jar test (Sand/Limo/Argilla).
8. Dry Strength: High-clay tablets are difficult to break between fingers when dry.
9. Consistency: Roll a 2-3cm ball; if it cannot form a cylinder, clay is absent.
10. Cohesion: Form a 12mm diameter ribbon and slide it off your palm.
> * Length >20cm: Excess clay.
> * Length 5–20cm: Ideal for adobe/CEB.
> * Length <5cm: Insufficient clay.
11. Ball Test (Humidity): Drop a 5cm ball from 1.10m.
> * Ideal: Breaks into 4–5 large pieces.
> * Too Wet: Stays compact or flattens.
> * Too Dry: Crumbles into fine dust.
12. Shrinkage: Measure linear contraction in a wooden test mould.

## 1.6 Mixture Ratios and Stabilization

The amount of sand to add to the soil depends on the percentage of sand naturally present in the soil.  The sand content should normally reach 50% of the total. The cement content by weight should normally be between 6% and 10%. Lower percentages result in less durable bricks, suitable for buildings of limited height, whereas a higher amount of cement produces very durable bricks, even in harsh weather conditions. The weight of a brick is approximately 6.5–7 kg.
The amount of cement to be added is calculated before beginning to prepare the mixture, but it can also be verified afterward based on the number of bricks produced with a 50-kg bag of cement.

| Number of bricks obtained with a 50 kg bag of cement | Cement   Percentage (%) |
| --- | --- |
| 50 | 15.4 |
| 60 | 12.8 |
| 70 | 11.0 |
| 80 | 9.6 |
| 90 | 8.5 |
| 100 | 7.7 |
| 110 | 7.0 |
| 120 | 6.4 |
| 130 | 5.9 |

## 1.7 Curing and Post-Production Treatment

* Day 1: Rest bricks on a perfectly flat surface. Water lightly 1–2 times. Protect from direct sun and wind.
* Day 2–7: Stack in 2–3 rows. Keep bricks constantly moist through regular spraying.
* Maturation: Full structural strength is reached at 28 days. Bricks may be used for non-load-bearing applications after 15–21 days if necessary.

## 1.8 Safety and Preventative Maintenance

**Safety disclaimer:** The machine is designed to prevent the operators from experiencing dangerous situations during critical phases such as the compression of the brick. In fact, the floating mold is designed with tight clearance to prevent anyone from being caught within the mold and the ceiling of the mold. Moreover, the operator must use both hands on the lever, far away from the mold itself. Nevertheless, the machine has moving parts therefore it must be used with caution. 

**Operational Force Limits:**
****Upper Limit: Lever force must never exceed 300 N. This input generates 80kN of compression force. Exceeding this will cause permanent structural deformation of the cams or the frame. If the stroke is too hard, abort the brick and reduce the fill volume.
* Lower Limit: If the stroke completes with less than 100 N, the brick will lack the density required for structural use. Abort the brick and increase the fill volume.

**Maintenance Protocols:**
Maintenance is minimal. The machine should be kept clean, especially at the end of each working day. Important parts like the column and areas where soil may accumulate should be cleaned carefully. The internal part of the mold should be brushed and lightly oiled. Any type of oil, including waste oil, is suitable. 

If any residue remains stuck in the mold, it must be removed before producing the next block. Other components such as bushings, rollers, bearings, and cams require no maintenance.

## 1.9 Testing the bricks on site

To ensure the quality of the bricks produced, it is recommended to subject a few bricks from each batch to a breaking strength test using the machine provided. A portable device can be used to test the strength of the blocks after they have hardened for 15 to 20 days. This is the time needed for the cement to fully set. Each day, newly produced blocks can be marked with the production date and batch number.

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/TestingApparatus.png)

After the hardening period, the blocks can be tested. The test measures bending resistance, which can be used to estimate compressive strength through empirical formulas.

To perform the test, the block is placed upside down between supports, and force is applied at the center. The device must be properly adjusted so that the force is applied evenly. A dynamometer is used to measure the force, which is multiplied by ten due to the lever system.

The force is increased until the block breaks, and the maximum value is recorded. Good values range from 10 to 12 kg or higher. Very strong blocks may reach 25 kg without breaking. In that case, testing should stop to avoid damaging the equipment.

At the moment of failure, check the load value $P$ on the dynamometer and refer to the following table. $F$ indicates the breaking force applied to the brick in Newtons; $σ_C$ is the compressive strength; $H_0$ is the height of the wall that can be built, taking into account a safety factor ($SF$) of 8 .


| Dynamometer force reading $P$, N | Force applied to the brick $F$, N | Compressive strength $σ_C$, MPa | Maximum wall height ($SF = 8$) $H_0$, m |
| --- | -- | -- | -- |
| 0 | 160 | 0,27 | 2,0 |
| 1 | 258 | 0,44 | 3,2 |
| 2 | 356 | 0,61 | 4,5 |
| 3 | 454 | 0,78 | 5,7 |
| 4 | 552 | 0,94 | 6,9 |
| 5 | 650 | 1,11 | 8,2 |
| 6 | 748 | 1,28 | 9,4 |
| 7 | 846 | 1,45 | 10,6 |
| 8 | 944 | 1,61 | 11,9 |
| 9 | 1042 | 1,78 | 13,1 |
| 10 | 1140 | 1,95 | 14,3 |
| 11 | 1238 | 2,12 | 15,6 |
| 12 | 1336 | 2,28 | 16,8 |
| 13 | 1434 | 2,45 | 18,0 |
| 14 | 1532 | 2,62 | 19,3 |
| 15 | 1630 | 2,79 | 20,5 |
| 16 | 1728 | 2,95 | 21,7 |
| 17 | 1826 | 3,12 | 23,0 |
| 18 | 1924 | 3,29 | 24,2 |
| 19 | 2022 | 3,46 | 25,4 |
| 20 | 2120 | 3,62 | 26,6 |
| 21 | 2218 | 3,79 | 27,9 |
| 22 | 2316 | 3,96 | 29,1 |
| 23 | 2414 | 4,13 | 30,3 |
| 24 | 2512 | 4,29 | 31,6 |
| 25 | 2610 | 4,46 | 32,8 |

![](https://github.com/seromedises-PoliTo/Float-Ram-main/blob/main/Wiki_images/TestingApparatus_CAD.png)
