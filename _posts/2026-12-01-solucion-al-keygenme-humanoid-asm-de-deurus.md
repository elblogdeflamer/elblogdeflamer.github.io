---
layout: post
title: "Solucion al KeygenME HuMaNoId ASM De deurus"
date: 2026-12-01
---

<div>Hola amigos hoy veremos el KeygenME HuMaNoId ASM de deurus es algo sencillo, pero divertido para los que recién inician en este mundo de la ingeniería inversa.... Así que primero le pasamos el Exeinfo PE y nos dice que está hecho en MASM o sea en ensamblador y no está empacado</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 130252.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="256" data-original-width="542" height="151" src="/imagenes/Captura de pantalla 2026-12-01 130252.png" width="320" /></a></div><br /><div>Ahora lo abriremos con el x32dbg y buscamos en los string el mensaje correcto y observamos lo siguiente</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 130707.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="302" data-original-width="1360" height="89" src="/imagenes/Captura de pantalla 2026-12-01 130707.png" width="400" /></a></div><br /><div>Se miran 3 cadenas string, también el mensaje correcto good boy, el mínimo que es de 3 dígitos y el separador de un guion - eso no lo dije en la imagen se me paso...así que damos doble clic al mensaje correcto y nos lleva a esta zona</div><div><br /></div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 131245.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="864" data-original-width="1558" height="221" src="/imagenes/Captura de pantalla 2026-12-01 131245.png" width="400" /></a></div><br />Nos iremos hasta la linea&nbsp;004010E1 y ponemos un breakpoint</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 131812.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="841" data-original-width="1577" height="214" src="/imagenes/Captura de pantalla 2026-12-01 131812.png" width="400" /></a></div><br /><div>Hay vemos que pregunta si es menor o igual a 2 para saltar y arriba de esa linea esta la API&nbsp;GetDlgItemTextA que es la encargada de tomar un valor string en este caso el nombre que ingresamos y pregunta si es menor o igual a 2 para saltar, asi que el nombre tiene que ser mayor o igual a 3 para que siga...Asi que lo ejecutamos y yo ingresare "polon" como nombre y serial "123456"</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 132203.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="174" data-original-width="299" height="174" src="/imagenes/Captura de pantalla 2026-12-01 132203.png" width="299" /></a></div><br /><div>Damos clic en el boton y se detiene justo donde le indicamos, asi que nos vamos traceando y caemos en un ciclo que es este&nbsp;</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 132543.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="875" data-original-width="1791" height="195" src="/imagenes/Captura de pantalla 2026-12-01 132543.png" width="400" /></a></div><br /><div>Como podemos ver lo que hace este ciclo con ese pedazo de código preguntar si hay minúsculas para convertirlas a mayusculas, pueden ver en el DUMP de la imagen como que da el nombre de "polon" así que seguimos ya tenemos una parte de como se genera el serial, y ahora nos vamos traceando hasta la línea 0040112E</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 133141.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="833" data-original-width="1895" height="176" src="/imagenes/Captura de pantalla 2026-12-01 133141.png" width="400" /></a></div><br /><div>Como vemos toma el primer dígito que es la P y lo busca en la cadena que está en el registro EDI y nos da la posición en el registro ECX que nos dio 1A pero le resto 1 en la línea 00401133 y quedo 19 el registro ECX en hexadecimal</div><br /><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 133706.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="844" data-original-width="1776" height="190" src="/imagenes/Captura de pantalla 2026-12-01 133706.png" width="400" /></a></div><br /></div><div><br /></div><div>después líneas más abajo busca la posición 19 en la cadena de la imagen o está mejor dicho "AHyukjsdfkjsdfnPQU5xWERY67345aq9nFyR" ---cadena 1</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 134140.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="905" data-original-width="1748" height="208" src="/imagenes/Captura de pantalla 2026-12-01 134140.png" width="400" /></a></div><br /><div>Y nos da 7 y en la línea 00401160 más abajo lo almacena en una posición de memoria</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 135220.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="411" data-original-width="789" height="209" src="/imagenes/Captura de pantalla 2026-12-01 135220.png" width="400" /></a></div><br /><div><br /></div><div><br /></div><div><div>Luego toma la O y la busca en la cadena madre</div><div><br /></div><div>"0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ" ----cadena madre</div><div><br /></div><div>y ECX toma la posición para luego buscar esa misma posición en la cadena 2</div><div><br /></div><div>"o3zYzaI1982Tv2FasgjkkjhkjlJt5Dpe32Ax" ----cadena 2</div><div><br /></div><div>y seguimos trasenado y observamos que primero toma el primer dígito del nombre para luego buscar en la cadena madre la posición de ese dígito para después buscar en la cadena 1 el dígito de dicha posición y lo almacena en memoria para después tomar el segundo dígito y lo busca en la cadena madre y retorna la posición para después buscar en la cadena 2 el dígito de esa posición para almacenarlo en memoria y luego toma el dígito 3 lo busca en la cadena madre y, ya que tiene la posición lo busca en la cadena 1 y así sucesivamente...a ver si me entendieron o yo me enrede jajajaja</div></div><div><br /></div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 140338.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="729" data-original-width="1482" height="196" src="/imagenes/Captura de pantalla 2026-12-01 140338.png" width="400" /></a></div><br />&nbsp; &nbsp;</div><div>Bueno ahora ya sabemos qué valor nos queda después líneas más abajo está una serie de operaciones estas</div><div><br /></div><div>








