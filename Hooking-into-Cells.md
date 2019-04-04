```zxcv```Welcome to the Cells wiki!
Here you will learn basic usage and how to hook into the CellsAPI class.

## Hook into Cells Plugin
First you are going to want to check if the plugin is enabled in your onEnable()

`private CellsAPI cellsAPI;

@Override
public void onEnable(){

if (!Bukkit.getPluginManager().getPlugin("Cells").isEnabled()) {
Bukkit.getPluginManager().disablePlugin(this);
return;
}

this.cellsAPI = CellPlugin.getPlugin(CellPlugin.class);
}`