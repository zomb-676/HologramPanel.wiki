# Hologram Panel
![icon_big](https://github.com/user-attachments/assets/46b103ae-b2ab-4404-9475-69db775bcbb9)

Hologram Panel is a mod that is intended to provide a hover panel that displays useful information and supports some direct interaction  
Also, it is designed to be easily extensible with built-in support for some profile and debug options

[![curseforge](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/curseforge_vector.svg)](https://www.curseforge.com/minecraft/mc-mods/hologram-panel)
[![modrinth](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/modrinth_vector.svg)](https://modrinth.com/mod/hologram-panel)

You can report an issue or make a feature request here. Remember, GitHub is more recommended  

[![discord-plural](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/social/discord-plural_vector.svg)](https://discord.gg/sYEVkf9gJm)
[![github-plural](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/social/github-plural_vector.svg)](https://github.com/zomb-676/HologramPanel/issues)

You can trigger this by manually looking at it
![trig](https://github.com/user-attachments/assets/7d20be48-b01b-4e9f-9002-d5828912e4de)

In most cases, holograms will be displayed triggered by a system called `popup`, you can configure it in the config screen

Then, you can quickly obtain information from it and do more than mods like `The one probe.`    
We can get the information in a more interactive way

Get the detailed item information that is stored just by your view
![display_widthout_open](https://github.com/user-attachments/assets/12ff123a-5779-4925-9553-679852d71361)

queue and store items conveniently without opening the container
![query_and_store](https://github.com/user-attachments/assets/ec4bcec6-83dd-4e2c-9839-e90daac4e9c5)

transforming items between containers directly, holding `G`(by default) can move your mouse freely
![drag](https://github.com/user-attachments/assets/c53d0b01-0f94-46c3-a26e-661b6378c39d)

with a more stylized widget format and see multiple working progress at the same time
![style_display](https://github.com/user-attachments/assets/d0986241-1221-4e9e-9cb1-cd5ffda74d23)

What's more, the displayed items support search, and can also be integrated with `REI` and `JEI`
![search](https://github.com/user-attachments/assets/23021b60-5ce9-4588-923b-7e7fc48b17e6)

If you think the widget is too big or too small, you can adjust its size conveniently, just by holding `alt`(by default) and scrolling your mouse.
Also, you can hold shift at the same time to adjust in a more precise way
![quick_scale](https://github.com/user-attachments/assets/7f665708-518b-401a-a9bb-6fa5015a3948)

Also, support for entity and support collapse the information, which takes too much space
![collapse_and_entity](https://github.com/user-attachments/assets/45f25c84-4070-4944-9167-b941475dbdf3)

Fluid and Energy are also supported for entity, item, and block.
![image](https://github.com/user-attachments/assets/a5d6c44f-3c98-4d33-87db-78de894d77b7)

In addition to holograms, followed by the source and displayed on screen, there are also two other kinds of display types

By default, holograms will face the player.
Press and hold `U` to trigger the `CycleSelector`, which is designed to configure something without taking too many shortcuts and opening a screen

![select](https://github.com/user-attachments/assets/ff1fad03-8011-4560-b2cc-9616974711b3)

`LocateFacePlayer` mode is the default mode applied to holograms. Under this mode, holograms will always face the player and adjust
their size by the distance between you and its position

`LocateOnScreen` mode will let the hologram always display on screen, and with a link line between the hologram and the source  
This mode is designed for entities like players and pets, or other very important blocks

![LocateOnScreen](https://github.com/user-attachments/assets/0190729f-c2e0-4089-a7a3-e852b1cbaf09)
![LocateOnScreen](https://github.com/user-attachments/assets/c3ca5749-8296-4e8e-a1a6-c1b2cef3d27a)

`LocateFreelyInWorld` mode will render them in 3D level, they will not adjust their size and rotation by the movement of the camera  
It is designed to be applied to blocks like containers, like chests, and some blocks that need continuous monitoring

![LocateFreelyInWorld](https://github.com/user-attachments/assets/fc8c970b-97ac-40c7-9a35-a2022dbc5321)

Drag is supported through all three kinds of display types
![cross_three_drag](https://github.com/user-attachments/assets/23ea764e-18a7-4d9d-af25-b7d52afd9401)

`LocateOnScreen` supports adjusting its position and rotation.  
`LocateFacePlayer` only supports adjusting its position.  

`TransformationOrientation` is used to indicate which is the x/y/z axis for the currently modified object.  
There are three different types of `TransformationOrientation`  
hold x/y/z then scroll your mouse, the object will change its location or rotation according your setting

`world axis`: Axis is the same axis used by the Minecraft world.
![world_axis](https://github.com/user-attachments/assets/beee1923-5bce-4a19-8d79-3a84619ba8a5)

`local axis`: Axis is the coordinate used by the hologram. The axis will change by the rotation of hologram
![local_axis](https://github.com/user-attachments/assets/e1cda2d0-c7cc-4c23-8398-96001d89cc8a)

`player axis`: Axis is the coordinate used by the camera. The axis will change by the movement and rotation of the camera.
The camera is controlled by player, so your move and see direction will change the axis.
![player_axis](https://github.com/user-attachments/assets/7028850b-e9a8-4483-aad1-aa69ada1c48f)

Projector Block

![projector_block](https://github.com/user-attachments/assets/cbfefa45-61cc-4257-99eb-a3becafed2cd)

This block is used to store, persist, and share location settings with other players
![projector_use](https://github.com/user-attachments/assets/4902208d-fd69-4285-b868-2bb81f18e5e9)

Right-clicking it will bind the selected hologram's information to it, or set the bind hologram selected if it exists

The `CycleSelector` also supports a quick hide or recovery operation
![hide](https://github.com/user-attachments/assets/8e6b1993-1de7-4e3d-a9b1-243e3d3b120e)

Hologram will be hidden if no information is provided to save screen space to make UI more clear  
enable force display mode will display them by `ctrl`(default)
![force_display](https://github.com/user-attachments/assets/973b4a53-365a-4522-95b3-d4d197424b1d)


