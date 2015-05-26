# Getting started with ScribeUI

## Before you start

If you haven't installed ScribeUI yet, see [this guide](https://github.com/mapgears/scribeui/blob/master/README.markdown) first. 

## Creating your first workspace

Workspaces could be compared to projects in other development environments. They can contain multiple maps and points of interest. You will need to create one in order to use ScribeUI.

To access ScribeUI, open your web browser and go to the address where is is running, which is 127.0.0.1 by default. You should see this on your screen:

![Workspaces](https://cloud.githubusercontent.com/assets/2997638/7813993/252a37de-038d-11e5-926c-09892fcc037e.png)

The _default_ workspace contains some examples. Its password is "default". It is recommended that you don't change anything in this workspace.

Instead, press on **Create workspace** to create a new workspace. A popup will ask you for a name and a password. Enter the name you want to give to your workspace, a password if you want one, then press **Create**.

You will now see your workspace in the dropdown menu where _default_ was written earlier. To delete the selected workspace, press on **Delete Workspace**. To access it, press on **Open Workspace**.

## The Manager

After you've logged in to your new workspace, you will see this:

![Manager](https://cloud.githubusercontent.com/assets/2997638/7815185/ec6cbeb4-0394-11e5-8fc3-254c842396b3.png)

This is the **Manager** tab, where you will find and create the maps in your workspace. On the upper left corner of the screen, there are two other tabs, **Editor** and **Browse**. These tabs won't be useful without a map, so they will be described later. On the upper right corner of the screen, there is a dropdown menu with the workspace's name. To return to the login screen, press on your workspace's name then **Logout**. On the bottom right, there is a dropdown menu. This is the **Points of interest** dropdown, which will also be described after we have a map.

### Creating a map

Press on the **New Map** button on the left side of the screen to create a map. A popup will open: 

![Creating a new map](https://cloud.githubusercontent.com/assets/2997638/7815407/26e82d02-0396-11e5-8c41-6f718649e208.png)

The **Name** field is where you enter the map's name. The **Type** dropdown will give you two choices:
 * **Scribe** will create a map using the Scribe syntax, select this option for the tutorial
 * **Standard** will use the regular Mapfile syntax

Leave the **Template** field with _default_, and you can add text in the **Description** field if you want.

If you press on the **+** button at the bottom of the screen, two more options will appear. **Workspace** lets you select which workspace you want to add the map to, and **Password** sets a password to the map.

When you're done, press on the **Create** button to create the map. It will now appear on the left part of the screen. Press on its thumbnail to show a preview and a few options:

![Previewing a map](https://cloud.githubusercontent.com/assets/2997638/7815856/fa0c75a6-0398-11e5-8fca-2cdabd2c56f1.png)

Under the preview of the map, you will find seven options:
 * **Open map**: Opens the map in the right side of the screen, allows using the **Editor** and **Browse** tabs
 * **Export map**: Currently not implemented
 * **Delete map**: Deletes the map from the workspace
 * **Configure**: Use this to set a Git URL
 * **Pull**: Pulls the latest version of the configured project using Git
 * **Push**: Pushes the project using Git
 * **Mapcache**: Create tiling jobs

Press on **Open map** to open your new map. You should see a map of the world. On the bottom right of the screen, the **Points of interest** dropdown should now be usable. You can add a shortcut to your current view by pressing the **+** button in the dropdown, and remove the selected point of interest by pressing the **-** button.

### Editing a map

