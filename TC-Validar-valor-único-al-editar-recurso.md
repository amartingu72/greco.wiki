Valida que los recursos que se editan una comunidad tengan identificador único dentro de esa comunidad.  

**Precondiciones**  

Crear dos recursos, en adelante recurso01 y recurso02.
[TC Crear recurso con valores medios](TC Crear recurso con valores medios) (nombre, tipo, descripción, días_disponible, disp_desde, disp_hasta, min, max, antelación)

**Pasos**  

1. Accedemos a la consola con el usuario que creo la comunidad (precondiciones). >> Aparece la página de edición de la comunidad.  
2. Editamos recurso02 >> Aparece la página de nuevo recurso.  
3. Introducimos mismo nombre y tipo del recurso01 (ver precondiciones) y pulsamos Guardar. >> El sistema da un mensaje de recurso duplicado y no termina.  
4. Introducimos un blanco delante y otro detrás del nombre y pulsamos Guardar. >> El sistema da un mensaje de recurso duplicado y no termina.  
5. Suprimimos los blancos introducidos en el paso anterior y cambiamos el tipo de recursos. Pulsamos Hecho. > Vuelve a la página de edición de comunidad y el nuevo recurso aparece en la lista de recursos con la marca de modificado. 
