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


