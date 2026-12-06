---
layout: post
title: "Solucion al Crackme 3 De Cruehead By Flamer"
date: 2026-07-03
---

<p>Hola amigos hoy veremos como resolver el crackme 3 de cruehead este es el último de la serie y está más complejo que los anteriores, pero no es la gran cosa se puede reversear, se puede solucionar.</p><p>Bueno empecemos este crackme o reto lee un archivo llamado "CRACKME3.KEY" y no es un TXT, sino un archivo con la extensión KEY, en fin este archivo tiene que tener la clave la cual se conforma de 18 dígitos y esta clave es leída cuando se está cargando el crackme y si el crackme corrió y no mostro nada quiere decir que la clave no era la correcta o no tenía los 18 dígitos en fin esta es una foto del reto.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-03 131646.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="159" data-original-width="276" height="159" src="/imagenes/Captura de pantalla 2026-07-03 131646.png" width="276" /></a></div><br /><p>Lo que hace el código de este reto es buscar el archivo antes mencionado en la misma ubicación o misma carpeta donde este el crackme para leerlo y mostrar el cartelito correcto si la clave es la correcta y si no lo es no muestra nada.</p><p>Bueno aquí el código en JavaScript y HTML de generación de la clave correcta o mejor dicho el generador del archivo de verificación</p><p>


</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;head&gt;
&lt;title&gt;Generador de Claves&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;marquee style="color:white;font-size:30;"&gt;Keygen Crackme3 Cruehead By ...:::Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;center&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="button" value="Generar Archivo Key" onclick="generator()" style="background-color:Gray;color: white;font-size: 16px;font-size: 50px;border-radius: 10px;border: 2px solid Lime;"&gt;
&lt;/center&gt;
&lt;script&gt;
function generator()
{
   let fso,x,digi,xo=65,suma=0,pass="";
   let cadena="OPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz1234567890";
   let largo=cadena.length;
   let bytesPuros = new Uint8Array(18);
    
   for(x=0;x&lt;14;x++)
   {
     digi=parseInt(Math.random() * (largo-0)+0);
     pass+=cadena[digi];
     bytesPuros[x]=cadena[digi].charCodeAt(0);
   }
   
   for(x=0;x&lt;14;x++)
   {
      digi=pass[x].charCodeAt(0);
      digi=digi ^ xo;
      suma+=digi;
      xo++;
   }
   
   suma=suma ^ 305419896;
   cadena=suma.toString(16);
   largo=14;
   
   for(x=6;x&gt;=0;x-=2)
   {
      digi=cadena.substr(x,2);
      bytesPuros[largo] = parseInt(digi,16);
      largo++;   
   }
 
   const blob = new Blob([bytesPuros], { type: 'application/octet-stream' });
   const enlace = document.createElement('a');
   enlace.href = URL.createObjectURL(blob);
   enlace.download = 'CRACKME3.KEY'; 
   enlace.click();
   URL.revokeObjectURL(enlace.href);   
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;<span style="font-family: Times New Roman;"><span style="white-space: normal;">
</span></span></code></pre></div>







<p></p><p>Aqui una foto del generador de claves</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-03 140330.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="249" data-original-width="950" height="105" src="/imagenes/Captura de pantalla 2026-07-03 140330.png" width="400" /></a></div><br /><p>Si lo quieren probar el codigo ya saben copean el código y pegan en el bloc de notas y aguardan como genera.html y listo después al ejecutarlo solo cliquean en el botón Generar archivo key esto les dará el archivo a aguardar</p><p>Ahora lo explicaré brevemente primero creamos una variable llamada cadena la cual contiene los dígitos que contendrá la contraseña del archivo de verificación, sise fijan empieza desde O mayúscula porque la variable con la que xorearemos será la variable <span style="color: red;">xo </span>y esta empieza desde A y si la clave del archivo empieza desde A y la variable <span style="color: red;">xo</span> también desde A al xorear esta nos dará 0 y eso nos saca del código de generación del serial es por eso que la variable cadena empieza desde O para que el serial no contenga esos caracteres.</p><p>Bueno seguimos el primer ciclo crea los primeros 14 dígitos al azar y los almacena en la variable pass y también en la variable bytesPuros pero su valor ASCII</p><p>el segundo for toma los 14 dígitos del serial creado al azar en el for anterior y que fueron guardados en la variable pass y son convertidos en su valor ASCII y luego los xorea con la variable xo para después el resultado es sumado y guardado en la variable suma...Nota: esta variable xo aumenta en 1 en cada vuelta si era 65 a la siguiente será 66 y así</p><p>después que sale del ciclo el resultado de suma es xoreado con el numero 305419896, para después ser convertido en hexadecimal y aguardado en la variable cadena y el siguiente for toma el resultado que fue guardado en la variable cadena y empieza a tomar los bytes desde el reverso hasta el primer byte... Estos bytes se concatenan con los 14 primeros y como son 4 más 14 son 18 y son los que se aguardan en el archivo KEY</p><p>aquí una foto del crackme resuelto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-03 134729.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="356" data-original-width="367" height="310" src="/imagenes/Captura de pantalla 2026-07-03 134729.png" width="320" /></a></div><div class="separator" style="clear: both; text-align: left;">Y aquí una foto del contenido del archivo KEY... Nota: no modifiquen el contenido del archivo, ya que son bytes y si los modifican puede que no funcione</div><div class="separator" style="clear: both; text-align: center;"><span style="text-align: left;"><br /></span></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-03 134835.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="107" data-original-width="277" height="107" src="/imagenes/Captura de pantalla 2026-07-03 134835.png" width="277" /></a></div><br /><div><br /></div><div>Bueno creo que eso es todo y terminamos con la serie de crackmes de cruehead saludos Flamer</div><div><br /></div><div><br /></div>