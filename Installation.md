If you already have a Rude Editor Unity project deployed somewhere, I would recommend just using it as a backbone for your project: custom maps and skyboxes won't conflict and you'd have ULTRAKILL assets at your disposal

If you're still unwilling to do this, just create an empty Unity 3D project with Unity version **2022.3**

You can either install it via git or using a tarball. If Git isn't installed on your system, download a tarball [from here](https://github.com/Flazhik/dev.flazhik.volumetric-skyboxes.editor/releases/download/v1.0.0/volumetric-skyboxes-editor.tar.gz)

Open a Package Manager (**Window** -> **Package Manager**), press **+** -> **Add package from git URL** (or **Add package from tarball** if you're installing it from a file)

Enter `git+https://github.com/Flazhik/dev.flazhik.volumetric-skyboxes.editor` and press **Add** (or select a `volumetric-skyboxes-editor.gz` file you've just downloaded if you're installing it from a file)

Open the editor menu located at **Skyboxes** -> **Skyboxes menu**

First, you'll need to set a path to the folder where your skyboxes are gonna be exported. Click the button with a gear icon to set it. `{path_to_a_common_steam_folder}/ULTRAKILL/Cybergrind/VolumetricSkyboxes` is a preferable option because that's the folder the mod expects skyboxes to be in. Create `VolumetricSkyboxes` folder manually if it doesn't exist yet.

![Setting up an export folder](https://i.imgur.com/96iYtZ1.png)