<img width="931" height="604" alt="portals" src="https://github.com/user-attachments/assets/6f015599-0ec0-415a-8c4c-0988ae218e2b" />


## Portals are now supported by Volumetric Skyboxes.

As confusing and counterintuitive as it may sound, this technique found its use in a couple of stock skyboxes, such as **Violence / Fraud Arena**, **8-3 Loop Drop** and a few others. I hope you might come up with a creative way to exploit this feature as well.

Not gonna lie, it took me quite a bit of work on Ultrakill's logic to make it work.

### Here's what you need to know before you start:

- ⚠️ In Volumetric Skyboxes, portals serve strictly a visual purpose. The player's camera is capable of travelling through them, but portals have no effective influence over any other aspect of gameplay. Nothing gets to traverse a portal except the player's camera. Projectiles, enemies, coins, ricoshots - nothing.
- In a regular campaign, portals teleport the player. In our case, however, we only need to maintain the illusion, so the skybox GameObject is teleported instead. No other object in the scene is affected by portals.
- Portals are not friendly to particles. Yes, yes, I'm aware of `PortalAwareParticleSystem`, but for now, assume they don't play nice with each other. Expect rendering issues, especially with some effect skyboxes enabled.
- Ultrakill components are built around the premise that the player gets teleported during portal traversal, not their surroundings. This leads to the unfortunate side effect of some components going nuts when their world position changes unexpectedly during traversal. I've patched `MovingPlatform` and `Follow` to work properly with skybox portals, but other components may still run into problems.

Even in vanilla Ultrakill, portals are a complicated system and can often behave in ways you might not expect, so keep that in mind.

For more information, visit the [Ultrakill Custom Levels Wiki](https://ultrakillcustoms.miraheze.org/wiki/Portal). I also highly recommend installing the [Portal Helper extension](https://ultrakillcustoms.miraheze.org/wiki/Portal_Helper).

Here's a [test skybox](https://drive.google.com/file/d/1pAZaDKLNnqiDnJyYPxuHftGa2gDBeRuC/view?usp=sharing) that utilizes portals in case you need a reference