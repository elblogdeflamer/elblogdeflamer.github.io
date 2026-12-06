---
layout: post
title: "Generador De Contraseñas Del Reto 1 De Dyablo"
date: 2025-06-14
---

<p>Hola amigos aqui les traigo otro generador de contraseñas esta ves del reto1 de Dyablo, como no puedo explicar como funciona ensamblador solo les dejare el codigo en html y javascript bueno aqui una foto del reto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/gg.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="221" data-original-width="317" height="221" src="/imagenes/gg.png" width="317" /></a></div><br /><p>como ven tenemos que activar el boton asi que lo abrimos con un editor hexadecimal y modificamos el siguiente byte aqui una foto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/2.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="689" data-original-width="1535" height="288" src="/imagenes/2.png" width="640" /></a></div><br /><p>como ven en la foto hay sebe claramente la direccion del byte a modificar lo encontraran como 00 pero ustedes le ponen 01...ya que lo tenemos activado les dejo el codigo del generador de contraseñas</p><p>

</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;&lt;title&gt;keygen crackme1 de Dyablo&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;marquee&gt;keygen crackme1 de Dyablo ...::::By Flamer::::...&lt;/marquee&gt;
&lt;br&gt;&lt;br&gt;
&lt;center&gt;
Nombre:&lt;input type="text" id="nom" size="40" style="text-align:center;"&gt;&lt;br&gt;&lt;br&gt;
Serial:&amp;nbsp;&amp;nbsp;&amp;nbsp;&amp;nbsp;&lt;input type="text" id="pass" size="40" style="text-align:center;"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="button" value="Generar" onclick="generar(0)"&gt;
&lt;input type="button" value="Limpiar" onclick="limpiar()"&gt;
&lt;/center&gt;
&lt;script&gt;

function generar(y)
{
   let largo,nick=document.getElementById("nom").value
   
   
   if(nick.length&gt;=4 &amp;&amp; nick.length&lt;=10)
   {
     largo=nick.length
	 c0=(largo*125)+6
	 c1=((largo*30)+15)*3
	 c2=nick.substr(2,2) 

	  document.getElementById("pass").value=c0.toString() + "-" + c1.toString() +c2.toUpperCase()
   }
   else
   {
      alert("El nombre debe contener 4 a 10 digitos")	  
   }
   
   
}

function limpiar()
{
   document.getElementById("nom").value=""
   document.getElementById("pass").value=""
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>




<p></p><p><br /></p><p>aqui una foto del generador de claves en html y javascript</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/1.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="198" data-original-width="710" height="178" src="/imagenes/1.png" width="640" /></a></div><p>bueno aqui una foto del reto ya registrado</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/2.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="241" data-original-width="323" height="239" src="/imagenes/2.png" width="320" /></a></div><br /><p><br /></p><p>bueno espero les guste y pueden hecharle un vistaso al codigo para que vean como funciona la generacion de la clave saludos Flamer</p><p><br /></p>