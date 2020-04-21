# Clase Window

```java
public void addMenuBar() // Crea los componentes menu llamando a a metodos de la clase MenuBar y los añade al JFrame en la zona NORTH

public void addMenuItems() // Crea los componente items de menu, llamando a metodos de clase MenuBar y registra los eventos para cada uno de los menu items como abrir un archivo, guardar un archivo.

public void addArea() // Crea el componente text area donde se agrega el texto, se añade tambien el scroll por si el contenido aumenta, se agregan estos componentes al JFrame en la zona CENTER

public void prepareCloseWindow() // este es un evento que queda a la escucha hasta que se cierre el editor, su función es saber si hay texto que no fue guardado y preguntar antes de cerrar si desea guardar ese texto

```
