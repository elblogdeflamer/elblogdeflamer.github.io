---
layout: post
title: "Programa En Html y JavaScript Que Lee Los String De Un Ejecutable"
date: 2026-05-02
---

<p>Hola amigos hoy les dejaré un simple programa que muestra los String de un ejecutable, no lo he probado con imágenes u otros archivos pero debe de funcionar.</p><p>Nota: no lee Unicode así que no esperen todos los String</p><p>aquí una foto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-05-02 150725.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="650" data-original-width="856" height="304" src="/imagenes/Captura de pantalla 2026-05-02 150725.png" width="400" /></a></div><br /><p>Ahora lo probaremos con el crackme 12 de&nbsp;ShoulcK y me muestra lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-05-02 150932.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="583" data-original-width="842" height="278" src="/imagenes/Captura de pantalla 2026-05-02 150932.png" width="400" /></a></div><br /><p>Bueno aquí les dejó el código, si lo quieren probar solo copean y pegan en el bloc de notas y aguardan como extractor.hta por otro lado estoy en el crackme 6 de Rogerfm así que creo que será el siguiente tema y después veré este crackme u otro</p><p>
  
  
</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Extractor de Strings&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;center&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="file" id="ruta" size="50"&gt;&lt;br&gt;&lt;br&gt;
&lt;button onclick="extraer()"&gt;Extraer Strings&lt;/button&gt;
&lt;br&gt;&lt;br&gt;
&lt;textarea id="log" cols="80" rows="25"&gt;&lt;/textarea&gt;
&lt;/center&gt;
&lt;script&gt;
function extraer()
{
    var fso = new ActiveXObject("Scripting.FileSystemObject");
    var archivo = fso.OpenTextFile(document.getElementById("ruta").value, 1, false);

    var contenido = archivo.ReadAll();
    archivo.Close();

    var resultado = "";
    var actual = "";

    for (var i = 0; i &lt; contenido.length; i++)
    {
        var c = contenido.charCodeAt(i);

        // rango ASCII imprimible
        if (c &gt;= 32 &amp;&amp; c &lt;= 126)
        {
            actual += String.fromCharCode(c);
        }
        else
        {
            if (actual.length &gt;= 4) // mínimo tamaño
            {
                resultado += actual + "\n";
            }
            actual = "";
        }
    }
    document.getElementById("log").value = resultado;
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>  
  
  
  
  
  
  &nbsp;<p></p><p>Bueno creo que eso es todo espero les guste, ya lo prevé con un archivo ZIP asiendo este escrito lo intente y medio lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-05-02 152304.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="631" data-original-width="883" height="286" src="/imagenes/Captura de pantalla 2026-05-02 152304.png" width="400" /></a></div><p>Resulta que al final del texto me muestra los archivos en listados del archivo ZIP bueno, saludos Flamer y espero les sirva a alguien</p><p>&nbsp;</p>