# Crouch & Sliding
The player is able to either crouch or slide depending on how they are moving. The main actual difference is if the player is sprinting or not.

![Crouch Decision drawio](https://github.com/user-attachments/assets/c54652b8-2c09-41cb-94bd-ed6bfe4c2d2b)

Slide duration is about 2 seconds long

# Jumping
The player has a short jump. It is slightly slower on the upward force and then faster coming back down. The camera is springy when lands as if the player's bending their knees on landing and boucning back up to normal height.

# Clamber
The player can walk up to objects and climb on top of them without the need to jump.

# Variables
| **Type**        | **Name**               | **Movement Type** | **Value** |
| :-------------- | :--------------------: | :---------------: |:--------: |
| float           |   WalkSpeed            | Walking           | 600f      |
| float           |   SprintSpeed          | Walking           | 900f      |
| float           |   CrouchHalfHeight     | Crouch/Slide      | 35f       |
| float           |   StandHalfHeight      | Walking           | 96f       |