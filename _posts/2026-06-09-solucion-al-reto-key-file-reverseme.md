---
layout: post
title: "Solucion al Reto Key File ReverseMe"
date: 2026-06-09
---

<div>Hola amigos hoy veremos como crear el archivo de registro del reto Key File ReverseMe, es un reto sencillo solo tenemos que crear el archivo de registro en la misma ubicación donde se encuentra el ejercicio, una cosa el archivo no tiene ventana así que solo les mostraré los mensajes o MenssageBox que nos envía, al ejecutarlo nos envía este, ya que no tenemos el archivo de registro.</div><div><br /></div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-06-09 150409.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="143" data-original-width="327" height="140" src="/imagenes/Captura de pantalla 2026-06-09 150409.png" width="320" /></a></div><div><br /></div><div>Como pueden ver en el mensaje nos dice que no estamos registrados, y también dice en el título el nombre del reto.</div><div>Si se preguntan como crear el archivo de registro o como se llama pues bueno, el archivo se debe llamar "keyfile.dat" y dentro del archivo la clave debe contener de 8 dígitos&nbsp; "G" al principio y los demás dígitos pueden ser aleatorios pero esta clave tiene que ser mayor de 16 dígitos, aquí les dejo un programa en JavaScript y HTML para que lo vean y prueben.</div></div><div><br /></div><div>
  
<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Reto Key File ReverseMe  ...:::By Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Creador de archivo De Registro ...:::By Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="file" id="archi" size="50"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="button" value="Crear Archivo" onclick="crear()"&gt;
&lt;/center&gt;
&lt;script&gt;
function crear()
{
   var f=document.getElementById("archi").value;
   
   if(f=="")
   {
      alert("Error ruta vacia");
   }
   else
   {
	  var cadena="0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
	  var largo=cadena.length - 1;
	  var posi,pws="GGGGGGGG";
	  var rand=parseInt(Math.random()*(50-8) + 8);
	  var fso=new ActiveXObject("Scripting.FileSystemObject");
	  
	  for(var x=0;x&lt;rand;x++)
	  {
	     posi=parseInt(Math.random()*(largo-0)+0);
	     digi=cadena.substr(posi,1);
	     pws+=digi;
	  }
	  posi=f.lastIndexOf("\\");
	  var ruta=f.substr(0,posi);
	  var file=fso.CreateTextFile(ruta + "\\keyfile.dat",true);
	  file.WriteLine(pws);
	  file.Close();
	  
	  alert("Archivo De Registro Hecho correctamente");
   }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>  

  
  
  
</div><div><br /></div><div>Bueno el programa sebe así.... Nota: si lo quieren probar solo copean y aguardan en el bloc de notas como "creador.hta"</div><div><br /></div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-06-09 151924.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="368" data-original-width="1091" height="216" src="/imagenes/Captura de pantalla 2026-06-09 151924.png" width="640" /></a></div><br /><div><br /><br /></div><div>Bueno buscamos la ruta del reto y creamos el archivo presionando el botón y nos arroja lo siguiente</div><div><br /></div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-06-09 152157.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="340" data-original-width="830" height="164" src="/imagenes/Captura de pantalla 2026-06-09 152157.png" width="400" /></a></div><br />&nbsp;&nbsp;</div><div>Ahora vamos a ver los archivos de la carpeta y se ven así</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-06-09 152351.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="260" data-original-width="399" height="261" src="/imagenes/Captura de pantalla 2026-06-09 152351.png" width="400" /></a></div><br /><div>Ahora lo ejecutamos y nos arroja lo siguiente</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-06-09 152519.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="148" data-original-width="204" height="148" src="/imagenes/Captura de pantalla 2026-06-09 152519.png" width="204" /></a></div><div><br /></div>Bueno como pueden ver el reto asido superado y la clave que nos generó o que esta adentro del archivo es esta:<div><br /></div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-06-09 152707.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="60" data-original-width="504" height="76" src="/imagenes/Captura de pantalla 2026-06-09 152707.png" width="640" /></a></div><br /><br /></div><div>Bueno espero les haya gustado saludo Flamer y hasta la próxima</div><div><br /></div>