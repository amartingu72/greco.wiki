Modifica los valores de un recurso con valores límite.

**Precondiciones**   

[TC Crear recurso con valores medios](TC Crear recurso con valores medios) (nombre, tipo, descripción, días_disponible, disp_desde, disp_hasta, min, max, antelación)  

**Pasos**  

1. Accedemos a la consola con el usuario que creo el recurso (ver precondiciones) >> Aparece la página de edición de comunidad.  
2. Pulsamos "Hecho". >> El sistema indica que es necesario un nombre de recurso.  
3. Introducimos el nombre: 12345678901234567890123456789012. >> Comprobamos que no es posible introducir más caracteres.  
4. Introducimos descripción:  
> Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla vel cursus sem, vitae lacinia erat. Proin purus justo massa nunc.  
Comprobamos que no es posible introducir más caracteres.  
5. Suprimmos todos los días de disponibilidad.  
6. Suprimimos los valores mínimo, máx y antelación y pulsamos Hecho >> El sistema indica que esos valores no pueden ser vacíos y retorna a los valores por defecto.  
7. Introducimos aa:bb en "Disponible desde" y pulsamos guardar. >> El sistema no permite introducir letras.  
8. Introducimos aa:bb en "Disponible hasta" y pulsamos guardar. >> El sistema no permite introducir letras.  
9. Introducimos los siguientes valores: 25:90 a 52:96. >> El sistema detecta que no son valore válidos y muestra un mensaje de uso.  
10. Introducimos los siguientes valores: 21:00 a 9:00. >> El indica que la hora inicio debe ser anterior a la de fin.  
11. Introducimos los siguientes valores: 21:00 a 21:00. >> El indica que la hora inicio debe ser anterior a la de fin.  
12. Introducimos los siguientes valores: 9:00 a 21:00.  
13. Introducimos mínimo=a, máximo=b y pulsamos "Hecho">> El sistema indica que solo admite números.  
14. Introducimos mínimo=a, máximo=b y pulsamos "Hecho">> El sistema indica que solo admite números.  
15. Introducimos mínimo=999. >> Comprobamos que no es posible introducir más números.  
16. Introducimos máximo=999. >> Comprobamos que no es posible introducir más números.  
17. Introducimos mínimo=24, máximo=24 y pulsamos "Hecho">> El sistema indica que el mínimo de reserva no puede supera el día.  
18. Introducimos mínimo=23, máximo=24 y pulsamos "Hecho">> El sistema indica que el máximo debe ser múltiplo del máximo.  
19. Introducimos mínimo=999, máximo=999 y unidad=Minutos. >> Comprobamos las unidades disponibles son horas y minutos.  
20. Introducimos antelación=aaa y pulsamos "Hecho". >> El sistema indica que la antelación debe ser numérica.   
21. Introducimos antelación=999. >> Comprobamos que no es posible introducir más números.  
22. Comprobamos que las unidades disponibles son horas, minutos y días.  
23. Pulsamos Hecho. >> Volvemos a la página de edición de comunidad y aparece el nuevo recurso con una marca de recurso añadido.
24. Pulsar en guardar. >> Aparece el mensaje de comunidad actualizada y desaparece el indicador de cambios pendientes en la comunidad.  
