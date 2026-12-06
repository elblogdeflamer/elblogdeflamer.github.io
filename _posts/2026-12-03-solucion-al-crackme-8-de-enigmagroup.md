---
layout: post
title: "Solucion al Crackme 8 De Enigmagroup"
date: 2026-12-03
---

<p>Hola amigos este es el tutorial para el crackme 8 de la que fue la página de enigmagroup, ya que el dominio en la actualidad son otros dueños, este está un poco difícil, ya que es por fuerza bruta, yo en su tiempo antes de que hubiera IA encontré un serial no me acuerdo como, pero tenía el serial aguardado junto con los crackmes y esta vez encontré otro con ChatGPT y otro con Claude en lo general son 3 seriales que tengo bueno empecemos, primero lo analizamos con Exeinfo PE</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 065147.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="260" data-original-width="546" height="190" src="/imagenes/Captura de pantalla 2026-12-03 065147.png" width="400" /></a></div><p>Y nos dice que esta empacado con UPX asi que lo desempacaremos com UPX -d&nbsp; asi</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 065322.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="427" data-original-width="903" height="189" src="/imagenes/Captura de pantalla 2026-12-03 065322.png" width="400" /></a></div><br /><p>Ahora si ya lo podemos abrir con x32dbg para después buscar en las string y no encontraremos nada de serial correcto y si ponemos un breakpoint en las APIs <span style="color: red;">strcmp </span>e ingresamos un nombre y un serial no se detiene... bueno parece que no hay como atacarlo pero observe una API la que imprime en pantalla la <span style="color: red;">printf </span>así que le puse un breakpoint en todas esas APIs así</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 070219.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="269" data-original-width="1049" height="103" src="/imagenes/Captura de pantalla 2026-12-03 070219.png" width="400" /></a></div><br /><p>Y ahora si lo ejecutamos y ponemos como nombre "polon" y serial "123456"</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 070452.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="318" data-original-width="802" height="159" src="/imagenes/Captura de pantalla 2026-12-03 070452.png" width="400" /></a></div><br /><p>Y se detiene en la linea&nbsp;00401DCA donde esta es la primera API&nbsp; de&nbsp;<span style="color: red;">sprintf</span>&nbsp;</p><p></p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 070629.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="769" data-original-width="1613" height="191" src="/imagenes/Captura de pantalla 2026-12-03 070629.png" width="400" /></a></div><br /><p></p><p>Desde ese punto no vamos traceando con F8 hasta la línea 00401E36.... Nota: las líneas de arriba nos las explicó, ya que solo recorre el serial que ingresamos e ir contando cuantos dígitos son....Bueno seguimos en la línea 00401E36 compara la longitud de nuestro serial con 8 esto quiere decir que el serial tiene 8 o más dígitos, del nombre no se mira que lo tome en cuenta así que deduzco que en el campo nombre puede ir cualquier valor solo importa el serial que ingresamos</p><p></p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 071259.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="796" data-original-width="1651" height="193" src="/imagenes/Captura de pantalla 2026-12-03 071259.png" width="400" /></a></div><br /><div>Así que nos seguimos traceando para ver a donde no lleva el RET</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 073610.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="742" data-original-width="1641" height="181" src="/imagenes/Captura de pantalla 2026-12-03 073610.png" width="400" /></a></div><div><div><br /></div><div><div>Así que ahora ingresaré un serial de 9 dígitos para ver si salta en la línea 00401D44 y si acepta más de 8 dígitos</div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 073305.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="364" data-original-width="1003" height="116" src="/imagenes/Captura de pantalla 2026-12-03 073305.png" width="320" /></a></div><br />&nbsp;<p></p><p>Y vemos lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 074044.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="801" data-original-width="1652" height="194" src="/imagenes/Captura de pantalla 2026-12-03 074044.png" width="400" /></a></div><br /><p>Ahora entraremos en el CALL de la linea&nbsp;00401D4C con F7 y miramos lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 074539.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="794" data-original-width="1622" height="196" src="/imagenes/Captura de pantalla 2026-12-03 074539.png" width="400" /></a></div><br /><p>Como vemos toma el primer dígito del serial que es 31 en hexadecimal para sumar EAX+EDX y como es la primera vuelta EAX vale cero y después le resta 20 que en decimal es 32 y queda 11 que en decimal es 17 y después toma el segundo dígito que es el número 2 que su valor ASCII es 32 en hexadecimal y lo suma con 11 en hexadecimal para después restarle 20 y así sucesivamente hasta llegar al último digito, al salir del ciclo vemos que compara el resultado con 20A</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 075926.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="849" data-original-width="1346" height="253" src="/imagenes/Captura de pantalla 2026-12-03 075926.png" width="400" /></a></div><br /><p>Como vemos esta es la segunda parte de la generación del serial la primera era que tenía que ser mayor o igual a 8 dígitos, asi que modificamos la bandera ZF a 0 para que no salte en la línea 00401D53 y seguir traceando</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 080518.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="773" data-original-width="1815" height="170" src="/imagenes/Captura de pantalla 2026-12-03 080518.png" width="400" /></a></div><br /><p>Asi que seguimos y entramos al CALL de la linea&nbsp;00401D5B con F7 y vemos lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 080922.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="788" data-original-width="1652" height="191" src="/imagenes/Captura de pantalla 2026-12-03 080922.png" width="400" /></a></div><br /><p>Vemos que toma el dígito 1 que su valor ASCII en hexadecimal es 31 después le resta 20 y queda 11 para después dividirlo entre 100 y multiplica con el resultado anterior, pero como es la primera vuelta del ciclo no hay resultado anterior así que queda 0.17</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 081340.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="743" data-original-width="714" height="320" src="/imagenes/Captura de pantalla 2026-12-03 081340.png" width="308" /></a></div><br /><p>Así que toma el segundo dígito que es el 2 donde su valor ASCII es 32 en hexadecimal y le resta 20 para después multiplicarlo por el resultado anterior y así sucesivamente una vuelta divide entre 100 la otra no, pero si multiplica por el resultado anterior y después al final compara el resultado con 112000.06363392</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 081932.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="791" data-original-width="1904" height="166" src="/imagenes/Captura de pantalla 2026-12-03 081932.png" width="400" /></a></div><br /><p>Al parecer este reto se resuelve por fuerza bruta asi que yo hice un programa pero no encontré ningún serial solo use uno que ya tenía con los crackmes de enigmagroup, pero les cuento que este programa lo subí a ChatGPT y a Claude y me dieron un serial cada uno este es el programa</p><p>
  









