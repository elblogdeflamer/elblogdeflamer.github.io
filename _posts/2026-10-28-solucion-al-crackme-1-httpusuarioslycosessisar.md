---
layout: post
title: "Solucion Al Crackme 1 http://usuarios.lycos.es/sisar"
date: 2026-10-28
---

<p>Hola amigos hoy veremos la solución de un crackme sencillo, pero entretenido, no sé el nombre del usuario que lo creo solo sé que se publicó en http://usuarios.lycos.es/sisar</p><p>Aquí una foto del reto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 132256.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="239" data-original-width="327" height="234" src="/imagenes/Captura de pantalla 2026-10-28 132256.png" width="320" /></a></div><br /><p>Así que lo abrimos con el depurador x32dbg y buscamos en los string y encontramos esto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 132414.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="183" data-original-width="776" height="94" src="/imagenes/Captura de pantalla 2026-10-28 132414.png" width="400" /></a></div><div><br /></div>Y nos manda a esta zona<div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 132553.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="712" data-original-width="1300" height="219" src="/imagenes/Captura de pantalla 2026-10-28 132553.png" width="400" /></a></div><br /><div>Hay podemos ver el mensaje correcto y más arriba una API que compara así que le ponemos un breakpoint y lo ejecutamos</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 133106.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="233" data-original-width="317" height="233" src="/imagenes/Captura de pantalla 2026-10-28 133106.png" width="317" /></a></div><br /><div>Y como vemos nos pide nombre de usuario y serial yo le pondré como nombre "polon" y como serial "123456" y damos clic en comprobar</div><div><br /></div><div><br /></div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 132806.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="481" data-original-width="1538" height="125" src="/imagenes/Captura de pantalla 2026-10-28 132806.png" width="400" /></a></div><br />Y como podemos ver hay se mira que compara el serial que ingresamos con este otro "<span style="color: red;">;=&gt;?@AC</span>" y si cambiamos de nombre y ponemos como serial "123456" sigue comparando con la misma cadena así que ponemos como nombre "flamer" y como serial"<span style="color: red;">;=&gt;?@AC</span>" y nos arroja el cartelito correcto</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 133546.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="377" data-original-width="359" height="320" src="/imagenes/Captura de pantalla 2026-10-28 133546.png" width="305" /></a></div><br /><div>Al parecer no se le puede hacer keygen, ya que el serial es el mismo para todos los nombres, se podría decir que lo tenemos resuelto, pero se preguntaran de donde viene esa cadena pues lo buscaremos y es más arriba en la línea 004021EA vemos que está la API&nbsp;<span style="color: #2b00fe;">vbaLenBstr</span>&nbsp;que es la encargada de decirnos la longitud de una cadena</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 134123.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="732" data-original-width="1711" height="171" src="/imagenes/Captura de pantalla 2026-10-28 134123.png" width="400" /></a></div><br /><div>Y por debajo de la API&nbsp;<span style="color: #2b00fe;">vbaLenBstr </span>&nbsp;se encuentra un ciclo que toma digito por dígito de una cadena o número constante que es este "1345679" y toma cada dígito de esta cadena y lo convierte a su valor ASCII para después sumarle A que en decimal es 10 y para después lo convierte de nuevo a cadena y el resultado del ciclo es el serial "<span style="color: red;">;=&gt;?@AC</span>"....Aquí les dejo en JavaScript que es lo que hace el programa l</div><div><br /></div><div>
  
  
  
  
  
  <div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Keygen Crackme 1 http://usuarios.lycos.es/sisar ...:::Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Keygen Crackme 1 http://usuarios.lycos.es/sisar ...:::Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&lt;/label&gt;
&lt;input type="text" id="pass" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar()"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="button"  value="Generar" onclick="genera()"&gt;
&lt;/center&gt;
&lt;script&gt;
function copiar() 
{
   let c=document.getElementById('pass'); 
   navigator.clipboard.writeText(c.value);
}
//==================================================================================
function genera()
{ 
   let p="1345679",pass="";
   let x,digi;
   for(x=0;x&lt;p.length;x++)
   {
      digi=p[x].charCodeAt(0);
      digi=digi+10;
      pass+=String.fromCharCode(digi);
   }
   
   document.getElementById("pass").value=pass;  
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>

  
  
  
  
  
  
  
  
  
  
  
  </div><div><br /></div><div>Aquí una foto</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 135153.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="187" data-original-width="1174" height="64" src="/imagenes/Captura de pantalla 2026-10-28 135153.png" width="400" /></a></div><br /><div><br /></div><div>Bueno amigos creo que eso es todo saludos Flamer y espero les haya gustado</div><div><br /></div>