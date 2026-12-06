---
layout: post
title: "Generador De Claves Del Crackme 3 De RedH@wK"
date: 2026-02-22
---

<div class="separator" style="clear: both; text-align: justify;"><span style="font-size: 16px; text-align: left;">Hola amigos hoy traigo el generador de claves del reto 3 de RedH@wK... Es algo sencillo ya que vean el código sabrán por qué, y entretenido, porque no hay algún crackme sencillo para pasar el rato y que te levante el ánimo; no se compara el ánimo como un reto difícil, pero es casi igual... En fin, aquí una foto del reto</span></div><div class="separator" style="clear: both; text-align: center;"><span style="font-size: 16px; text-align: left;"><br /></span></div><div class="separator" style="clear: both; text-align: center;"><span style="font-size: 16px; text-align: left;">&nbsp;.</span><a href="/imagenes/Captura de pantalla 2026-02-22 140811.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="458" data-original-width="337" height="400" src="/imagenes/Captura de pantalla 2026-02-22 140811.png" width="294" /></a></div><div><br /></div>Ahora el código en HTML y JavaScript.<br /><p>

</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Generador De Claves Del Crackme 3 De RedH@wK ...:::By Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Generador De Claves Del Crackme 3 De RedH@wK ...:::By Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;ID:&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="id" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar1()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="pass" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar2()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="button"  value="Generar" onclick="generar()"&gt;
&lt;input type="button"  value="Limpiar" onclick="limpia()"&gt;&lt;br&gt;&lt;br&gt;

&lt;/center&gt;
&lt;script&gt;
function copiar1() 
{
   let c=document.getElementById('nick'); 
   c.select();
   document.execCommand('copy');
}
function copiar2() 
{
   let c=document.getElementById('pass'); 
   c.select();
   document.execCommand('copy');
}
function limpia()
{
   document.getElementById("nick").value="";
   document.getElementById("pass").value="";
}
function generar()
{   
   let id=document.getElementById("id").value;
   let i,digi,clave;
   if(id=="")
   {
      alert("Error el campo esta vacio");
   }
   else
   {
       i=id.substr(0,1); //tama el primer valor del string
       digi=i.charCodeAt(0); //lo comvierte a su valor ascii
       clave=(digi*152700)+75000000+900; //lo multiplica y lo suma
       document.getElementById("pass").value=clave;
   }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;

</code></pre></div>


<p></p><p>Ahora lo probaremos insertando la palabra Flamer y nos da lo siguiente en el generador de claves.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-02-22 141806.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="200" data-original-width="1188" height="108" src="/imagenes/Captura de pantalla 2026-02-22 141806.png" width="640" /></a></div><br /><p>Bueno, inserté&nbsp;Flamer&nbsp;y nos dio el valor de&nbsp;85689900, así&nbsp;que lo probaremos.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-02-22 142011.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="442" data-original-width="329" height="400" src="/imagenes/Captura de pantalla 2026-02-22 142011.png" width="298" /></a></div><br /><p>Nos muestra el mensaje correcto, así que final feliz... Reto resuelto, creo que eso es todo, espero les guste y miren el código.</p><p>saludos Flamer</p><p><br /></p>