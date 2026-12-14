Hola amigos hoy veremos un reto algo fácil para pasar el rato y escribir algo bueno empecemos primero una foto del reto

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20085648.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20085648.png)

  

Ahora lo abriremos con el x32dbg y buscamos en las string o cadenas de texto y miramos lo siguiente

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20085807.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20085807.png)

  

Asi que damos doble clic en esa cadena y nos manda a esta zona

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20085920.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20085920.png)

  

Como vemos hay varias comparaciones no pude mostrar las 4, ya que la pantalla no me alcanzó, así que ponemos un breakpoint en la primera comparación en la línea 00437D3E y lo ejecutamos yo pondré como serial como se muestra en la imagen

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20090450.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20090450.png)

  

Y damos clic en el botón y se detiene justo aquí

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20090717.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20090717.png)

  

Como vemos hay se muestra las cadenas con las que compara, pero en la última comparación no se observa con que cadena o string compara así que damos clic en el PUSH que apunta a una dirección de memoria y vemos que almacena en el DUMP

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20091202.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20091202.png)

  

Y nos muestra lo siguiente

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20091519.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20091519.png)

  

Como vemos es la letra I así que ingresamos los seriales y queda así

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-14%20091805.png)](/imagenes/Captura%20de%20pantalla%202026-12-14%20091805.png)

  

Bueno saludos Flamer
