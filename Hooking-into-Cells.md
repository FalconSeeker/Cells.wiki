Welcome to the Cells wiki!
Here you will learn basic usage and how to hook into the CellsAPI class.

## Hook into Cells Plugin
First you are going to want to check if the plugin is enabled in your onEnable()

```private CellsAPI cellsAPI;

@Override
public void onEnable(){

if (!Bukkit.getPluginManager().getPlugin("Cells").isEnabled()) {
    Bukkit.getPluginManager().disablePlugin(this);
    return;
}

this.cellsAPI = CellPlugin.getPlugin(CellPlugin.class);
}
```
## Creating A New Cell
To create a new cell use this
```
private CellPlugin cellPlugin = CellPlugin.getPlugin(CellPlugin.class);

List<Location> locationList = new ArrayList<Location>();
Cell cell = new Cell("E1", "D", locationList, 1);
//new Cell(Name of cell, Name of group (For auction), Locations of cell, Price to buy cell);

cellPlugin.getCellManager().addCell(cell);

```
## Editing Cells
First off, you are going to need to get the cell you want. You can do this through the CellsManager class
```
private CellPlugin cellPlugin = CellPlugin.getPlugin(CellPlugin.class);
private CellManager cellManager = cellPlugin.getCellManager();

@EventHandler
public void onJoin(PlayerJoinEvent e) {
    if (cellManager.getCell("E1) == null) return;
    
    Cell cell = cellManager.getCell("E1");
    cell.setOwner(p);
}

```