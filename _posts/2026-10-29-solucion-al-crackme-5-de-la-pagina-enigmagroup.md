---
layout: post
title: "Solucion Al Crackme 5 De La Pagina Enigmagroup"
date: 2026-10-29
---

<p>Hola amigos hoy veremos el crackme 5 de la antigua página de enigmagroup, así que primero miramos los string y para buscar el cartelito correcto y nos muestra esto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 132334.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="233" data-original-width="1070" height="88" src="/imagenes/Captura de pantalla 2026-10-29 132334.png" width="400" /></a></div><br /><p>Hay podemos ver el cartelito correcto y el incorrecto y si damos doble clic en el mensaje no manda a esta zona</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 132929.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="686" data-original-width="1425" height="193" src="/imagenes/Captura de pantalla 2026-10-29 132929.png" width="400" /></a></div><br /><p>Como pueden ver hay se miran los textos que mencione, así que si nos vamos más arriba miramos la API&nbsp; <span style="color: red;">vbaVarTstEq&nbsp; </span>que se encarga de comparar dos valores</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 133319.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="857" data-original-width="1413" height="243" src="/imagenes/Captura de pantalla 2026-10-29 133319.png" width="400" /></a></div><br /><p>Asi que ponemos el breakpoint en dicha API y damos ejecutar y nos pide el serial yo ingresare el que se mira en la imagen</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 133828.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="136" data-original-width="309" height="136" src="/imagenes/Captura de pantalla 2026-10-29 133828.png" width="309" /></a></div><br /><p>Se detiene justo en ese lugar que pusimos el breakpoint, de hay en adelante nos vamos traceando con F7 puro F7 hasta llegar a esta zona</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 134109.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="245" data-original-width="1128" height="88" src="/imagenes/Captura de pantalla 2026-10-29 134109.png" width="400" /></a></div><br /><p>En la imagen observamos que compara el serial que ingresamos con este:</p><p>"5A195-02D2D-05A2D-5A10E"</p><p>Si se fijan en el crackme no pudimos poner más de 4 dígitos en los campos de textos, así que buscaremos la API len que es la encargada de obtener el número de dígitos de un string así que escribimos len en módulos y aparecen 2, así que a las 2 les pongo un breakpoint</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 134820.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="162" data-original-width="945" height="69" src="/imagenes/Captura de pantalla 2026-10-29 134820.png" width="400" /></a></div><br /><p>Luego escribimos en los cuadros de texto y se detiene justo aquí</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 135354.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="716" data-original-width="1169" height="245" src="/imagenes/Captura de pantalla 2026-10-29 135354.png" width="400" /></a></div><br /><p>Yo ingresé 5 dígitos en el primer cuadro de texto y como vemos unas líneas abajo esta una comparación, compara EAX con 4, así que modificamos ese 4 con 7</p><p></p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 141319.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="419" data-original-width="1078" height="155" src="/imagenes/Captura de pantalla 2026-10-29 141319.png" width="400" /></a></div><br />&nbsp;<p></p><p>Ahora nos vamos traceando hasta la línea 0040352F antes de que se ejecute la API <span style="color: red;">rtcMidCharVar </span>que es la que recorta la cadena ingresada a 4 y es el valor que modificaremos en la línea&nbsp; 0040352F&nbsp; yo le pondré 7 también y quedara así</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 140201.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="518" data-original-width="1292" height="160" src="/imagenes/Captura de pantalla 2026-10-29 140201.png" width="400" /></a></div><br /><p>Ahora aguardamos los cambios para eso damos clic en parchear archivo</p><p><br /></p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 141703.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="743" data-original-width="1181" height="201" src="/imagenes/Captura de pantalla 2026-10-29 141703.png" width="320" /></a></div><p></p><p>Y renombramos el archivo como "app5_crack.exe" y ahora si ingresamos el valor de arriba y nos arroja el cartelito correcto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 142412.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="313" data-original-width="433" height="231" src="/imagenes/Captura de pantalla 2026-10-29 142412.png" width="320" /></a></div><br /><p>Bueno parece que aquí quedo resuelto, pero les cuento que yo creía eso, hasta otro día que no funciono el mismo serial y revise y era otro, así que se me prendió el foco y dije este crackme tiene que con la fecha así que busque en los módulos o en las APIs la encargada de eso y es la API <span style="color: #2b00fe;">GetDate </span>en el programa la muestra así <span style="color: red;">rtcGetDateVa</span>&nbsp; y ponemos un breakpoint en cada una para ver en cuál se detiene</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 143315.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="275" data-original-width="1050" height="105" src="/imagenes/Captura de pantalla 2026-10-29 143315.png" width="400" /></a></div><br /><p>Pero otra cosa para que funcione tiene que detener el crackme y volverlo a ejecutar y se detiene justo aquí</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 143520.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="749" data-original-width="1889" height="159" src="/imagenes/Captura de pantalla 2026-10-29 143520.png" width="400" /></a></div><br /><p>Como vemos en el FPU está la fecha solo le pedimos a Google que nos la dé y es</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 143845.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="300" data-original-width="712" height="169" src="/imagenes/Captura de pantalla 2026-10-29 143845.png" width="400" /></a></div><br /><p>Una cosa el programa lee la fecha en este formato 29/10/2026 y el primer dígito es un 2 y después que tiene el dígito este es multiplicado por 45 como en la imagen</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 144039.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="606" data-original-width="1919" height="126" src="/imagenes/Captura de pantalla 2026-10-29 144039.png" width="400" /></a></div><br /><p>Así que toma el 2 y lo multiplica por 45 y luego lo convierte a hexadecimal para después tomar el 9 y lo multiplica por 45... Ahora si se preguntan que pasa cuando se encuentra con la barra invertida "/" pues le cuento lo multiplica por 0 ..... aquí se muestra como toma la fecha</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 164050.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="334" data-original-width="968" height="138" src="/imagenes/Captura de pantalla 2026-10-29 164050.png" width="400" /></a></div><br /><p>Pero antes de que pregunte si es una barra invertida cada 2 dígitos que lee pone un guion "-"</p><p>ahora si el valor es 0 multiplica por 1 aquí les dejo una tabla</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Sin título.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="567" data-original-width="1021" height="223" src="/imagenes/Sin título.png" width="400" /></a></div><br /><p>Ahora yo le hice un keygen en JavaScript y HTML aquí el código</p><p>










