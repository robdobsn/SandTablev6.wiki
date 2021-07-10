# Main Mechanical Section
![Sand Table Version 6 Mechanical Section](https://github.com/robdobsn/SandTablev6/blob/main/SandbotV6.PNG?raw=true)

# Assembly - Elbow Joint
Assembly begins with the lower arm. Place the upper arm through the hole in the lower arm:

![Sand Table Arms Combined](https://github.com/robdobsn/SandTablev6/blob/main/combinedarms.jpg)

Then, add the elbow cog and the lower arm bracket to the elbow joint:

<img src="https://github.com/robdobsn/SandTablev6/blob/main/elbowpulley.jpg" alt="Sand Table Elbow Cog" height="250"/>
<img src="https://github.com/robdobsn/SandTablev6/blob/main/lowerarmbracket.jpg" alt="Sand Table Lower Arm Bracket" height="250"/>

A 5mm spacer will probably be required between the elbow cog and the lower arm bracket, so the cog doesn't fall down and touch the bracket which could cause issues with the belt movement later on.

15x21x4mm bearings should be placed in spaces in the top of the lower arm, and the bottom of the upper arm bracket. Secure the lower arm bracket to the lower arm using 2x 25mm M3 bolts, and secure with nuts.

Add the upper arm locking piece to secure the upper arm mechanism in place. To do this I used an M1.8 25mm cap head bolt and M1.8 nut. Thread-lock shouldn’t be needed and it is best to leave loose for now in any case as adjustment may be necessary.

Make sure that the locking piece causes the bearings to be squeezed together somewhat. If this isn’t the case it may be necessary to add some packing to the locking piece to ensure that the whole elbow joint is reasonably tight and that the arms can move freely but without any side-to-side sloppiness in the joint.

The finished elbow joint should look like this:
![Sand Table Elbow Mechanism](https://github.com/robdobsn/SandTablev6/blob/main/upperarmmechanism-edited2.jpg)

# Assembly - Shoulder Joint
First, add the large shoulder cog:
[pic]

The shoulder cog should have both a bearing AND a magnet fitted into the bottom. The magnet should fit into a small rectangular gap in the inside of the cog. It is designed to be pushed in from the inside, and it should not drop out of the bottom of the cog when it is flipped upside down.

The magnets used are 5x5x1.2mm Neodymium magnets, which can be purchased [here](https://www.first4magnets.com/rectangular-c35/5-x-5-x-1-2mm-thick-n50-neodymium-magnet-0-4kg-pull-gold-plated-p3560#ps_0_3666|ps_1_2232) from first4magnets.com. The magnet strength is calibrated with the sensors on the sensor boards, so if you use a different magnet strength you may also have to replace the magnetic sensors with ones that have a different sensitivity.

Once the shoulder cog is added, I would suggest putting on the 320mm belt. It should sit on the elbow cog and the top of the shoulder cog, with each side running inside the arms of the lower arm bracket:
<img src="https://github.com/robdobsn/SandTablev6/blob/main/elbowjointbelt.jpg" alt="Sand Table Elbow Joint with Belt" height="500"/>

Below the cog, add the thin pulley spacer. This is to stop the long pulley and the one attached to the motor from conflicting with each other.
Finally, add one of the smaller 158mm belts to the bottom of the shoulder cog.

The completed mechanism should look like this:
![Sand Table Full Mechanism](https://github.com/robdobsn/SandTablev6/blob/main/fullmechanism.jpg)

# Attaching the Motors to the Frame
The frame of the robot is created using 5mm acrylic. Bolt the two smaller pieces to each of the two larger ones as shown below:
![Sand Table Frame](https://github.com/robdobsn/SandTablev6/blob/main/SandTableFrame.PNG)
The T-shaped magnetic sensor board, shown by the red shape, should also be attached on the same side as the smaller frame piece. Ensure that the magnetic sensor on the back of the board fits through the square hole in the large board, otherwise the sandbot may not sense its position effectively. Note that both all the frame sections are identical, so it doesn't matter which side you attach the smaller piece to - but when assembling both the smaller pieces should be on the inside of the mechanism.

Each of the larger pieces needs to have the mounting holes countersunk initially, and then I used 12mm M3 bolts to fix them together. Some thread-lock might be used on these nuts if the construction is to be permanent.

The frame pieces can be 3D-printed but they need to be quite structurally strong to hold the motors so I would suggest getting them laser-cut if you can. Both .dxf files for laser cutting and 3D-printing files are available.
[2d pic of frame]

The motors should be attached to the frame with one facing upwards and one facing down. In order to attach them, I took 2 of the bolts out of each motor housing and replaced them with longer ones, that fit through the motor, motor spacing, and both acrylic pieces. I found that 60mm M3 bolts worked best for this. 
[pics of bolt fastenings]

The motor spacings should be placed on top of the motors so that they are both the same height when attached to the frame:
![Sand Table Frame with Motors](https://github.com/robdobsn/SandTablev6/blob/main/SandTableFrameMotors.PNG)
![Sand Table Motors with Full Frame](https://github.com/robdobsn/SandTablev6/blob/main/SandTableMotorsFullFrame.PNG)

The frame should be attached so that both the magnetic sensors are on the same side.

# Attaching Frame and Arm
To attach the frame and arm sections together, pass the long rod of the lower arm through the centre hole of the frame:
![Sand Table Frame with Arms Attached](https://github.com/robdobsn/SandTablev6/blob/main/SandTableFrameWithArms.PNG)

Then, fix the two sections together by first adding the lower drive pulley, and then the lower locking piece:
![Sand Table Frame with Arms Fixed](https://github.com/robdobsn/SandTablev6/blob/main/SandTableFrameWithArmsFixed-Edited.png)
Both pieces have ridged interior holes to slot into the ridges on the bottom section of the lower arm. The holes on the locking piece should fit with the hole through the lower arm, and a bolt (M2, 25mm) should be put through this to secure the parts.

# Fixing Mechanical Section to the Base
[pic]
The base that I've designed for the table is just a laser-cut square piece of acrylic, with holes for attaching the mechanical section, the main board and the stands for supporting the sand platform. If you don't have access to a laser cutter, you could use any material for the base, as long as the mechanical section is fixed strongly to the centre and won't shift around, and the sand section is supported enough that the ball bearing can move accurately on top.

To support the sand compartment, I've used four hollow rods that I've tapped the inside of so that they can be fixed securely with bolts. This approach is very strong but a lot of effort, and other supports would probably work just as well such as lengths of threaded rod, or even just laser-cut supports fixed into the base. The supports need to be distanced so that the mechanical arm can move in a full circle at its full extension without hitting anything.

The height of the supports also needs to be calcukated to allow the magnet on top of the robot arm to pull the ball bearing on top of the sand compartment enough to drag it through the sand and make a pattern. To do this I made the supports 120mm high, and then added spacers to the bottom of the mechanical section to position the top of the magnet at 119mm high. This took about 25mm of spacing below the mechanical section:
[pic]

# Building Sand Compartment

# Adding Top Cover and Side Cover (optional)

