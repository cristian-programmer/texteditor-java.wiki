# clase Event
```java
private void instaceManagerFiles(String path) // realiza la instancia del manejador de archivo para acceder a sus metodos
public ActionListener saveFile(final JTextArea area) // este es el evento que se ejecuta cuando se guarda un archivo desde el menu, retorna un ActionListener que se registra posteriormente en el menu item correspondiente

public void  internalSave(JTextArea area) // es el encargado de ejecutar los metodos del manejador de archivos para crear y guardar el texto 

public ActionListener explorer(final JTextArea area) // este evento es el encargado de leer los archivos que se abren desde el menu

```