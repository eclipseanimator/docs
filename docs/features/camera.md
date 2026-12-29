---
title: Camera
description: Use camera to make cinematic scenes.
---

## Adding Camera

You can add a camera from **"Item>Add Camera"**.

## Camera Properties

### Cam Target

The camera uses a cube to determine the angle. If you enable it by clicking the orange **"D"** button, the camera angle will follow the cube.

<p>
  <img height="320" alt="Cam Target cube preview" src="https://github.com/user-attachments/assets/55bb939f-1f65-476d-a2c9-eec65fdfbcaa" />
</p>

If you want to attach the cube to a part, you need to enable "CamTarget parent button" from **"Settings>Preferences"**. The cube won't teleport itself to the part when you attach to it, so align it first with the part. To attach it:

1. Click the orange **"W"** button, you'll see the Dynamic Parenter window pop up at the bottom right.
2. Click **"Pick Object"** or **"Browse"** and select the part you want to attach the CamTarget to.

If you want to detach CamTarget, click the green **"P"** then click the **"World"** button.

If you want to **hide** the cam target cube, click the gear icon next to the camera name from the trackbar and tick **"Hide CamTarget"**.

### Attach To Part

You can attach the camera to a part. This will teleport and attach the camera to the target part. To do this:

1. Double click on the **"Attach To Part"** track.
2. Select the target part and click **"Apply"**.

And you can detach by selecting Eclipse Camera from the "Attach To Part" window.

### Attach Part

You can attach parts to the camera.

1. Add a keyframe for the **"Attach Part"** track by double clicking on it.
2. Select the part you want to attach first; it needs to be in the animation.
3. Double click on the Attach Part keyframe, go to the **"Attach To Part"** section, and click **"Attach Selected"**.

### FOV

You can adjust the field of view value of the camera. To do this:

1. Click **"FOV"** from the trackbar or click the pink dot on the camera from the viewport; now you can move the spheres to adjust the FOV.

   <img height="320" alt="FOV adjustment preview" src="https://github.com/user-attachments/assets/f8ca4265-311c-4a27-8126-ff9b2d103b6f" />

2. Or if you want to enter a specific FOV value, add a keyframe manually and double click on it.
3. Enter your value in **"Value"**.

### CFrame

This property stores the camera's position/orientation values, so you'll be using this for making camera movements/angles. To use CFrame, you can click **"CFrame"** from the trackbar or click the purple lines of the camera from the viewport.
