# Table of Contents
[DecalGun](#decalgun)
<br>
[GLBExportArea](#glbexportarea)
<br>
[MovingStatueArms](#movingstatuearms)
<br>
[ObjectSlicer](#objectslicer)
<br>
[PaintGun](#paintgun)
<br>
[PolaroidCamera](#polaroidcamera)
<br>
[Tooltips](#tooltips)







## DecalGun
> ### How to use it

> ### How it works
>> 1.
>>
>
>> 2.
>>

> ### Resources







## GLBExportArea
> All objects present within a specified area will be stored in an GLTF file during runtime.
> The objects require colliders to be detectable.

> ### How to use it
> You need to assign the "GLBExportFromArea" script to an object that can trigger its "Export" Function.
> Afterwards you need to create an box object and disable its mesh renderer and add a box collider.
> The box will server as bounding box, all objects within the bounds will get exportet as part of the GLB file.
>
>![](https://github.com/user-attachments/assets/bebc2e3a-17b1-4dc6-8b67-655bb5f353b0)
> Assign this box inside the inspector to the corresponding variable of the export script.
>
> ![](https://github.com/user-attachments/assets/e4372c1c-c300-4808-b683-d6b17910dd5c)


> ### How it works
>> 1. First all objects that have a collider and are within the bounding box are collected.
>> This is done by utilizing an overlap-box.
>>  An overlap-box works like an raycast, but unlike an raycast, the checked area has a box shape.
>>
>> ![](https://github.com/user-attachments/assets/e89fd008-d54c-4554-92e1-c198e04769ac)
>
>> 2. Because of the parent and child object hierarchy there can occur some position and rotation
>> errors if we use the glb export without any preprocessing.
>> The preprocessing creates a temporary scene root object which will server as relative position anchor
>> for all the exported objects
>>
>> ![](https://github.com/user-attachments/assets/523a3b2d-7422-42ee-8898-253f7ffcbf08)
>>
>> By assigning the objects we want to export as direct child of this temporary scene root, we 
>> are able to prevent any position and rotation offsets from occuring.
>>
>> ![](https://github.com/user-attachments/assets/3b41ed12-2493-4581-a339-cab910c78243)
>
>> 3. Now the scene root can be used to export all objects as glb file.
>>
>> ![](https://github.com/user-attachments/assets/e68df5b6-346e-49e4-834a-03b689a00bb2)
>
>> 4. After the export we need to reassign the original parent objects to the child objects.
>>
>> ![](https://github.com/user-attachments/assets/8d429e08-8151-4318-a578-14e74e3b2328)


> ### Ressources
> [The repository containing the GLTF Library used for the export](https://github.com/KhronosGroup/UnityGLTF)
> <br>
> [A web based 3D-Model viewer that does not require a login](https://modelviewer.dev/editor/)







## MovingStatueArms
> The Nagasaki statue is set up with a rig.
> This rig tracks the player movement during runtime and acts like an mirrors to the movements
> of the player's controllers.
>
> ![](https://github.com/user-attachments/assets/e4b0983b-86b9-4b2b-9835-0532af567c60)
>
> ![](https://github.com/user-attachments/assets/24c9c088-36e4-495c-884f-0f5c91c2fd05)


> ### How to use it
>> 1. Drag and drop the animation rigged statue prefab into the scene.
>
>> 2. Drag and drop the "Statue Control Area" prefab into the scene.
>
>> 3. Within the XR-Origin create the empty child object VR target reference points for the tracking.
>> It is necessary to add a collider to the controller VR targets.
>>
>> ![](https://github.com/user-attachments/assets/7aad984f-1bb6-481b-9127-fe4d2b51d5fa)
>
>> 4. Afterwards fill the scripts attached the Platform object
>>
>> ![](https://github.com/user-attachments/assets/ec69e808-7be0-4a45-818c-de9cb5067402)
>
>> 5. During gameplay: If the player enters the platform and presses the trigger button, the arms
>> of the statue are repositioned. 

> ### How it works
>> 1. The rig is using the animation rigging unity provides.
>> This way you can use inverse kinematics to reposition 3 bones based on a target point.
>>
>> ![](https://github.com/user-attachments/assets/4644e432-a84d-4e1a-8de8-21aa8d0fd3bb)
>>
>> ![](https://github.com/user-attachments/assets/77d00b30-49a3-4ff5-ba39-4163c4cb7cc8)
>
>> 2. The target get repositioned based on the players controllers.
>> For this the vector between the HMD transform and controller transform is calculated.
>
>> 3. Afterwards the HMD-Controller-Vector is scaled, rotated and offset based on pre-configured offsets
>>
>> ![](https://github.com/user-attachments/assets/1335db54-4ad1-4466-b0ab-a4c47b26ed61)




> ### Rersources
> [How to set up animation rigging for a rig in Unity](https://youtu.be/v47lmqfrQ9s?si=8IrPz4VIG2z2xpPg)






## ObjectSlicer
> Slicing objects into smaller objects.

> ### How to use it
> First you need to set up the slicer by defining a "Sliceable" Layer
>
> ![](https://github.com/user-attachments/assets/df27c0e9-30e4-49fb-ac13-100370d0f682)
>
> To slice objects you need to to apply a mesh and a collider to them.
> Afterwards you set their Unity layer to "Sliceable"
>
> ![](https://github.com/user-attachments/assets/9ed0fbb3-9af8-4593-9363-85f1d11b3bf1)

> ### How it works
>> 1. The slicer interacts only with objects on the layer used for sliceable objects.
>> If an object was hit is determined between a linecast between two points.
>
>> 2. If an object was hit, a plane is necessary to determine how to cut the object.
>> This plane can be constructed by using its normal vector, which is calculated by the cross
>> product of the linecast vector and a velocity vector.
>> The vector spanned by the two linecast points is the linecast vector.
>> The velocity vector determines the vector for the movement direction of the sword.
>
>> 3. The library cuts the object where the plane and object intersect.
>> As a result two new objects are created from the original Object.
>
>> 4. The new Objects are set up properly.
>
>> The original object gets destroyed.

> ### Resources
> [The Library used for the slicing was EzySlice](https://github.com/DavidArayan/ezy-slice)
> <br>
> [How to Setup EzySlice](https://www.youtube.com/watch?v=GQzW6ZJFQ94)





## PaintGun
> Paint on objects
>
> ![](https://github.com/user-attachments/assets/2c6e1e60-94aa-4236-8ff4-1472c1977107)


> ### How to use it
> You need to assign need to add the objects that should be paintable to the list
> of paintable objects and insert the other components such as the color picker into
> the correct spot.
>
> ![](https://github.com/user-attachments/assets/1b612a7c-6ff7-4100-93e1-2354cd216317)
>
> You can change the paint color by hovering over the color you want, on the color picker object
> an the paint to select the color
>
> ![](https://github.com/user-attachments/assets/f63a0397-b27c-4946-948f-580b417d7c69)
>
> The paint gun pointer needs a pointer object and the particle effect from the paint gun to determine
> the direction the paintgun is pointing.
>
> ![](https://github.com/user-attachments/assets/cbe7529a-1f7b-45b7-a7fc-d8e02b8a37a9)


> ### How it works
>> 1. A raycast is shot from the direction of the particle system to find objects.
>
>> 2. After an object was found it is check if it is in the list of paintable objects.
>
>> 3. If it is paintable the texture is copied and cached so the texture can still be reset to original.
>> Then the copied texture is set as active texture.
>
>> 4. Then the raycast position is used to retrieve the UV-coordinates, which enables us to
>> directly map each 3D hitpoint to an corresponding pixel on the texture.
>
>> 5. Using the circle equation the area around the hitpoint gets painted.
>> Using alpha-beta-blending the paint can vary in opacity.
>
>> The colour picker works by checking if the raycast hit him and then executing a function
>> tailored for the colour picker
>>
>> ![](https://github.com/user-attachments/assets/15ecf647-4d65-482a-b26e-aa6719684b0e)
>
>> The paintgun pointer  is just a flat object that gets repositioned to the hit point
>> of the raycast and the rotated to be perpendicular to the hitpoint normal vector.


> ### Resources







## PolaroidCamera
> The polaraoid camera is an grabable object that the player can use to take images of the envrionment.
>
>![](https://github.com/user-attachments/assets/e55528ec-4b22-470e-883b-8d5a8f8e83ca)

> ### How to use
> You use the corresponding prefab and just drag and drop it into the scene.
> The player sees a preview of the polaroid on the camera screen.
> If he activates the camera while grabbed, it shots an image and prints a polaroid picture.

> ### How it works
>> 1. Rendering the preview
>> The Polaroid camera uses a unity camera to take the photos and render the preview.
>> The preview is rendered by creating a render texture for the corresponding unity camera and applying
>> it to the camera model screen as a texture.
>> This way the player sees a live preview of the image to be taken.
>>
>>![](https://github.com/user-attachments/assets/4799e338-32b1-4042-923c-ebe188aa06f0)
>>![](https://github.com/user-attachments/assets/bb8bd771-a133-4d63-a25d-bb3104aa8b2d)
>
>> 2. Triggering the photo
>> If the player has grabbed the camera, the player can activate the camera by pressing the trigger button.
>> This is both made possible by the XR Grab Interactable Script from XR Toolkit.
>>
>>![](https://github.com/user-attachments/assets/40bd14bb-d43e-4419-b377-522f33d2ccbf)
>
>> 3. Rendering the polaroid image
>> The polaroid image first get read out as a 2D Texture from the render texture.
>> Afterwards the 2D Texture is converted to a Material and applied to the quad which serves as a rendering
>> area on the polaroid.
>>
>> ![](https://github.com/user-attachments/assets/15fb4f19-66b5-4640-a284-dfb974764899)
>> ![](https://github.com/user-attachments/assets/83e6610c-6f73-4e95-b493-52cc657901b9)
>
>> 4. Printing the polaroid
>> The polaroid gets printed by repositioning the polaroid picture and moving it incrementally over time.

> ### Options
> By enabling "spawnNewPolaroidEachShot" the Camera spawns a new polaroid object for each image taken, instead
> of just repositioning the same polaroid object. 
> Thus you can choose wether only a single or multiple polaroid images may exist at a given point in time.
>
> ![](https://github.com/user-attachments/assets/9cdc0d92-850c-4e8d-a92a-91339f406bb0)

> ### Ressources
> [How to create a polaroid camera in Unity](https://www.youtube.com/watch?v=8LrTtfZedOk)
> <br>
> [How to use Render Textures in Unity](https://www.youtube.com/watch?v=h5T83Ctp4PA)







## Tooltips
> The tooltips are texts or images that help the user understand a specific context.
> The tooltips alwyas rotate to the HMD, so the user always see the front of them.
>
>![](https://github.com/user-attachments/assets/3c8fe0c4-78f0-4b62-bb2a-25fc3d1913eb)


> ### How to use it
> Tooltips are simple in their structure, you you need to drag and drop the tooltip wherever you want
> and adjust its starting point (A) and end point (B) as well ass change the text or icon to your desired
> content.
> ![](https://github.com/user-attachments/assets/f62889ec-5368-4e06-885f-2f639ca9834f)


> ### How it works
>> 1. The tooltip renders a line between  the point A and B
>>
>> ![](https://github.com/user-attachments/assets/7361d6ca-72a2-4fc2-9f92-9d6f16ce0aca)
>
>> 2. The Point B is rotatet to the direction of the player. 
>> All the child objects will also get rotatet as a result.
>>
>> ![](https://github.com/user-attachments/assets/9907db76-ee9e-44d7-84e0-0c0f842f7c04)

> ### Options
> There are many ways to interact with tooltips.
> If you want the the tooltips to correctly follow an object, the easiest way to do so
> is to make them a child object of that object.
> This can be used to easily implement controller tooltips.
> It is recommended that you don't scatter them all over the place and have a system to
> their placement, so other people can easily find them.
> For the controller you should position them under a shared parent object under the 
> controller visuals.
>
> ![](https://github.com/user-attachments/assets/a69ab4e1-f37c-43a8-9cf4-bf25cee691ec)


> There are also scripts that can adjust the tooltip during runtime, for example replacing its content or toggling the visibility of the tooltpip.
> Additionally each scripts enables the tooltip to revert to its original state. 
> These scripts require different parameters that you need to supply.
> Depending on the script you may need to call some setup and cleanup Methods.
>> #### ReplaceIcon
>> Replaces the current icon sprite.
>>
>> You need to manually call: Replace, Reset
>>
>> ![](https://github.com/user-attachments/assets/fd3ee6df-29de-4ff5-bd9c-b1011de84d4c)

>
>> #### ReplaceText
>> Replaces the current text.
>>
>> You need to manually call: Replace, Reset
>>
>> ![](https://github.com/user-attachments/assets/c48bcb04-ba3a-4062-85cc-c6bee07510ab)
>
>> #### ReplaceOnCollide
>> When the collider of the object the script is attached to is triggered, the sprite is replaced.
>>
>> ![](https://github.com/user-attachments/assets/81902828-34c7-4c08-b374-9b9df352e808)
>
>> #### ReplaceOnRaycast
>> A raycast is shoot and if hits a target object, the sprite is replaced
>>
>> You need to manually call: ReplaceTooltipOrDefault, ToggleRaycast, Reset
>>
>> ![](https://github.com/user-attachments/assets/aa905131-0e60-4683-9dfb-ec67ad73dd75)


> ### Resources
>> [How to create a tooltip from scratch](https://youtu.be/xyoswWxj_6o?si=346iu3P61JfO8Hxr)