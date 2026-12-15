Hola amigos hoy veremos como obtener el título de una ventana de una página web, dirán y eso para que, pues les cuento, estaba observando el título de la ventana de la página Underc0de y observe que esta cambia cada vez que pierde el foco o asea si nos cambiamos a otra página.... aquí una foto

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-15%20155120.png)](/imagenes/Captura%20de%20pantalla%202026-12-15%20155120.png)

  

Como vemos tiene un título en binario así que me siembra la duda que es lo que dicen esos dígitos en binario, y si miramos el título cuando tiene el foco muestra esto

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-15%20155424.png)](/imagenes/Captura%20de%20pantalla%202026-12-15%20155424.png)

  

  

  

Pero vámonos por pasos para obtener el nombre de un título de una página se escribe esto en la consola de Chrome

  

document.title

  

Y nos muestra lo siguiente, yo lo probé en la página de del foro el hacker.net y me mostró esto

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-15%20155838.png)](/imagenes/Captura%20de%20pantalla%202026-12-15%20155838.png)

Pero para un título que cambia e hay el problema así que use el siguiente código que me dio Gemini la IA de Google es algo sencillo aquí el código

  

    // 1. Crea el observador y define qué hará cada vez que detecte un cambio
    const observador = new MutationObserver(() => {
      // Muestra en la consola el nuevo texto que tiene el título de la página
      console.log("Nuevo título:", document.title);
    });
    
    // 2. Enciende el observador para vigilar la etiqueta <title>
    // { childList: true } indica que avise si el texto interno (nodo hijo) cambia
    observador.observe(document.querySelector('title'), { childList: true });
    
    

  

Ahora colocamos el código en la consola de la página de Underc0de y me imprimirá en la consola el nombre del título cada vez que cambie

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-15%20160159.png)](/imagenes/Captura%20de%20pantalla%202026-12-15%20160159.png)

Y como vemos obtenemos el título en binario que es este

  

 01100011 01100001 01110011 01100001  

  

Ahora pasaremos a una página para que lo convierta a texto y me muestra esto

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-15%20160919.png)](/imagenes/Captura%20de%20pantalla%202026-12-15%20160919.png)

  

Bueno espero les haya gustado, saludos Flamer
