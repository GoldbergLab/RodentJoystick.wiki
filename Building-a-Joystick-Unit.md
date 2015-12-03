# Construction of Joystick
* [Components](https://github.com/GoldbergLab/RodentJoystick/wiki/Building-a-Joystick-Unit#components)
* [Hall Sensor Base PCB](https://github.com/GoldbergLab/RodentJoystick/wiki/Building-a-Joystick-Unit#hall-sensor-base-pcb)
* [Joystick Touch Electrode and Post](https://github.com/GoldbergLab/RodentJoystick/wiki/Building-a-Joystick-Unit#joystick-touch-electrode-and-post)
* [Gimbal Chassis Assembly](https://github.com/GoldbergLab/RodentJoystick/wiki/Building-a-Joystick-Unit#gimbal-chassis-assembly)
* [Final Assembly](https://github.com/GoldbergLab/RodentJoystick/wiki/Building-a-Joystick-Unit#final-assembly)
* [Calibration](https://github.com/GoldbergLab/RodentJoystick/wiki/Building-a-Joystick-Unit#calibration)


## Components

## Hall Sensor Base PCB

## Joystick Touch Electrode and Post
Next, we need to make the shaft of the joystick and the post.

First, we need to cut the .072" hollow rod. Using a dremel with a blade bit, cut out a two-inch piece of the rod. Next, using the dremel with a drill bit, make a hole through one side of the rod about half an inch from its end. This will be used for the joystick shaft. The result should look like the image below.

[[images/plain_js_shaft.jpg]]

Next, cut a half-inch piece of the hollow rod. This will be used for the post.

Next, machine two touch sensing element using the schematic below. Use a 1/4" length of the .032" hollow rod and a 1/8" diameter ball for each.

Next, we have to attach leads to the touch sensing elements. To do this, take two PVC-coated wires, strip the ends, take one end of each wire, and twist them together. Next, clamp a touch sensing element in place, fill its axle with silver paint, cover the twisted-together Omnetics wires with silver paint, and feed the twisted-together wires into the axle. Let the silver paint dry. Next, take a small amount of epoxy and cover the silver paint with it. Let this dry as well. The result should look like the image below.

[[images/capacitive_ball.jpg]]

Now, test the connections. The exposed end of each wire should have an electrical connection with the ball. Use a DMM. If the connections are good, go ahead and cut off the stripped ends of the wires. We have to prepare another one of these touch sensing elements, as both the joystick shaft and the post require one, so repeat this process.

Now, we need to complete the joystick shaft and the post. Take one of the prepared touch sensing elements, feed its wires into the end of the two-inch .072" hollow rod furthest from the hole in its side, and then pull the wires through the hole using forceps. Cover the touch sensing element's axle with a generous amount of epoxy. The touch sensing element will be pulled into the end of the the hollow rod. Put some epoxy into this end, then pull the touch sensing element into the hollow rod. Make sure there is no electrical contact between the touch sensing element and the hollow rod. Wait for the epoxy to dry and verify this using a DMM. Once again, strip the ends of the wires. The result is shown below.

[[images/assembled_electrode.jpg]]

Now, take the other prepared touch sensing element, feed its wires into one end of the half-inch .072" hollow rod. Apply epoxy to the touch sensing element and the hollow rod, as above. Pull the touch sensing element into the hollow rod, make sure there is no electrical contact, and strip the ends of the Omnetics wires. The result is shown below.

[[images/assembled_post.jpg]]

## Gimbal Chassis Assembly
The gimbal assembly allows the joystick to be moved in both the x- and y-directions.

Start with the set of 3D-printed gimbal parts and the 3D-printed gimbal assembly baseplate, shown below. From top to bottom, these are: the gimbal assembly baseplate, the base, the x-gimbal, and the y-gimbal.

[[images/gimbal_assembly_parts.jpg]]

The smaller holes in the base and the y-gimbal need to be enlarged. Use a drill with a 1/8" bit to do this.

Next, we need to prepare the ball bearings. Cut four 3/16" lengths of the 1/8" stainless steel hollow rod. Sand the ends and taper them slightly so that they can be pushed into the holes in the ball bearings. Next, push each length of hollow rod into a ball bearing. You may need a hammer to do this. One result is shown below.

[[images/completed_bearing.jpg]]

Position the x-gimbal around the base. Push ball bearings in through two opposite holes in the x-gimbal such that their hollow rods fit into the drilled holes in the base. Use pliers to ensure that the ball bearings remain fixed in place. The x-gimbal should move smoothly. Next, position the y-gimbal around the x-gimbal, perpendicular to the base. Push ball bearings out through the remaining holes in the x-gimbal such that their hollow rods fit into the drilled holes in the y-gimbal. Use pliers to ensure that the ball bearings remain fixed in place. The y-gimbal should move smoothly. At this point, make sure there is no "give" between the three gimbal assembly parts. Apply a very small amount of super glue to the gap between the outsides of the hollow rods pushed through the drilled holes in the y-gimbal and the inside of those holes. Allow the glue to dry. The result should look like the image shown below.

[[images/completed_chassis.jpg]]

Use super glue to attach magnets to the two holes in the top and bottom of the y-gimbal. Apply some magnetic shielding to the inside of the bottom of the y-gimbal, above the magnet.

Next, the wired and populated Hall sensor base PCB must be added to the gimbal assembly. Guide the three wires coming from X1 through one of the holes in the base, through the hollow rod, and out. Guide the three wires coming from X2 through the other hole in the base, through the hollow rod, and out. Next, apply super glue to the raised lip of the center of the base and position the Hall sensor base PCB such that the Hall sensor is centered with the gimbal assembly. Push the PCB into the glue and let it dry.

Position the gimbal assembly base within the base of the joystick housing such that the ends of the "arms" of the gimbal assembly base reach the edges of the base of the joystick housing. Apply dots of super glue to the undersides of the "arms," press down the gimbal assembly base, and let the glue dry. Using another dot of super glue, attach the last magnet to the circular hole in the gimbal assembly base. Using two dots of super glue, stick the "feet" of the gimbal assembly into the square holes in the gimbal assembly base. Add two or three more magnets under the magnet at the top of the y-gimbal. This will help increase the SNR of the Hall sensor.

Now, we have completed the joystick shaft, the post, and the gimbal assembly. These three components are shown below.

[[images/completed_js_assembly.jpg]]


## Joystick PCB

## Wiring
Next, the various electronic components of the joystick have to be wired together. These components are the Hall sensor base PCB, the joystick shaft, the post, an IR beam sensor, an RJ45 female port for the pellet dispenser, and the joystick PCB. Several wiring diagrams are shown below.

The dark gray lettered "wires" represent PVC-coated wires. The colored numbered "wires" represent stranded wires.

Cut the PVC-coated wires coming from the Hall sensor base PCB 3.5" long. Cut the PVC-coated wires going to the post about 6" long. The PVC-coated wires should come out of the "bottom" of the joystick PCB. The stranded wires going to the IR beam sensor should be kept long, and the stranded wires going to the RJ45 port should be kept short. These wires should come out of the "top" of the joystick PCB.

[[images/ir_wire.png]]
[[images/js_wire.png]]
[[images/post_wire.png]]

## Final Assembly
The first thing to do is to test the joystick. Carefully connect the DB15 port on the joystick housing to the male end of a male-to-female VGA cable. Connect the other end of the cable to one of the ports of a finished routing board. Connect the routing board to an sbRIO running the contingency detection code. Check that the joystick's x, y, touch 1, touch 2, and nose poke indicators are behaving as they're supposed to. If everything works, we can continue with the final assembly of the joystick.

Push a housing screw up through one of the holes in a corner of the base of the joystick housing. Place a spacer around the screw and push it down against the surface of the base of the joystick housing. Repeat this with all 4 corners. Now, we need to drill holes in the top of the joystick housing so that we can physically attach the joystick PCB to it. [describe this better tomorrow]. Push a 6-32 screw out through each drilled hole and fasten it in place with a nut. Next, hold the top of the joystick housing so that the sides that you drilled are facing you. Push the 1/4"-20 screw out through the hole in the left side of the joystick housing. Fasten it in place with a nut.

Next, place the top of the joystick housing onto the base of the joystick housing. Tighten the screws in the base of the joystick housing. Now, place a spacer and a washer onto each of the small screws coming out of the top of the joystick housing. Position the joystick PCB such that the screws come out its holes. Fasten the board in place with a set of the 6-32 nuts.

Finally, use dental acrylic to affix the joystick umbrella around the joystick shaft. Position the umbrella just high enough so that the joystick maintains a full range of motion.

The joystick is complete.


https://sites.google.com/a/cornell.edu/goldberg-js/

# Calibration
Recommended to use calib_gui to make the process easier. See calib_gui's help button to get more information.

1. Ensure the joystick is perpendicular from all angles to the bottom of the box. This is to preserve a uniform range of motion.
2. Set the Radius Voltage to 1 and both centers to 0. 
3. Recording the X and Y positions when the joystick is completely free and untouched. Divide these by 100 to get the raw voltage offsets, and set the centers in LabVIEW to these recorded positions.
4. Move the joystick in a circle, and trigger the nosepoke to record data. Using calib_gui, select the appropriate portion of the data. calib_gui will automatically fit a circle and determine the position of the machined circle's center relative to the joystick. 
5. Adjust the joystick position using the micromanipulator.
6. Repeat steps 4-5 until the joystick is centered.
7. Once the joystick is centered, lock the micromanipulator to prevent further movement.

#sbRIO Setup
1. If sbRIO is not being recognized, connect to main router.
2. Run NI Network Browser (from IE) and wait until available.
3. Launch NI Max to configure sbRIO software if needed. Make sure to add Network Stream and Web Access packages in addition to the default NI software components.
4. Once software is added, you can connect to the computer.