Article written by Eduard Wagener
29th of November 2025

A week ago a friend of mine broke the frame of their glasses. Having seen some methods on how to model exotic geometries in CAD I decided to 3D print them a temporary frame until they get a proper replacement. Thus this project was a delicate balance of precision and speed.

# Design Process

My first step was to model the lens, which would allow me to make a "perfect" fit for it in the frame. For this I took a reference picture of the lens with a ruler. The ruler allowed me to scale the picture appropriately.<br>
Once I had a properly scaled picture of the lens I could trace it with the Polyline tool and extrude it to have a rough model of the lens I cut cut out of the frame

<img src="https://edwasa.github.io/Articles/004_Glasses/Media/Picture-CAD-02.png" class="centered-img" style="max-width: 350px">

To model the frame I fist did one half and mirrored it all afterwards. On this half I had to include half of the bridge, an attachment for the temple and a cutout for the lens.<br>
The main geometry of the frame was made by scaling the model of the sense by 10%, that way it would follow the shape of the lens  and have a uniform thickness throughout. <br>
The bridge consists of a simple circle arc wit a 5mm diameter, matching the dimensions of my current glasses.<br>
The temple is attached to the frame by what I call the Taco, this is a "C" shaped slot with holes on the sides. When inserting a piece with a hole inside the taco, you can thread a screw between the 3 layers (2 of the taco and one of the inside). This thread will secure the additional piece inside the taco allowing for the piece to turn freely but for the screw to not twits awkwardly.

<img src="https://edwasa.github.io/Articles/004_Glasses/Media/half_frame_CAD.png" class="centered-img" style="max-width: 350px">
<img src="https://edwasa.github.io/Articles/004_Glasses/Media/taco.png" class="centered-img" style="max-width: 350px">

As mentioned above once I had finished modeling the first half of the frame I could make a mirror copy of it and fuse them at the bridge.

<img src="https://edwasa.github.io/Articles/004_Glasses/Media/Frame_CAD.png" class="centered-img" style="max-width: 350px">

The temple is a simple recreation of the existing temples. For this a picture was not needed since it is simple enough. i did take car of tapering the edges to avoid sharp corners resting on the face when in use.<br>
Ideally the temple should be printed flat to reduce both print times and increase accuracy. But due to my choice of attachment method this would lead to a weak joint that would break along the print layers. Thus I had to print it vertically.<br>
The current design does not hug the face as regular glasses due, but when printed in PLA it can be shaped with heat to the users head.

<img src="https://edwasa.github.io/Articles/004_Glasses/Media/patilla_CAD.png" class="centered-img" style="max-width: 350px">

Assembly was very simple, the temples are attached with M2 screws at the taco slot and the lenses are pressure fit.

# Improvements

This project has made me appreciate the amount of R&D that goes into making the geometry of glasses as comfortable as possible. This was supposed to be a temporary solution and thus getting a working prototype as soon as possible was of great importance. Would I design a permanent solution I would take more care when modeling the nose bridge and temples. Although if printed in PLA the temples are easy to adjust with heat.

<img src="https://edwasa.github.io/Articles/004_Glasses/Media/Cover02.jpg" class="centered-img" style="max-width: 350px">