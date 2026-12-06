---
layout: post
title: "Remplazar string de un archivo ejecutable o binario en C++"
date: 2026-02-23
---

<div>Hola, amigos hoy les dejaré un código en c++ el cual remplazar un valor Spring por otro desde c++, ya que en JavaScript no pude hacerlo y no me quise complicar la vida lo realice en c++, este programa o ejercicio como lo quieran llamar primeramente lo mire de un amigo, no sé si fue necroxia u otro usuario del grupo crackslatinos no recuerdo quien, pero él lo realizo en aquel tiempo en vb6, pero como vb6 ya quedo para la historia yo lo realice en otro lenguaje.</div><div><br /></div><div>Nota:este programa no remplaza o lee valores Unicode</div><div><br /></div><div>bueno aquí una imagen del ejecutable que le vamos a remplazar el string, solo al darle clic nos muestra esto</div><div><div><br /></div><div>.<div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-02-23 142744.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="143" data-original-width="342" height="134" src="/imagenes/Captura de pantalla 2026-02-23 142744.png" width="320" /></a></div><br /></div><div>Bueno ahora abriremos el editor de c++ y pegamos el siguiente código</div><div>
  
<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">#include &lt;iostream&gt;
#include &lt;fstream&gt;
#include &lt;vector&gt;
#include &lt;algorithm&gt;

using namespace std;

int main()
{
    string ruta,buscar,reemplazar; //Evaluation  felicidade
    
    cout&lt;&lt;"Dame la ruta del archivo: ";
    cin&gt;&gt;ruta;
    
    cout&lt;&lt;"Dame el texto a buscar: ";
    cin&gt;&gt;buscar;
    
    cout&lt;&lt;"Dame el texto a remplazar, DEBE SER DE LA MISMA CANTIDAD DE CARACTERES: ";
    cin&gt;&gt;reemplazar;

    if (buscar.size() != reemplazar.size())
    {
        cout &lt;&lt; "Error: deben tener el mismo tamaño\n";
        return 1;
    }

    // Abrir archivo
    fstream file(ruta, ios::binary | ios::in | ios::out);

    if (!file)
    {
        cout &lt;&lt; "No se pudo abrir\n";
        return 1;
    }

    // Leer todo el archivo
    file.seekg(0, ios::end);
    streamsize size = file.tellg();
    file.seekg(0, ios::beg);

    vector&lt;char&gt; buffer(size);
    file.read(buffer.data(), size);

    // Buscar
    auto it = search(buffer.begin(), buffer.end(),
                     buscar.begin(), buscar.end());

    if (it == buffer.end())
	{
        cout &lt;&lt; "Texto no encontrado...Nota:Este programa no lee valores unicode\n";
        file.close();
        return 1;
    }

    // Calcular posición
    streamsize pos = distance(buffer.begin(), it);

    cout &lt;&lt; "Encontrado en: " &lt;&lt; pos &lt;&lt; endl;

    // Reemplazar en memoria
    for (size_t i = 0; i &lt; reemplazar.size(); i++)
    {
        buffer[pos + i] = reemplazar[i];
    }

    // Volver al inicio y escribir todo
    file.seekp(0, ios::beg);
    file.write(buffer.data(), size);

    file.close();

    cout &lt;&lt; "Reemplazo completado\n";

    return 0;
}
</code></pre></div>  
  
</div><div><br /></div><div>Damos compilar y ejecutar</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-02-23 143708.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="519" data-original-width="1104" height="300" src="/imagenes/Captura de pantalla 2026-02-23 143708.png" width="640" /></a></div><br /><div><br /></div><div><div>El ejecutable que tome como ejemplo es un crackme llamado <span style="color: red;">reverseMe.exe</span> y lo tengo en la misma carpeta donde tengo el código de este programa por esa razón solo puse su nombre y no toda una ruta.</div><div><br /></div><div><br /></div><div>La palabra a buscar es <span style="color: #2b00fe;">license </span>y la remplazaré por <span style="color: #2b00fe;">1234567 </span>y al hacerlo me muestra el mensaje que se realizó con éxito así que ahora ejecutamos el crackme y me muestra el siguiente mensaje</div></div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-02-23 144302.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="272" data-original-width="623" height="175" src="/imagenes/Captura de pantalla 2026-02-23 144302.png" width="400" /></a></div><div><br /></div>Bueno creo que eso es todo y espero les guste, otra cosa ya tengo la solución de ese crackme, es algo sencillo a ver si lo publico en el foro del hacker.net y en underc0de</div><div><br /></div><div>Nos vemos hasta la próxima Flamer y saludos a necroxia y a todos los Crackslatinos</div><div><br /></div><div><br /></div>