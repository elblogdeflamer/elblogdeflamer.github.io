---
layout: post
title: "Crear formulario de acceso con captcha y PHP"
date: 2025-02-26
---

<p>Hola amigos hoy vamos a crear un formulario de acceso con captcha, es muy sensillo solo copean el codigo en bloc de notas y otra cosa deberan de tener instalado el XAMPP el cual trae el apache y php entre otras herramientas si no saben como instalarlo les dejo el link de como instalarlo en una publicacion anterior que hice</p><p><a href="https://elblogdeflamer.blogspot.com/2023/03/descargar-e-instalar-xampp-64-bits.html">https://elblogdeflamer.blogspot.com/2023/03/descargar-e-instalar-xampp-64-bits.html</a><br /></p><p>bueno ya instalado copeamos el siguiente codigo en el bloc de notas y lo aguardamos en la ubicacion</p><p>C:\xampp\htdocs</p><p>yo le puse como nombre hola.php y asi quedaria el codigo, otra cosa&nbsp; la clave del captcha para este codigo hola.php es esta siguiente...Nota mas abajo biene como obtener la clave</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/1.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="745" data-original-width="1073" height="268" src="/imagenes/1.png" width="386" /></a></div><br /><p><br /></p><pre class="prettyprint"><span style="color: blue;">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;login&lt;/title&gt;
&lt;script src="https://www.google.com/recaptcha/api.js" async defer&gt;&lt;/script&gt;'CAMPO OBLIGATORIO
&lt;/head&gt;
&lt;body&gt;
&lt;br&gt;&lt;br&gt;&lt;br&gt;
&lt;center&gt;
&lt;form action="login.php" method="post"&gt;
nombre:&lt;input type="text" value="" name="nom"&gt;&lt;br&gt;&lt;br&gt;
Contraseña:&lt;input type="text" value="" name="pass"&gt;&lt;br&gt;&lt;br&gt;
&lt;input type="submit" value="Entrar"&gt;
&lt;div class="g-recaptcha" data-sitekey="6Lcy0-IqAAAAAEsjwexDwAJ-1uucQYzgeTBT8JQ_"&gt;&lt;/div&gt;'AQUI LA CLAVE DEL CAPTCHA&lt;/form&gt;
&lt;/center&gt;
&lt;/body&gt;
&lt;/html&gt;</span></pre><p>y como ven el formulario manda la informacion a la pagina login.php y asi nos quedaria el codigo de este, otra cosa la clave para del captcha es esta</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/2.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="745" data-original-width="1073" height="272" src="/imagenes/2.png" width="392" /></a></div><br /><p><br /></p><p>
  
</p><pre class="prettyprint"><code class="js"><span style="color: blue;">
&lt;?php
$nombre=$_POST['nom'];
$contraseña=$_POST['pass'];
$ip=$_SERVER['REMOTE_ADDR'];
$captcha=$_POST['g-recaptcha-response'];
</span><span style="color: red;">$clavesecreta="</span><span style="color: #ff00fe;">6Lcy0-IqAAAAALro9NMrthncfLtOE0GyHh3gWrWK</span><span style="color: red;">";'AQUI LA CLAVE DEL CAPTCHA</span><span style="color: blue;">

$respuesta=file_get_contents("https://www.google.com/recaptcha/api/siteverify?secret=$clavesecreta&amp;response=$captcha&amp;remoteip=$ip");

$datos=json_decode($respuesta,TRUE);

if(!$datos['success'])
{
	echo "Error verificar captcha";
}
else
{
	if(empty($nombre) || empty($contraseña))
	{
		echo "Error campos vacios";
	}	
	else if($nombre=="Flamer" &amp;&amp; $contraseña=="123456789")
	{
		echo "Acceso Consedido";
	}	
	else
    {
		echo "Error de datos";
	}		
}	
?&gt;
</span></code></pre>
  
  
<p></p><p>asi se mira la pagina del hola.php</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/ggg.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="414" data-original-width="808" height="200" src="/imagenes/ggg.png" width="389" /></a></div><br /><p>ahora les dire como obtener las claves para la captcha nos iremos a esta pagina</p><p><a href="https://www.google.com/recaptcha/admin/create">https://www.google.com/recaptcha/admin/create</a><br /></p><p><br /></p><p>aqui nos aparecera lo siguiente</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/ggg.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="813" data-original-width="742" height="400" src="/imagenes/ggg.png" width="365" /></a></div><br /><p><br /></p><p>aqui ponen la etiqueta, el tipo y el dominio yo puse localhost y 127.0.0.1 por que estoy trabajando en mi propia maquina su su idea es poner la captcha en una pagina deberan poner el dominio hay en ese campo, bueno le dan en enviar y les aparesera las claves</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/ggg.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="745" data-original-width="1073" height="340" src="/imagenes/ggg.png" width="490" /></a></div>esas son las claves no deberan de compartirlas si piensan agragarlas en un sitio, yo las eliminare solo las hise para este texto asemos lo siguiente<div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/ggg.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="521" data-original-width="1073" height="197" src="/imagenes/ggg.png" width="407" /></a></div><br /><div><p>&nbsp;clic en configuraciones y despues clic en eliminar</p><p></p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/ggg.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="655" data-original-width="1877" height="196" src="/imagenes/ggg.png" width="560" /></a></div><br />&nbsp;<p></p><p>bueno yo ya las elimine, otra cosa las contraseña y el nombre deberian ir en la base de datos pero yo solo hice esto para el ejemplo...si hay errores por favor avisar</p><p><br /></p><p>bueno saludos y espero les halla gustado saludos flamer</p><p><br /></p></div>