Crea una comunidad con valores medios.  El usuario que la crea no posee otras comunidades.

**Precondiciones**  
[TC Crear cuenta básica en consola](TC-Crear-cuenta-básica-en-consola) (email, nickname, pwd, publicidad)  

**Pasos**  
1. Accedemos a la consola con la cuenta creada en precondiciones. >> Accedemos la aplicación.  
2. Pulsamos el botón "Crear nueva comunidad". >> Aparece el formulario de nueva comunidad.  
3. Introducimos Nombre=12345678901234567890123456789012 >> Comprobamos que no es posible introducir más caracteres.  
4. Introducimos Código postal=38345 >> Comprobamos que no es posible introducir más caracteres.  
5. Introducimos Notas=  

> Lorem ipsum dolor sit amet, consectetur adipiscing elit. In finibus, nibh vitae convallis sodales, dolor nunc elementum ante, eget feugiat nunc magna et justo. Duis posuere lectus efficitur tincidunt tincidunt. Praesent egestas, arcu quis aliquet volutpat.

Comprobamos que no es posible introducir más caracteres.  
6. Pulsamos "Seguir" >> El sistema no puede continuar por tratarse de un código canario  
7. Introducimos Código postal=35345 >> El sistema no puede continuar por tratarse de un código canario  
8. Introducimos Código postal=12345 >> El sistema crea la nueva comunidad.  
9. Seleccionamos el menú la comunidad y la editamos. >> Comprobamos que los valores mostrador coinciden con los introducidos.


 
