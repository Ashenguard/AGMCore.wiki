All **AGMPlugins** use the same GUI System provided by **AGMCore**. This GUI System is separated into 2 parts:  
* [GUI Items](#GUI-Items)
* [GUI Inventories](#GUI-Inventories)

## GUI Items
All items use the same format named **Item Tree** which you can check [here](https://github.com/Ashenguard/AGMCore/wiki/GUI-Item).  
You can use one of the following methods to define your GUI Item.  
  
Notes:
> All GUI Items support color formats (including hex color codes)  
> All GUI Items will support PlaceholderAPI placeholders  

```YAML
RedBorder:
  Material: 'RED_STAINED_GLASS_PANE'
  Name: ' '
```

### AGMCore Library
All `yaml`/`yml` files inside the following directory are loaded into **AGMCore**'s Item Library and are usable by all GUI inventories.
```YAML
Directory: plugins/AGMCore/GUI
```
Within each file, Each GUI Item is defined by a key using the Item Tree format. Since all the items are preloaded into the server to reduce the lag spike while opening a GUI it's recommended to move and merge them inside the Item Library.

### Inside GUI Inventory
Inside a GUI Inventory config file, You can define **local** GUI Items, which are only accessible by the same GUI Inventory. Check [GUI Inventory](#GUI-Inventory) for more information.

## GUI Inventories
Every Graphical User Interfaces inside Minecraft using custom inventory is called GUI Inventory. **AGMPlugins** are one of the few plugins allowing servers to customize their GUI inventories to the fullest.  
Each GUI Inventory uses a separate `yaml` file where you can customize everything inside. Check [this page](https://github.com/Ashenguard/AGMCore/wiki/GUI-Inventory) for all information you need.

![](https://media.discordapp.net/attachments/747819117901512824/977942486737629204/SPOILER_Animation.gif)