<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">0040117E | 0FB606                   | movzx eax,byte ptr ds:[esi]                       |
00401181 | 33C2                     | xor eax,edx                                       |
00401183 | C1E0 0A                  | shl eax,A                                         |
00401186 | 35 F7D04E0A              | xor eax,A4ED0F7                                   |
0040118B | 2D 9A020000              | sub eax,29A                                       |
00401190 | 03D8                     | add ebx,eax                                       |
00401192 | 46                       | inc esi                                           |
00401193 | 803E 00                  | cmp byte ptr ds:[esi],0                           |
00401196 | 75 E6                    | jne keygenme.40117E                               |
</code></pre></div>






















</div><div><br /></div><div>Aquí toma el primer dígito que es la P y hace un desplazamiento de bits a la izquierda, pero ojo aquí vemos que toma la Q</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 141730.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="798" data-original-width="1765" height="181" src="/imagenes/Captura de pantalla 2026-12-01 141730.png" width="400" /></a></div><br /><div><div>Y seguimos traceando para ver que sucede y vemos que se regresa en la línea 004011FB hay un salto JMP asía arriba o sea que da 2 vueltas y ahora toma el dígito 1 que es la P y busca en la posición en la cadena madre y para luego tomar esa posición y buscarla en la cadena 2 es al revés ahora&nbsp;</div><div><br /></div><div>digito 1 busca en la cadena madre la posición y en la cadena 2 el valor de esa posición</div><div>digito 2 busca en la cadena madre la posición y en la cadena 1 el valor de esa posición</div><div>digito 3 busca en la cadena madre la posición y en la cadena 2 el valor de esa posición</div><div>digito 4 busca en la cadena madre la posición y en la cadena 1 el valor de esa posición&nbsp;</div><div><br /></div><div>y el valor que nos queda es este</div></div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 142448.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="760" data-original-width="1122" height="271" src="/imagenes/Captura de pantalla 2026-12-01 142448.png" width="400" /></a></div><br /><div>Y ahora vemos en la foto que si toma la P</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 142618.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="824" data-original-width="1643" height="200" src="/imagenes/Captura de pantalla 2026-12-01 142618.png" width="400" /></a></div><br /><div><div>Así que nos vamos al desplazamiento de bits este agrega 10 ceros ala izquierda si 50 vale&nbsp;</div><div><br /></div><div>50--------0101 0000</div><div>14000---0101 0000 0000 0000 00</div><div><br /></div><div>Bueno las siguientes líneas es un xor con A4ED0F7 que en decimal es 172937463, después una resta de 666 y luego suma EBX con EAX y se repite el ciclo con la cantidad de dígitos del campo nombre para a después concatenar el resultado&nbsp;</div><div><br /></div><div>l6j6k&nbsp;</div><div><br /></div><div>con el resultado de las operaciones anteriores con un guion.... Bueno ahora les muestro mi keygen en JavaScript y HTML si lo quieren probar solo copean, pegan en el bloc de notas y aguardan como keygen.html</div></div><div><br /></div><div>




<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Keygen Del KeygenME De deurus  ...:::Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Keygen Del KeygenME De deurus  ...:::Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Nombre:&lt;/label&gt;
&lt;input type="text" id="nom" size='30' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar1()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&lt;/label&gt;
&lt;input type="text" id="pass" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;
&lt;input type="button" value="Copy" onclick="copiar2()"&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="button"  value="Generar" onclick="genera()"&gt;
&lt;/center&gt;
&lt;script&gt;
function copiar1() 
{
   let c=document.getElementById('nom'); 
   navigator.clipboard.writeText(c.value);
}
//==================================================================================
function copiar2() 
{
   let c=document.getElementById('pass'); 
   navigator.clipboard.writeText(c.value);
}
//==================================================================================
function genera()
{ 
   let nombre=document.getElementById("nom").value;
   let cadena1="0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ";
   let cadena2="AHyukjsdfkjsdfnPQU5xWERY67345aq9nFyR";
   let cadena3="o3zYzaI1982Tv2FasgjkkjhkjlJt5Dpe32Ax";
   let x,digi,posi,sig=0,clave1="",clave2,eax,ebx=0;
   
   if(nombre.length&gt;2)
   {
      nombre=nombre.toUpperCase();
   
      for(x=0;x&lt;nombre.length;x++)
      {
         digi=nombre[x];
	 posi=cadena1.indexOf(digi);
	 if(sig==0)
	 {
	    clave1+=cadena3[posi];
	    sig++;
	 }
	 else
	 {
	     clave1+=cadena2[posi];
	     sig=0;
	 }
      }
   
      for(x=0;x&lt;nombre.length;x++)
      {
         eax=nombre[x].charCodeAt(0);
	 eax = (eax &lt;&lt; (10 &amp; 0x1F)) &gt;&gt;&gt; 0;
	 eax = eax ^ 172937463;
	 eax = eax - 666;
	 ebx = ebx + eax;
      }
	  document.getElementById("pass").value=clave1 + "-" + ebx;
   } 
   else
   {
      alert("Error Ingresa Un Nombre Mayor a 2 Digitos");
   }
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;

</code></pre></div>








</div><div><br /></div><div>Aqui una foto</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 143840.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="220" data-original-width="967" height="91" src="/imagenes/Captura de pantalla 2026-12-01 143840.png" width="400" /></a></div><br /><div>Asi que ingresamos los datos y nos arroja esto</div><div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-12-01 143957.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="323" data-original-width="436" height="237" src="/imagenes/Captura de pantalla 2026-12-01 143957.png" width="320" /></a></div><br /><div>Bueno eso es todo por hoy saludos Flamer y espero me hayan entendido y les haya gustado</div>