The data oriented technology stack has a design concept referred to as Systems. See the [DOTS Overview](https://github.com/nicholas-maltbie/PropHunt/wiki/DOTS-and-NetCode) wiki page for more information. These systems are designed for maximum generalization but also to allow for specific behaviors. Some of the larger existing designs in the project will rely on a set of components and systems. Here are some of the already implemented design and systems that are in the project. More will be added as the project grows and includes new features. 

Instead of listing each system in the project (might be a bit difficult to understand), this will be a list of features and then reference the systems that the use and what they do.

## Table of Contents  
- [Camera Follower](#camera-follower)
- [Kinematic Character Controller](#kinematic-character-controller)
- [Human Input System](#human-input-system)
- [Network Join and Leave](#network-join-and-leave)
- [Menu System](#menu-system)


## Camera Follower

The camera follower is a hybric ECS component. There is no camera in ECS so we move the 'main camera' before each frame to match the current player position. This uses the [CameraFollowSystem](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Client/Systems/CameraFollowSystem.cs) to move the camera to follow the current player object. The [PlayerView](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Mixed/Components/PlayerViewComponentData.cs) component measures where the player is currently looking and is updated using the [PlayerRotationSystem](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Mixed/Systems/PlayerRotationSystem.cs)

## Kinematic Character Controller

The Kinematic Character Controller (KCC) is quite complicated. It relies on a player object that has the following components to identify it as a 'player'. These are all defined in the [KinematicCharacterControllerCompoenent.cs](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Mixed/Components/KinematicCharacterControllerComponents.cs) file. 
* KCCMovementSettings - Settings for how the KCC can move 
* KCCGrounded - Settings and current status for if the character is on the ground
* KCCJumping - Is the character controller jumping
* KCCVelocity - The velocity at which the player is currently moving
* KCCGravity - Settings for gravity and current world velocity (from gravity)

The related systems to how the player moves are also a bit complicated and are defined as follows. They are all defined in the [KinematicCharacterControllerSystems.cs](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Mixed/Systems/KinematicCharacterControllerSystems.cs) file.
* KCCGroundedSystem - Updated a player's grounded status every frame
* KCCMovementSystem - Moving the character based on their current velocity
* KCCJumpSystem - Have a character jump (against gravity) if conditions are met
* KCCGravitySystem - System to apply gravity to a character

These systems are not necessarily tied to a human input and could be controlled by an autonomous character (such as a npc, enemy, etc...) with different settings. This is right now limited to characters who sit on the ground and can walk up slops (stairs soon hopefully) and have their own movement system separate from normal physics.

## Human Input System
The human input system to control an avatar is managed using the [PlayerInput](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Mixed/Commands/PlayerInput.cs) component. This component is created and sent to the server using the [SamplePlayerInput](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Client/Systems/SamplePlayerInput.cs) system. 

Then on the server, this component is used by the [PlayerRotationSystem](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Mixed/Systems/PlayerRotationSystem.cs) to rotate the character and update the PlayerView. 

This PlayerInput component is also used by the [KinematicCharacterControllerInput](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Scripts/Mixed/Systems/KinematicCharacterCotnrollerInput.cs) system to set the related KCCVelocity and KCCJumping component data to control the character movement. 

## Network Join and Leave
## Menu System
