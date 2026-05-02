So, you've installed the editor and created a skybox entry. First thing you'll need to start editing it is to select a skybox and press **Open prefab**.
Unlike Rude & Angry, where custom levels are stored as scenes, volumetric skyboxes are stored as prefabs/GameObjects.

![Open prefab](https://i.imgur.com/rv33IHx.png)

If everything is ok, you should see something like this.

![Empty prefab](https://i.imgur.com/P6ox8Y9.png)

An empty prefab with a single `ArenaAnchor` GameObject. It's an important part of a skybox that defines the skybox orientation relative to the arena surface. Removing it will prevent the skybox from loading.
If you accidentally removed it, you can still create a new one, but it is essential that it is named `ArenaAnchor` and placed at the root of the prefab hierarchy.

Let's make a simple skybox with a couple of basic shapes, a light source and a particle system.
For the sake of testing, I'm doing it in an empty Unity project here, but I strongly recommend using this editor in a Rude project. There are many reasons to this, one of them is that built-in Unity shaders won't work in-game.
Let's make a material first. Open the directory where where your skybox assets are stored by pressing a button next to "Open prefab" with a folder icon.

![Open folder](https://i.imgur.com/rv33IHx.png)

I took a standard Unity shader from [here](https://raw.githubusercontent.com/TwoTailsGames/Unity-Built-in-Shaders/refs/heads/master/DefaultResourcesExtra/Standard.shader) and made a couple of materials that use it.
After putting all my level design skills to the test and one ProBuilder installation later, I was left with this masterpiece.

![I'm such a good designer](https://i.imgur.com/htUlpJv.png)

Let's export it. Press **Go back** and click this button.

![Export button](https://i.imgur.com/Q5KcdRo.png)

Launch (or restart) ULTRAKILL.

![Menu](https://i.imgur.com/DXoz1Xt.png)

![Masterpiece](https://i.imgur.com/pAKsR0L.gif)

Beautiful, isn't it?