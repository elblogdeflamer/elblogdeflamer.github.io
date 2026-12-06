---
layout: post
title: "Codigo para poder descargar imagenes de instagram"
date: 2026-10-28
---

<div>Hola amigos hoy veremos un tema ya viejo que hace mucho lo trate, pero ahora vengo con otra versión más actualizada, aquí los temas que trate en el pasado</div><div><br /></div><div><a href="https://elblogdeflamer.blogspot.com/2021/11/descargar-todas-las-imagenes-de-una.html">https://elblogdeflamer.blogspot.com/2021/11/descargar-todas-las-imagenes-de-una.html</a><br /></div><div><br /></div><div><a href="https://elblogdeflamer.blogspot.com/2021/12/codigo-para-extraer-todos-los-link-de.html">https://elblogdeflamer.blogspot.com/2021/12/codigo-para-extraer-todos-los-link-de.html</a><br /></div><div><br /></div><div>Bueno pues un familiar me pregunto si servían los códigos para una cuenta de instagram, ya que quería descargar todas las imágenes de un perfil, así que me di a la tarea de buscarle, así que aquí se los muestro como lo hice.... NOTA: el perfil que mostraré continuación no es el que el quería, así que medí a la tarea de buscar uno de prueba, primero esto le pasaba a él, daba clic derecho ala imagen y después clic en guardar como y descargaba un archivo .HTML y no la imagen</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 064917.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="599" data-original-width="1046" height="183" src="/imagenes/Captura de pantalla 2026-10-28 064917.png" width="320" /></a></div><br /><div>Ahora como no se puede de esa forma, nosotros daremos clic derecho y después clic en inspeccionar</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 065240.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="834" data-original-width="948" height="282" src="/imagenes/Captura de pantalla 2026-10-28 065240.png" width="320" /></a></div><br /><div>Vemos que nos aparece un mensaje de advertencia</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 065438.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="356" data-original-width="1918" height="74" src="/imagenes/Captura de pantalla 2026-10-28 065438.png" width="400" /></a></div><br /><div><div>Nota: no peguen códigos de extraños en la consola y menos si están logueados, yo para este ejemplo estoy desde una ventana de incógnito y el perfil que estoy viendo es público</div><div><br /></div><div>Bueno como queremos las imágenes pondremos el siguiente código en la consola</div></div><div><br /></div><div>



<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">$$('img').forEach(img =&gt; console.log(img.src));
</code></pre></div>




</div><div>&nbsp;</div><div>Y miren lo que aparece en la consola</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 065917.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="755" data-original-width="1500" height="201" src="/imagenes/Captura de pantalla 2026-10-28 065917.png" width="400" /></a></div><div><br /></div>Ahora si lo quieren de una forma más simple o sencilla este es el código<div><br /></div><div>
  
  
  <div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">let nodos = document.getElementsByTagName("img");
for (let i = 0; i &lt; nodos.length; i++)
{
   console.log(nodos[i].src);
}
</code></pre></div>

  
  
  
  
  <br /><div>Y aparece lo mismo</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 070250.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="848" data-original-width="1737" height="195" src="/imagenes/Captura de pantalla 2026-10-28 070250.png" width="400" /></a></div><br /><div>Ahora si quieren saber todos los links de la página ponen este código</div><div><br /></div><div>
  
  
  <div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">console.log($$('a').map(a =&gt; a.href).join('\n'));
</code></pre></div>

  
  
  
  
  </div><div><br /></div><div>Y si quieren otra versión más entendible</div><div><br /></div><div>
  
  <div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">let nodos = document.getElementsByTagName("a");
for (let i = 0; i &lt; nodos.length; i++)
{
    console.log(nodos[i].href);
}
</code></pre></div>

  
  
  
  </div><div><br /></div><div>Y parece esto</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-28 070706.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="832" data-original-width="1473" height="226" src="/imagenes/Captura de pantalla 2026-10-28 070706.png" width="400" /></a></div><br /><div>Bueno creo que eso es todo saludos flamer y espero les sirva de algo</div><div><br /></div></div>