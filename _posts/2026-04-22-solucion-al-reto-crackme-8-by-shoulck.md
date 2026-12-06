---
layout: post
title: "Solucion al Reto Crackme 8 by ShoulcK"
date: 2026-04-22
---

<p>Hola hoy veremos la solución del reto 8 de ShoulcK, como el reto nos pide parchar el botón no pondré como hacerlo en x64dbg si no que usare el HxD para editarlo dejaré una captura</p><p>les dejaré el link donde yo pido ayuda en el hacker.net....agradesco a&nbsp;MCKSys Argentina y a&nbsp;EdePC por contestar y ayudarme a entender saludos y gracias</p><p><a href="https://foro.elhacker.net/ingenieria_inversa/ayuda_con_el_crackme8byshoulck-t523914.0.html">https://foro.elhacker.net/ingenieria_inversa/ayuda_con_el_crackme8byshoulck-t523914.0.html</a><br /></p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-22 132703.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="673" data-original-width="1777" height="242" src="/imagenes/Captura de pantalla 2026-04-22 132703.png" width="640" /></a></div><br /><p>Eso son los bits que tenemos que cambiar, ya que tenemos parchado el programa nos pide el serial el cual lo divide en 2 partes, por ejemplo si ingreso 111111111222222222 este lo convierte en hexadecimal y queda así 18ABEF78AFFDD8E y lo divide así</p><p>primera parte ala que llamaremos a = 8AFFDD8E&nbsp;&nbsp;</p><p>segunda parte ala que llamaremos d = 18ABEF7&nbsp;</p><p>bueno primeramente a las 2 las pasa por la función xor y ala parte a la xorea con&nbsp; C88FFFC7 que en decimal es 3364880327 y ala parte d con 796E723 que en decimal es 127330083</p><p>despues de pasar por el xor a la dos partes se les resta pero a la parte d se le resta 1 si la bandera&nbsp; CF esta en 1</p><p>ala primera parte que es a se le resta B882ECC7 que en decimal es&nbsp;3095588039 y a la segunda parte que es d sele resta 28E18DE que en decimal es&nbsp;42866910</p><p>asi que yo me invente un simple programa de fuerza bruta pero no es ir intentando numero por numero no eso tardaria un monton, solo es ir cambiando los digitos del serial carater por carater y este nos dice que tanto nos vamos acercando o alejando</p><p>aqui se los dejo primero para calcular a</p><p>

</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;&lt;title&gt;Brute Force&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;center&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="text"  id="x" style="text-align:center;"&gt;
&lt;input type="button" value="calcular" onclick="calcula()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;textarea id="log" cols="50" rows="15"&gt;&lt;/textarea&gt;
&lt;/center&gt;
&lt;script&gt;
function calcula()
{
   let valor=document.getElementById("x").value;
   let a=0;b=0;
 
   a=valor ^ 3364880327;
   b=valor - 3095588039;
 
   if(a==b)
   {
      document.getElementById("log").value="LOS DOS SON IGUALES";
   }
   else
   {
      document.getElementById("log").value="el valor de a=" + a + "\n\nel valor de b=" + b;
	  
   }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>



<p></p><p>ahora para calcular d</p><p>

</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;&lt;title&gt;Brute Force&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;center&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="text"  id="x" style="text-align:center;"&gt;
&lt;input type="button" value="calcular" onclick="calcula()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;textarea id="log" cols="50" rows="15"&gt;&lt;/textarea&gt;
&lt;/center&gt;
&lt;script&gt;
function calcula()
{
   let valor=document.getElementById("x").value;
   let a=0;b=0;
 
   a=valor ^ 127330083;
   a++;
   b=valor - 42866910;
 
   if(a==b)
   {
      document.getElementById("log").value="LOS DOS SON IGUALES";
   }
   else
   {
      document.getElementById("log").value="el valor de a=" + a + "\n\nel valor de b=" + b;
	  
   }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>



<p></p><p>Vamos a probar el primero no tiene caso que probemos los dos si se trabajan igual,</p><p>NOTA: este utimo codigo lo probe en chatgpt y meda una formula la cual meda el valor deseado, yo no entendi nada pero hay se las dejo</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-22 145216.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="811" data-original-width="882" height="368" src="/imagenes/Captura de pantalla 2026-04-22 145216.png" width="400" /></a></div><br /><p>como vemos al final de la imagen esta el valor&nbsp;85098497 que es el valor a buscar en fin seguimos&nbsp;</p><p>ingresamos&nbsp;1082750659 y nos muestra lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-22 143602.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="365" data-original-width="510" height="229" src="/imagenes/Captura de pantalla 2026-04-22 143602.png" width="320" /></a></div><p>como vemos los 2 son numeros negativos pero estan serca uno del otro asi que modificare los ultimos digitos del numero 1082750659 por&nbsp;1082750567 y me arroja...Nota tambien me dio 1082750559&nbsp;</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-22 144810.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="364" data-original-width="576" height="202" src="/imagenes/Captura de pantalla 2026-04-22 144810.png" width="320" /></a></div><br /><p>son casi iguales asi que los ejecute y para el primero el valor es&nbsp;1082750559 y el segundo&nbsp;85098497 ahora los paso a hexadecimal&nbsp;</p><p>a= 85098497 ---&gt;&nbsp; 5128001</p><p>d=1082750559 ---&gt;4089765F</p><p>despues lo juntamos</p><p>51280014089765F ----&gt;365495262636504671</p><p>luego ingresamos el serial en el crackme y nos arroja lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-22 145047.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="280" data-original-width="374" height="240" src="/imagenes/Captura de pantalla 2026-04-22 145047.png" width="320" /></a></div><br /><p>El crackme tiene varias soluciones hacerle un keygen creo que es algo complicado mas si usas html con javascript manejar numeros negativos da problemas y aparte que son numeros grandes, se me ocurre un keygen que este cambie los digitos del codigo anterior por nosotros pero eso lo veo complicado en fin saludos Flamer</p><p>&nbsp;</p>