</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;BruteForce Crackme 7 De EnigmaGroup  ...:::Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;BruteForce Crackme 7 De EnigmaGroup  ...:::Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&lt;/label&gt;
&lt;input type="text" id="pass" size='50' value="!!!!!!!!!!" style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="button"  value="Generar" onclick="genera()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;textarea cols="80" rows="20" id="log"&gt;&lt;/textarea&gt;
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
   let pws=document.getElementById("pass").value;
   let x,digi,suma1=0,suma2=1,op=0;
   
   for(x=0;x&lt;pws.length;x++)
   {
      digi=pws[x].charCodeAt(0) - 32;
      suma1+=digi;
	  
      if(op==0)
      {
	  digi=digi/100;
	  suma2=suma2*digi;
	  op++;
      }
      else
      {
          suma2=suma2*digi;
	  op=0;
      }
   }
   
   if(suma1==522 &amp;&amp; suma2==112000.06363392)
   {
      document.getElementById("log").value="Los Valores Son Correcto";
   }
   else
   {
      document.getElementById("log").value="El primer valor debe de ser 522 y Tu Valor Fue: " + suma1 + "\n\n" + "El Segudo Valor Tiene Que Ser 112000 y Fue:" + suma2;
   }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;

</code></pre></div>




















<p></p><p>Si lo quieren probar solo copean y pegan en el bloc de notas como "fuerza.html" aqui una foto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 082729.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="499" data-original-width="1022" height="156" src="/imagenes/Captura de pantalla 2026-12-03 082729.png" width="320" /></a></div><div><br /></div>Aqui mis seriales&nbsp;</div><div><br /></div><div>El mio&nbsp; &nbsp;&nbsp;<span style="color: red;">+"9%9*I;``iyo'</span><br /><p>El de chatgpt&nbsp; &nbsp;&nbsp;<span style="color: red;">iL0"PRMyoCI</span></p><p>El de claude&nbsp; &nbsp; <span style="color: red;">&nbsp;rtybPio!</span></p><p>Aqui una foto cuando ingresamos uno de los seriales</p><p></p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-03 083114.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="349" data-original-width="815" height="171" src="/imagenes/Captura de pantalla 2026-12-03 083114.png" width="400" /></a></div><p><br /></p>Bueno espero les haya gustado saludos Flamer</div></div></div><div><br /></div>