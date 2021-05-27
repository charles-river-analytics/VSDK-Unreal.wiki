# Setting up a new level
> <sub><sup>These instructions are for VSDK Unreal. For VSDK Unity documentation, see the [VSDK Unity wiki](https://github.com/charles-river-analytics/VSDK-Unity/wiki).</sup></sub>

After you’ve installed VSDK and [created or migrated your project](https://github.com/charles-river-analytics/VSDK-Unreal/wiki/Installation), you’re ready to set up a new level. This tutorial shows you how to create a simple map and character, and set up navigation and teleportation.


1. Create a map.

      Click **File > New Level**.
      <BR>Select the **Default** option to create a new level with default lighting and a flat plane.

2. Manually create the VR Character.
<BR> VR Characters can also be created automatically by configuring the spawn point.

      Delete the default spawn point in the level.
      <BR>Navigate to **Content/VSDK/Blueprints/Character**.
      <BR>Drag the **BP_VSDKMainCharacter** blueprint into the scene.

![BP_VSDKMainCharacter screenshot](./img/level-tutorial/character-bp.png)

3. Include the VSDK input wrapper.
<BR> VSDK’s input wrapper plugin maps device inputs to VSDK inputs, which is useful when working with hand-tracking devices that don’t support their own input axes.

      Navigate to **VirtuosoInput Content/InputWrappers**.
      <BR>Drag **InputWrapperManager_BP** into the scene.

![InputWrapperManager_BP screenshot](./img/level-tutorial/input-wrapper.png)

4. Add a navigation volume to the scene.

      Open the **Place Actors** tab.
      <BR>Select **Nav Mesh Bounds Volume** and drag it into the scene. 

![Mesh Bounds Volume screenshot](./img/level-tutorial/nav-mesh.png)

5. Set up the bounds of where the user can teleport.

      Open the **Details** tab.
      <BR>In the **Brush Settings** section, scale the X and Y dimensions of the navigation mesh to cover the map.

![Brush settings screenshot](./img/level-tutorial/mesh-brush-settings.png)

6. Build the navigation path data for the level.

      Open the **Build** menu.
      <BR>Click **Build Paths** under the Navigation subheading.
      <BR>(To view the resulting Nav Mesh, hit 'P' to toggle the Navigation view in the Unreal Engine editor.)

7. Test your new level.

      Open the **Play** menu.
      <BR>Click **VR Preview**.
      <BR>Use the left joystick or trackpad of your VR device to aim, and use a left trigger click to teleport.