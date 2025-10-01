# How to setup a custom boot animation for eventhorizon
> [!NOTE]
>
> This is not supported on all versions of HorizonOS that is vulnerable to the exploit.
>
>The theory is that builds prior to 50473320084200510 cannot support custom boot animations. (I haven't checked thoroughly)
>
> If you wish to check if your headset does support custom animations, simply run this command:
> ```shell
> [ -e "/system_ext/etc/bootanim/meta-horizonos.glb" ] && echo "True! :D" || echo "False.. :("
> ```

> [!WARNING]
> 
> This is under the assumption you have reasonable, basic experience with Blender or your favourite animating tool of choice, as long as it supports **Shape Keys** (Not to be mistaken with normal animation key frames) and can export to glb (Required for the custom boot animation).
---
Apparently, rather than using a well developed library, it seems like the engineers at Meta has decided to make their own setup with multiple revisions and several fallback mechanics found in the binary. But for all intents and purposes, we will focus on the glb which the more recent versions of HorizonOS uses.

We are still researching on a way to fix the older version of the binary for custom animations, it is not as simple as grabbing the newer binary and putting it in an older headset (and vice versa, we tried.)

Why is this an issue?

As far as I know based on my testing, only one object may animate at any given moment (it seems like the highest object in the hierarchy takes priority?), and only one key frame for said object can be used otherwise it rubberbands back and forth between every keyframe, even if it looks fine on any other glb application.

If there is a fix for this, feel free to share in the Discord server and we can update this wiki page.

---
### Step 1. Preparation
I will be using Blender to demonstrate how to make your logo, it should be relatively similar to your own tools.

Start by a new scene and deleting the cube, camera and the sun (we don't need them) and import/create any object(s) of your choice.
The headset camera POV will be at 0,0,0 facing relatively towards the Z axis as shown in the screenshot below.

Move the object at least 6-10m forwards away from the camera, and move it above or below the grid floor depending on where you want it to appear.
Try to ensure the object you wish to animate is on the top of the hierarchy to the right. I'm not sure if that's important but it seems to be the case since objects below the top would not animate.

If you are importing/creating **text objects**, remember to press `Object` > `Convert` > `Mesh`, make sure you're happy with the results, it's irreversible later on.
<img width="100%" alt="blender_1" style="height:auto;" src="https://github.com/user-attachments/assets/3ca226f1-8e02-4152-9d9b-66dcaa219264" />

---
### Step 2. Animating the object with your singular shape key.
Open your objects `Object Data Properties` menu and create a `Basis` and `Key 1` under `Shape Keys`, this will allow you to (to some degree) animate your object.

<img width="50%" alt="Blender_2" style="height:auto;" src="https://github.com/user-attachments/assets/58b743b1-c965-4602-84f5-a746fc8d6614" />

The basis will act like the base on where your object starts moving, be sure to move your object to it's starting position first.

With the object still selected, press the `Tab` key to edit the model and move/rotate it to it's new position, and then press `Tab` again once you're happy with the new position.

---
### Step 3. Putting it to motion.
Press the autokeying button and set the end to 250, this is overkill but plentiful[^1].

[^1]: This is optional, If you wish to make your animation a short loop, you can decrease this number to fit your animation.
<img width="100%" alt="blender_3" style="height:auto;" src="https://github.com/user-attachments/assets/e9d791a8-952a-445a-ab88-90f904d5699a" />

Press the small white dot next to value, this will initialize the autokeying

<img width="50%" alt="blender_4" style="height:auto;" src="https://github.com/user-attachments/assets/85bff859-9938-484b-96f3-9c75360bb42c" />

Move the animation frame (i.e frame 40) and then move the value slider to the desired position/rotation, be careful, it seems to run at high frame rates so you don't want to go by frame-by-frame, go in 20-40 frame increments for small adjustments.
<img width="100%" alt="blender_5" style="height:auto;" src="https://github.com/user-attachments/assets/1250ef49-186b-4a92-84d6-8cbb6e211fd3" />

### Step 4. Exporting and testing.
Simply go to `File` > `Export` > `glTF 2.0`, save it as a glf (file name doesn't matter, as long as it's easy to enter)
Send it to your headset via
```shell
adb push filenamehere.glb /data/local/tmp
```
Enter your headset's rooted shell (you know how to do this, right?)

And use the following command:
```shell
vr_bootanimation -d -m /data/local/tmp/filenamehere.glb
```
If everything is done correctly, your headset should be showing the animation.

Congrats, you made a custom boot animation for eventhorizon confined to the dumb setup Meta has created.