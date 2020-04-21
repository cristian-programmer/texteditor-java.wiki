#  clase MenuBar

```java
private JMenu[] menus; // almacena la dirección en memoria de un conjunto de menus
private ArrayList<JMenuItem> items = new ArrayList<JMenuItem>(); // almacena la dirección en memoria de un conjunto de menu items

public void  createMenus(JMenu [] menus)  // recibe un array de objetos menu y los añade al JMenuBar
public void createMenuItems(JMenuItem item, int positionMenu, boolean separator) // recibe un array de menu items, la posicion donde quiere que este dentro del JMenuBar y si desea agregar un separador entre items y añade los items a JMenuBar

public void registerEventsToItemsMenus(int position, ActionListener listener) // recibe la posicion del menu donde quiere agregar el evento, y recibe una objeto de tipo evento que es la acción que realizara cada item menu segun, añade los eventos a los items menu correspondiente
```