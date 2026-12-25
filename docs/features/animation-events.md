---
title: Animation Events
icon: lucide/zap
description: Make your game react at an exact moment in your animation.
---

Animation Events let your game react at an exact moment in your animation, like dealing damage when a sword lands or
playing a sound when a foot hits the ground. If it has to happen during an animation but isn't the animation itself, you
probably want an event. Put one on a frame, give it a name, and your script will get a signal when the animation hits
it. No more guessing the timing with `task.wait(0.37)` and praying.

## Adding an event

1. Move the playhead to the frame you want.
2. On the **EVENTS** row under your rig, click **+**.
3. In the **Event** tab, type a name, such as `Hit`. You can also call it `asdfgh`, but you'll have to remember that
   later.
4. Click **Done**.

## Using it in your game

Press **Ctrl + E** to export your animation, click **SAVE TO ROBLOX**, and copy the ID of the uploaded animation. Then
add a LocalScript to **StarterPlayer > StarterCharacterScripts**:

```lua
local humanoid = script.Parent:WaitForChild("Humanoid")
local animator = humanoid:WaitForChild("Animator")

local animation = Instance.new("Animation")
animation.AnimationId = "rbxassetid://kairiwashere" -- swap it for your own animation ID

local track = animator:LoadAnimation(animation)

-- "Hit" has to match the event name in Eclipse exactly VERY IMPORTANT
track:GetMarkerReachedSignal("Hit"):Connect(function()
	print("The hit landed, yurr!!!")
end)

track:Play()
```

This plays the animation when your character spawns and prints a message when it reaches the event. Swap the `print` for
whatever you actually want to happen, like damage, a very dramatic explosion or tax evas-.

## If nothing happens

- **Check the name.** `Hit` and `hit` are two different events, and this gets everyone at least once.
- **Export again.** If you add or move an event after uploading, you'll need to reupload the animation.