</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Keygen Crackme 5 De EnigmaGroup...:::Flamer:::...&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Keygen Crackme 5 De EnigmaGroup ...:::Flamer:::...&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&lt;/label&gt;
&lt;input type="text" id="pass" size='40' style="background-color:Gray;color:white;text-align:center;"&gt;&lt;br&gt;&lt;br&gt;

&lt;input type="button"  value="Generar" onclick="genera()"&gt;
&lt;/center&gt;
&lt;script&gt;
function copiar1() 
{
   let c=document.getElementById('pass'); 
   navigator.clipboard.writeText(c.value);
}
//==================================================================================
function genera()
{ 
   let fecha=new Date();
   let dia=String(fecha.getDate()).padStart(2, '0');
   let mes=String(fecha.getMonth() + 1).padStart(2, '0');
   let año=fecha.getFullYear();
   let chafe=dia + "/" + mes + "/" + año; 
   
   let x,digi,pws="",mul,conta=0;
   
   for(x=0;x&lt;chafe.length;x++)
   {
      digi=chafe[x];
	  if(digi=="/")
	  {
	     mul=45*0;
		 
	  }
	  else if(digi=="0")
	  {
	     mul=45 * 1;
	  }
	  else 
	  {
	     mul=45 * parseInt(digi);
	  }
	  if(conta==2)
	  {
	     pws+="-";
	     conta=-1;
   	  }
		 
	   pws+=mul.toString(16);
	   conta++;
	  
   }
   document.getElementById("pass").value= pws.toUpperCase();
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>











<p></p><p>Aquí una imagen</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-10-29 150458.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="140" data-original-width="694" height="81" src="/imagenes/Captura de pantalla 2026-10-29 150458.png" width="400" /></a></div><p>Bueno amigos creo que eso es todo saludos Flamer y espero les guste</p>