---
layout: post
title: "Solucion Del Crackme 6 De RogerFm.Net"
date: 2026-05-30
---

<div>Hola amigos hoy traigo la solución del crackme 6 de la página rogerfm.net, una cosa este reto yo lo resolví con fuerza bruta no encontré otro remedio y lo hice usando Python, solo subi una version en javascript y que me lo pasara a ese lenguaje, pero como yo casi no se Python le pedí ayuda a chatgpt y si se preguntan por qué use Python esta ves, es simple me di cuenta que este lenguaje es más rápido para este tipo de cosas me refiero a la fuerza bruta en JavaScript es más lento y no maneja valores correctos de 32 bits al igual que el registro EAX y en JavaScript los números son tipo Number (doble precisión IEEE-754 de 64 bits), no registros de 32 bits.</div><div><br /></div><div>aqui una foto del reto</div><div><br /></div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-05-30 142326.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="155" data-original-width="323" height="154" src="/imagenes/Captura de pantalla 2026-05-30 142326.png" width="320" /></a></div><br /><div><br /></div><div>como aqui no pongo ensamblador les dejare una version en javascript de lo que hace</div><div><br /></div><div>

<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">   let valor = "CBDF9912"; 
   let mul = 1;
   let pass = document.getElementById("pass").value;

   for(let x=0; x&lt;5; x++)
   {
      let d = pass.charCodeAt(x);
      mul = Math.imul(d, mul);
   }

   for(let x=0; x&lt;5; x++)
   {
      let d = pass.charCodeAt(x);
      mul = Math.imul((mul + d) | 0, d);
   }

   let caden = (mul &gt;&gt;&gt; 0).toString(16).toUpperCase();

   if(caden === valor)
   {
      alert("Correcto Felicidades");
   }
   else
   {
      alert("Valor Incorrecto");
   }
</code></pre></div>
  
  
  


</div><div><br /></div><div><div>Lo que hace el código en el primer bucle es tomar el primer carácter, lo convierte a su valor ASCII y lo multiplica por el segundo digito(de su valor ASCII y así) y el resultado lo multiplica por el tercero y el resultado por el siguiente digito y así seguidamente hasta llegar al dígito 5.</div><div><br /></div><div>después en el siguiente bucle toma el primer dígito y hace lo mismo lo multiplica por cada uno, pero con la diferencia que esta vez los suma(por su valor ASCII) primero antes de multiplicarlos.</div></div><div><br /></div><div>Bueno aquí el código en python de la fuerza bruta</div><div><br /></div><div>


<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">import itertools
import string

chars = string.ascii_letters + string.digits

def ciclon(passwd):

    a,b,c,d,e = [ord(x) for x in passwd]

    eax = a

    eax = (eax * b) &amp; 0xFFFFFFFF
    eax = (eax * c) &amp; 0xFFFFFFFF
    eax = (eax * d) &amp; 0xFFFFFFFF
    eax = (eax * e) &amp; 0xFFFFFFFF

    for x in (a,b,c,d,e):
        eax = ((eax + x) * x) &amp; 0xFFFFFFFF

    return eax == 0xCBDF9912, eax

for p in itertools.product(chars, repeat=5):

    passwd = ''.join(p)

    ok, mul = ciclon(passwd)

    if ok:

        print("ENCONTRADO")
        print("PASS:", passwd)
        print("VALOR:", hex(mul))

        break
</code></pre></div>  
  



</div><div><br /></div><div>aqui una foto del resultado&nbsp;</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-05-30 140335.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="353" data-original-width="910" height="248" src="/imagenes/Captura de pantalla 2026-05-30 140335.png" width="640" /></a></div><br /><div><br /></div><div>como ven la clave es&nbsp;PSsKv</div><div><br /></div><div>y aqui una foto del crackme con la clave correcta</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-05-30 144848.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="309" data-original-width="391" height="253" src="/imagenes/Captura de pantalla 2026-05-30 144848.png" width="320" /></a></div><br /><div>Bueno saludos Flamer y espero les guste, otra cosa este reto ya lo había resuelto yo pero esta ves no me acorde como y lo hice así</div><div><br /></div><div><br /></div><div><br /></div>