# Interactable Object Tutorial
Interactable Objects make up the core of VSDK's interaction system. After reviewing the introduction to the design and implementation of [Interactable Objects in VSDK Unreal](https://github.com/charles-river-analytics/VSDK-Unreal/wiki/Objects.md), follow this tutorial to create an Interactable Object that a user can pick up and throw.

1. Create the Interactable Object.

   Create a Blueprint that’s a child of **BP_SimpleInteractableObject.**
   <BR>Open the child in the full Blueprint editor.
   <BR>Replace the mesh in the static mesh component with a 3D-model of the object you are creating.

2. Make the object grabbable.

   Click on the **Default Grab Component.**
   <BR>In the details pane, under **VSDK,** change the **Grab Attach** option to **ChildGrabAttach.**

![VSDK options screenshot](./img/object-tutorial/child-grab-attach.png)

3. Create new nodes for grabbing and ungrabbing.

   In the Blueprint editor, right-click on **DefaultGrabComponent.**
   <BR>From the **Add Event** menu, select **On Interactable Grab** to add this node to your Blueprint graph.
   <BR>In the Blueprint editor, right-click on **DefaultGrabComponent** again.
   <BR>From the **Add Event** menu, select **On Interactable UnGrab** to add this node to your Blueprint graph.

![New nodes screenshot](./img/object-tutorial/grab-events.png)

4. Enable physics for the Interactable Object.

   Right-click in the event graph and start searching by typing “Set Simulate Physics”; when the option appears, click it to create a **Set Simulate Physics** node.
   <BR>Connect the input of the new **Set Simulate Physics** node to the output of the **On Interactable Grab** node.
   <BR>Again, right-click in the event graph and start typing “Set Simulate Physics” to search; when the option appears, click it to create another **Set Simulate Physics** node.
   <BR>In the second **Set Simulate Physics** node, check the box for **Simulate**.
   <BR>Connect the input of the new **Set Simulate Physics** node to the output of the **On Interactable UnGrab** node.

![Set Simulate Physics screenshot](./img/object-tutorial/full-grab-events.png)

5. Change the physics settings for the level.
<BR>In Unreal Engine, **Simulate Physics** must be enabled before the level is loaded; it is not possible to enable this setting later.

   Click the **Interactable Mesh** component and navigate to **Physics** in the **Details** panel.
   <BR>As shown in the screenshot below, check the box next to **Simulate Physics.**

![Level Physics settings screenshot](./img/object-tutorial/physics-settings.png)

Now you should be able to pick up and throw your first Interactable Object!
