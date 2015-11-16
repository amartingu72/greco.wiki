**Descripción**  
Comprobamos que la primera vez que se accede desde un explorador pide "Aceptación de cookies".  

**Precondiciones**  

Comprobamos en el explorador que no existe la cookie "consolaaviso" para el servidor que estamos utilizando.  
Necesita un usuario dado de alta.  [TC Crear cuenta básica en consola](TC-Crear-cuenta-básica-en-consola)

**Pasos**  
1. Acceso a la consola >> Aparece mensaje de aviso de cookies.  
2. Pulsamos en más información >> Aparece página de información de cookies en una pestaña nueva.  
3. Introducimos usuario y contraseña válido >> Accedemos a la aplicación y desaparece mensaje de cookies.  
4. Pulsamos Salir. >> Volvemos a página login y, de nuevo se ve el mensaje de cookies.  
5. Pulsamos en OK, aceptando cookies. >> Desaparece mensaje de cookies.  
6. Cerramos el explorador. Abrimos de nuevo y accedemos a la consola. >> No aparece mensaje de cookies.  


