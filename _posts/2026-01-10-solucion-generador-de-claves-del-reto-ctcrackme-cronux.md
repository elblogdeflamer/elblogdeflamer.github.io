---
layout: post
title: "Solucion Generador De Claves Del Reto CTCrackMe_CronuX"
date: 2026-01-10
---

<p>Hola amigos soy flamer de nuevo hoy vengo con la solucion del reto anterior que fue este&nbsp;</p><p><a href="https://elblogdeflamer.blogspot.com/2025/12/reto-en-javascript-ctcrackmecronux.html">https://elblogdeflamer.blogspot.com/2025/12/reto-en-javascript-ctcrackmecronux.html</a><br /></p><p>ya que nadie me publico nada yo hice el generador de claves del reto, una cosa el reto lo saque del crackme este</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-01-09 183813.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="210" data-original-width="352" height="191" src="/imagenes/Captura de pantalla 2026-01-09 183813.png" width="320" /></a></div><br /><p>bueno aqui el codigo</p><p>

</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Generador De Claves Del Reto CTCrackMe_CronuX   ...:::By Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Generador De Claves Del Reto CTCrackMe_CronuX   ...:::By Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Nombre:&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="nick" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar(0)"&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="pass" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar(1)"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="button" id="102" value="Generar" onclick="Generar()"&gt;
&lt;input type="button" id="104" value="Limpiar" onclick="limpia()"&gt;&lt;br&gt;&lt;br&gt;
&lt;/center&gt;
&lt;script&gt;
function limpia()
{
   document.getElementById("nick").value="";
   document.getElementById("pass").value="";
}
function copiar(n) 
{  
   let c;
   if(n==0)
   {
      c=document.getElementById('nick'); 
   }
   else 
   {
      c=document.getElementById("pass"); 
   }
   c.select();
   document.execCommand('copy');    
}
function Generar()
{
   let nom=document.getElementById("nick").value;
   document.getElementById("pass").value=generarSerial(nom);  
}  
function cifrado(cadena)
{
  let out = "";
  for (let c of cadena)
  {
    let d = c.charCodeAt(0);
    if (d &gt;= 65 &amp;&amp; d &lt;= 90)
    {
       d += 13; if (d &gt; 90) d -= 26;
    }
    else if (d &gt;= 97 &amp;&amp; d &lt;= 122)
    {
       d -= 13; if (d &lt; 97) d += 26;
    }
    out += String.fromCharCode(d);
  }
  return out;
}

function suma(s)
{
  let total = 0;
  for (let i = 0; i &lt; s.length; i++) {
    total += s.charCodeAt(i);
}
  return total;
}

function generarSerial(nombre) {
  let s1 = suma(cifrado(nombre)) * nombre.length;

  for (let len = 1; len &lt;= 10; len++)
  {
    for (let ch = 32; ch &lt; 127; ch++)
    {
       let serial = String.fromCharCode(ch).repeat(len);
       let s2 = (suma(cifrado(nombre)) + suma(cifrado(serial))) * len;
       let ps = (s1 ^ s2).toString(16);
       if (ps.endsWith("9f"))
	    return serial;
    }
  }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>


<p></p><p><br /></p><p>bueno copean y pegan en el bloc de notas el codigo y aguardan como "generaclaves.html" y aqui una foto de el</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-01-09 184533.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="244" data-original-width="1293" height="120" src="/imagenes/Captura de pantalla 2026-01-09 184533.png" width="640" /></a></div><br /><p>ahora introducimos el nombre y la serial al reto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/yyyy.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="201" data-original-width="329" height="196" src="/imagenes/yyyy.png" width="320" /></a></div><br /><p>ahora lo vamos a probar en el reto que hice en javascript este</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-01-09 185131.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="239" data-original-width="851" height="181" src="/imagenes/Captura de pantalla 2026-01-09 185131.png" width="640" /></a></div><br /><p>bueno espero les guste saludos Flamer&nbsp;</p><p><br /></p>