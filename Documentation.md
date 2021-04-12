## Getting the animation
Using the RoUI2 Plugin you can save your animation and it will appear looking like so:

![Animation](https://user-images.githubusercontent.com/80359818/114343044-0eda0400-9b2b-11eb-9f48-bab8e37f6f16.png)

It's recommended you not touch anything within this animation. However, you may rename it to whatever you would like and place it wherever you want.

## Creating an animation controller
An animation controller acts as a container for RoUI2 animations.
```lua
local AnimModule = require(game:GetService("ReplicatedStorage"):FindFirstChild("RoUI2 Animation Module"));
local AnimationController = AnimModule.CreateAnimationController();
```

## Loading & playing animations
To use an animation you must first load it into the controller.
```lua
AnimationController:LoadAnimation(string AnimationName, Instance ObjectToAnimate, Instance AnimationInstance);
```
E.g.
```lua
local Animation = AnimationController:LoadAnimation("Test Animation", script.Parent.Frame, script.Animation);
```

Playing the animation is very simple.
```lua
Animation:Play();
-- or
AnimationController:Play(string AnimationName);
```
Animations can infinitely be played.

## Waiting for an animation to complete
Similar to Roblox Events, animations have a `:Wait()` method that can be called to wait until it has been completed.
```lua
Animation:Play();
Animation:Wait(); -- Will yield until the animation has completed
```