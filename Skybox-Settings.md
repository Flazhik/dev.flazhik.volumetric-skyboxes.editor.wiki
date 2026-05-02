![Menu](https://i.imgur.com/2f9ITiJ.png)

**Skybox Prefab**: Unlike Rude & Angry where every custom level is a scene, volumetric skyboxes are stored in prefabs. The Editor makes one automatically when skybox is created so generally you shouldn't touch this field

**Skybox Material** *(optional)*: Allows you to replace a regular skybox panorama material. Use material with `Skybox/Panoramic` ULTRAKILL shader if you're using the Editor with Rude, otherwise your own shader (like [this one](https://github.com/TwoTailsGames/Unity-Built-in-Shaders/blob/master/DefaultResourcesExtra/Skybox-Panoramic.shader))

**Custom Lighting**: Enables customized ambient lighting on arena.
_Important note:_ these lights affect arena and the player but not a skybox itself

**Lighting Color / Intensity**: Configures the ambient lighting on arena. Ignored when **Custom Lighting** is off

**Use Fog** / **Fog Color** *(optional)*: Controls a fog used in a skybox. _Important note:_ this option only defines a skybox appearance and doesn not interfere with Cybergrind fog settings

**Fog Start** / **Fog End**: Controls linear mode fog used in a skybox. Ignored when **Use Fog** is off

**Custom Grid Textures**: If set, overrides the arena grid textures (can be disabled by a user)

**Parallax Coefficient**: Defines how fast a skybox moves relative to the player; 0 = static; 1 = moves normally; 0.5 = moves twice as slow; 2 = moves twice as fast

**Near Clip Plane** / **Far Clip Plane**: Defines skybox' rendering bounds. Try increasing **Far Clip Plane** value if farther parts of a skybox are not rendered