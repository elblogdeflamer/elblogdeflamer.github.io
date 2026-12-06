---
layout: post
title: "Generador De Claves Del Reto 5 De La Pagina Rogerfm.net"
date: 2026-03-02
---

<p>Hola amigos hoy les traigo el generador de claves del reto o crackme 5 de la página Rogerfm.net. anteriormente había subido el 4 pues ahora le tocó al 5 me faltan los demás, pronto los subiré.</p><p>Bueno, aquí una foto del reto.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-03-02 143136.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="169" data-original-width="320" height="169" src="/imagenes/Captura de pantalla 2026-03-02 143136.png" width="320" /></a></div><br /><p>si ingresamos un nombre y un serial x nos muestra lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-03-02 143307.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="342" data-original-width="356" height="307" src="/imagenes/Captura de pantalla 2026-03-02 143307.png" width="320" /></a></div><br /><p>bueno pues aqui les dejor el codigo del generador de claves</p><p>


</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Keygen Crackme 5 De Rogerfm.net   ...:::By Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Keygen Crackme 5 De Rogerfm.net   ...:::By Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Nombre:&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="nom" size='50' style="text-align:center;"&gt;&amp;nbsp&amp;nbsp
&lt;input type="button" value="Copy" onclick="copiar1()"&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="pass" size='50' style="text-align:center;"&gt;&amp;nbsp&amp;nbsp
&lt;input type="button" value="Copy" onclick="copiar2()"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="button"  id="103" value="Manual" onclick="Generar()"&gt;
&lt;input type="button"  value="Limpiar" onclick="limpia()"&gt;
&lt;/center&gt;
&lt;script&gt;
function limpia()
{
   document.getElementById("nom").value="";
   document.getElementById("pass").value="";
}
function copiar1() 
{
   let c=document.getElementById("nom"); 
   c.select();
   document.execCommand('copy');
}
function copiar2() 
{
   let c=document.getElementById("pass"); 
   c.select();
   document.execCommand('copy');
}
function Generar()
{
   let nom,serial,x,eax,ebx=0,edi=0,digi;
   
   nom = document.getElementById("nom").value;
   
   if(nom.length&gt;3)
   {
     ebx=1;
   
     for(x=0;x&lt;nom.length;x++)
	 {
	    digi=nom.substr(x,1).charCodeAt(0);
        eax = digi * ebx;
        edi = edi + eax;
        ebx = ebx + 6;
     }  
     serial = edi * 256;
     document.getElementById("pass").value = serial;
	}
   else
   {
      alert("El Nombre Tiene Que Ser Mayor De 3 Digitos");   
   }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>

<p></p><p>Solo copian y aguardan en el bloc de notas como "genera.html" y al ejecutarlo aparecerá lo siguiente:</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-03-02 143729.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="184" data-original-width="817" height="144" src="/imagenes/Captura de pantalla 2026-03-02 143729.png" width="640" /></a></div><br /><p>Así que ahora lo probamos e ingresamos como serial flamer y nos da lo siguiente.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-03-02 143910.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="207" data-original-width="926" height="144" src="/imagenes/Captura de pantalla 2026-03-02 143910.png" width="640" /></a></div><br /><p>Después ingresamos los datos y nos arroja lo siguiente:</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-03-02 144030.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="330" data-original-width="378" height="279" src="/imagenes/Captura de pantalla 2026-03-02 144030.png" width="320" /></a></div><div><br /></div>Bueno espero les guste y viendo el código, se den una idea de cómo funciona el crackme.<div><br /></div><div>En fin saludos Flamer</div><div><br /></div>