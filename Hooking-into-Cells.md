Welcome to the Cells wiki!
Here you will learn basic usage and how to hook into the CellsAPI class.

## Hook into Cells Plugin
First you are going to want to check if the plugin is enabled in your onEnable()

```private CellsAPI cellsAPI;
private CellManager cellMangaer;
private CellsAPI cellsAPI;

@Override
public void onEnable(){

if (!Bukkit.getPluginManager().getPlugin("Cells").isEnabled()) {
    Bukkit.getPluginManager().disablePlugin(this);
}

this.cellManager = CellPlugin.getPlugin(CellPlugin.cass).getCellManager();
this.cellsAPI = CellPlugin.getPlugin(CellPlugin.class).getAPI();
}

public CellsManager getCellManager(){
    return cellManager;
}
public CellAPI getCellAPI(){
    return cellAPI;
}
```
## Creating A New Cell
To create a new cell use this
```

List<Location> locationList = new ArrayList<Location>();
Cell cell = new Cell("E1", "D", locationList, 1);
//new Cell(Name of cell, Name of group (For auction), Locations of cell, Price to buy cell);

main.getCellManager().addCell(cell);

```
## Editing Cells
First off, you are going to need to get the cell you want. You can do this through the CellsManager class
```
private CellManager cellManager = main.getCellManager();

@EventHandler
public void onJoin(PlayerJoinEvent e) {
    if (cellManager.getCell("E1) == null) return;
    
    Cell cell = cellManager.getCell("E1");
    cell.setOwner(p);
}

```