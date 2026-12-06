---
layout: post
title: "Solucion al Crackme 0.2 De Lafarge's"
date: 2026-11-10
---

<p>Hola amigos hoy veremos la solución al crackme de lafarge's el número 0.2, ya que también está la versión 2, pero este tiene un cero por delante así que este es</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 122109.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="206" data-original-width="304" height="206" src="/imagenes/Captura de pantalla 2026-11-10 122109.png" width="304" /></a></div><br /><p>Asi que primero lo abrimos con el x32dbg y buscamos en las string y vemos lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 122409.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="276" data-original-width="1067" height="104" src="/imagenes/Captura de pantalla 2026-11-10 122409.png" width="400" /></a></div><br /><p>Asi que damos doble clic y nos manda a esta zona</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 122719.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="815" data-original-width="1472" height="221" src="/imagenes/Captura de pantalla 2026-11-10 122719.png" width="400" /></a></div><br /><p>Como podemos ver en esa parte se genera el serial así que nos iremos hasta la línea <span style="color: #2b00fe;">00401151 </span>donde se encuentra una comparación donde pregunta si el nombre que ingresamos es mayor a 3 dígitos, ya que unas líneas arriba tomo el nombre que ingresamos con la API <span style="color: red;">GetDlgItem</span> en la línea <span style="color: #2b00fe;">0040113D </span>y ponemos un breakpoint en esa línea.... Asi que lo ejecutamos e ingresamos como nombre "polon" y como serial "123456", ya que hemos ingresado nuestro nombre mayor a 3 dígitos nos iremos traceando hasta la línea <span style="color: #2b00fe;">004011EC </span>donde xorea cada dígito del nombre con estos valores</p><p>5F 72 20 3C 28 29 3C 31 2D 5A 32 5B 6C 35 2C 5E</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 123844.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="884" data-original-width="1781" height="199" src="/imagenes/Captura de pantalla 2026-11-10 123844.png" width="400" /></a></div><br /><p>Como podemos ver toma el primer dígito del nombre lo xorea con 5F y después el valor es aguardado en el registro EAX y luego es dividido entre 19 en hexadecimal que en decimal es 25</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 125053.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="874" data-original-width="1644" height="213" src="/imagenes/Captura de pantalla 2026-11-10 125053.png" width="400" /></a></div><br /><p>Y toma el residuo para después sumarle 41 en hexadecimal que en decimal es 65</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 125547.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="875" data-original-width="1746" height="200" src="/imagenes/Captura de pantalla 2026-11-10 125547.png" width="400" /></a></div><p>Y el resultado se almacena en memoria, luego toma el segundo dígito, lo xorea y el resultado lo divide por 19 para después el resultado le suma 41 al residuo y si el nombre tiene 5 dígitos cuando llegue al último dígito vuelve al primer dígito del nombre y hace lo mismo, pero sigue con el xoreo del los valores de arriba con estos que son los mismos</p><p>5F 72 20 3C 28 29 3C 31 2D 5A 32 5B 6C 35 2C 5E</p><p>Sale del ciclo hasta que xorea por 5E que es el último valor, líneas más abajo el resultado lo divide en 4 partes con 3 guiones con una distancia de 4 dígitos de por medio si&nbsp; el resultado fue</p><p>AAAAAAAAAAAAAAAA</p><p>Lo divide asi</p><p><span style="color: red;">AAAA</span>-<span style="color: #2b00fe;">AAAA</span>-<span style="color: red;">AAAA</span>-<span style="color: #2b00fe;">AAAA</span></p><p>En 4 partes con 3 güines.... Esto lo hace en las líneas <span style="color: #2b00fe;">0040120C</span>,&nbsp; &nbsp;<span style="color: #2b00fe;">00401220</span>,&nbsp; &nbsp; <span style="color: #2b00fe;">00401234</span></p><p>luego vemos que en la línea <span style="color: #2b00fe;">00401285 </span>compara el serial que ingresamos por este</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 130529.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="802" data-original-width="1553" height="206" src="/imagenes/Captura de pantalla 2026-11-10 130529.png" width="400" /></a></div><br /><p>Aqui mi codigo del keygen</p><p>



</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Keygen Crackme 0.2 De Lafarge's  ...:::Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Keygen Crackme 0.2 De Lafarge's  ...:::Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Nombre:&lt;/label&gt;
&lt;input type="text" id="nom" size='40' style="background-color:Gray;color:white;text-align:center;" maxlength="15"&gt;
&lt;input type="button" value="Copy" onclick="copiar1()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&lt;/label&gt;
&lt;input type="text" id="pass" size='60' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar2()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="button"  value="Generar" onclick="genera()"&gt;
&lt;/center&gt;
&lt;script&gt;
function copiar1() 
{
   let c=document.getElementById('nom'); 
   navigator.clipboard.writeText(c.value);
}
function copiar2() 
{
   let c=document.getElementById('pass'); 
   navigator.clipboard.writeText(c.value);
}
//==================================================================================
function genera()
{ 
   const constante=new Array(95,114,32,60,40,41,60,49,45,90,50,91,108,53,44,94);//5F 72 20 3C 28 29 3C 31 2D 5A 32 5B 6C 35 2C 5E
   const separa=new Array(3,7,11);
   let n=document.getElementById("nom").value;
   let x,digi,c=0,xore,clave="",cc=0;;
   
   if(n.length&gt;3 &amp;&amp; n.length&lt;16)
   {
      for(x=0;x&lt;constante.length;x++)
      {
         digi=n[c].charCodeAt(0);
	     xore=digi ^ constante[x];
	     xore=xore % 25;
	     xore=xore + 65;
	     clave+=String.fromCharCode(xore);
	     c++;
	     if(c==n.length)
	     {
	        c=0;
	     }
	     if(x==separa[cc])
	     {
	        clave+="-";
                cc++;		 
	     }
      }
   
      document.getElementById("pass").value= clave.toUpperCase();
  }
  else
  {
     alert("Error Numero De Digitos Incorrecto, Minimo 4 y Maximo 15");
  }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>









<p></p><p>Aqui una foto de el keygen</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 130837.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="206" data-original-width="862" height="95" src="/imagenes/Captura de pantalla 2026-11-10 130837.png" width="400" /></a></div><br /><p>Asi que ingresamos ese valor y nos arroja este mensaje</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-11-10 131002.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="549" data-original-width="807" height="218" src="/imagenes/Captura de pantalla 2026-11-10 131002.png" width="320" /></a></div><br /><p>Bueno eso es todo saludos Flamer y espero les guste</p>