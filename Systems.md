# Table of Contents
[DecalGun](#decalgun)
<br>
[GLBExportArea](#glbexportarea)
<br>
[ObjectSlicer](#objectslicer)
<br>
[PaintGun](#paintgun)
<br>
[PolaroidCamera](#polaroidcamera)
<br>
[Tooltips](#tooltips)

## DecalGun

## GLBExportArea

## ObjectSlicer

## PaintGun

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