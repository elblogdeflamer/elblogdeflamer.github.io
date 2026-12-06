---
layout: post
title: "Generador De Claves Del Crackme $Edu$"
date: 2025-08-29
---

Hola amigos hoy les dejare el codigo del generador de claves del crackme de Edu... este crackme se presento en el foro hace mucho tiempo&nbsp;<div><br /></div><div>aqui una foto de el</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/1.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="304" data-original-width="435" height="280" src="/imagenes/1.png" width="400" /></a></div>El campo nombre debe tener la misma longitud de caracteres que la contraseña y a cada digito del nombre le suma 5 en su valor ascii.... asi que les dejo el codigo del generador de claves en html y javascript para que lo analizen<div><br /></div><div>
  
<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Generador De Claves Del Crackme Edu ...:::By Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;center&gt;
&lt;h1&gt;Crackme edu&lt;/h1&gt;
Nombre:&amp;nbsp&amp;nbsp&amp;nbsp &lt;input type="text" id="nick" size='50' style="text-align:center;"&gt;&lt;input type="button" value="Copy" onclick="copiar1()"&gt;&lt;br&gt;&lt;br&gt;
Serial:&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp &lt;input type="text" id="pass" size='50' style="text-align:center;"&gt;&lt;input type="button" value="Copy" onclick="copiar2()"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="button" id="102" value="Generar" onclick="genera()"&gt;
&lt;input type="button" id="104" value="Limpiar" onclick="limpia()"&gt;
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
function genera()
{   
 let nom=document.getElementById("nick").value;
 let x=0,digi="",edx=0,clave="";
 
  
 for(x=0;x&lt;nom.length;x++)
 {
    digi=nom.substr(x,1);
    edx=digi.charCodeAt()+5;
    clave+=String.fromCharCode(edx);
 }
 document.getElementById("pass").value=clave.toString(); 
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>  
  
  
  
  <br /><div>aqui una foto del reto con el mensaje correcto</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/1.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="342" data-original-width="369" height="371" src="/imagenes/1.png" width="400" /></a></div><br /><div><br /></div><div>y por haca una foto del generador de claves</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/1.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="208" data-original-width="630" height="212" src="/imagenes/1.png" width="640" /></a></div><br /><div>bueno espero les guste y les dejo el codigo para que se den una idea de como funciona este reto, de como genera la clave y puedan probarlo y si se preguntan por que en html con javascript es por que es un lenguaje de texto donde pueden usar el bloc de notas y no un compilador...si lo quieren probar solo copeen y peguen en el blog de notas con la extencion .html en fin saludos Flamer</div><div><br /></div></div><div><br /></div>