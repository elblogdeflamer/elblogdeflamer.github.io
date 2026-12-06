---
layout: post
title: "Reto En JavaScript CTCrackMe_CronuX"
date: 2025-12-28
---

<p>Hola amigos hoy no vengo con un generador de claves sino con un reto en javascript es del reto de cronux yo encontre el serial para mi nick que es flamer que es este:</p><p>nombre= flamer</p><p>serial=999999:</p><p>y si se preguntan por que no le hice un keygen, es por que se me hiso dificil ya que no soy tan bueno lo reconosco en fin....pero tambien se me hizo entretenido que ustedes miren el funcionamiento del codigo y a ver si encuentran un serial para su nombre o nick no solamente entregar todo yo y sin&nbsp;participar ustedes aqui les dejo una foto del reto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/1.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="281" data-original-width="693" height="163" src="/imagenes/1.png" width="400" /></a></div><br /><p>aqui el codigo solo copean y pegan en el bloc de notas y aguardan con el nombre "reto cronux.html"</p>
<p>

</p><div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Reto En JavaScript CTCrackMe_CronuX&lt;/title&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;center&gt;
&lt;marquee style="font-size:30;color:yellow;"&gt;Reto En JavaScript Del CTCrackMe_CronuX&lt;/marquee&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Nombre:&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="nick" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;&lt;br&gt;&lt;br&gt;
&lt;label style="color:white;"&gt;Serial:&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&amp;nbsp&lt;/label&gt;
&lt;input type="text" id="pass" size='50' style="background-color:Gray;color:white;text-align:center;"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="button" id="102" value="Vericar" onclick="Verificar()"&gt;
&lt;input type="button" id="104" value="Limpiar" onclick="limpia()"&gt;&lt;br&gt;&lt;br&gt;
&lt;div id="log" style="font-size:40;color:red;"&gt;No Registrado&lt;/div&gt;
&lt;/center&gt;
&lt;script&gt;
function limpia()
{
   document.getElementById("nick").value="";
   document.getElementById("pass").value="";
}
function Verificar()
{   
 let nom=document.getElementById("nick").value.toString();
 let serial=document.getElementById("pass").value.toString();
 let suma1=0,suma2=0,s0=0,ps=""; 
 nom=cifrado(nom);
 serial=cifrado(serial);
 
 suma1=suma(nom);
 suma2=suma(serial);
 
 s0=suma1 + suma2;
 s1=suma1 * nom.length;
 s2=s0 * serial.length;
 
 ps=(s1 ^ s2).toString(16); 
 if(ps.substr(-2)=="9f")
 {
    document.getElementById("log").innerHTML="REGISTRADO";
    document.getElementById("log").style.color="Lime";
 }
 else 
 {
    alert("Sigue Intentandolo");
    document.getElementById("log").innerHTML="No Registrado";
    document.getElementById("log").style.color="red";
 }
}
function suma(s)
{
   let x,digi="",d=0,ss=0;
   
   for(x=0;x&lt;s.length;x++)
   {
      digi=s.substr(x,1);
      d=digi.charCodeAt(0);
      ss+=d;	  
   }
   return ss;
}
function cifrado(cadena)
{ 
    let x,digi="",d=0,clave="";
 
    for(x=0;x&lt;cadena.length;x++)
    {
       digi=cadena.substr(x,1);
       d=digi.charCodeAt(0);
       if(d&gt;=65)
       {
          if(d&lt;=90)
          {
             d+=13;
 	     if(d&gt;=90)
	     {
  	        d-=26
	     }
	  }
	  else if(d&gt;=97)
	  {
	     if(d&lt;=122)
	     {
	        d-=13;
		if(d&lt;97)
		{
		   d+=26;
		}
	     }
	  }
       }
	   clave+=String.fromCharCode(d);
   }
   return clave;   
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;

</pre></div>
<p></p><div><br /></div>bueno espero y se diviertan felices fiestas saludos Flamer y aqui una foto de mi solucion<div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/1.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="271" data-original-width="656" height="165" src="/imagenes/1.png" width="400" /></a></div><br /><div><div><br /></div><div><br /></div></div>