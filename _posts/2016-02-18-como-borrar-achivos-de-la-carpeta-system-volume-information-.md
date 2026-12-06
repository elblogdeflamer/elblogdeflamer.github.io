---
layout: post
title: "Como Borrar Achivos De La Carpeta System Volume Information De Mi USB"
date: 2016-02-18
tags: ["2016"]
---

Hola amigos hoy les traigo un nuevo tutoríal en el cual explicare como borrar archivos almacenados en la carpeta&nbsp;<span style="background-color: white;"><span style="color: blue;">System Volume Information</span></span> de nuestras USB.<br />
<br />
Esta carpeta viene por defecto y se vuelve a crear cuando formateamos nuestra USB, hay mucha gente que se asusta por no poder borrar archivos que están hay almacenados en esta carpeta y por otra parte es un buen escondite de malwares.<br />
<br />
Primeramente empezare mostrando les mi USB<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="165" src="/imagenes/pop.png" width="400" /></a></div>
<br />
Como ven esta es la carpeta que les mencionaba marcada con rojo, a se me olvidaba esta carpeta viene oculta, así que para poder verla se tendrán que ir al símbolo del sistema y teclear este comando:<br />
<blockquote class="tr_bq">
<span style="background-color: white;"><b>attrib -s -h -r /s /d</b></span></blockquote>
Yo aquí ya tengo visible la carpeta, ahora le doy doble clic y como verán &nbsp;yo e agregado 3 archivos para el tutorial<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="100" src="/imagenes/pop.png" width="400" /></a></div>
<br />
Ahora si ustedes hacen una prueba verán que estos archivos se pueden ejecutar, pero no se pueden borrar así nada mas dando clic derecho y luego eliminar.<br />
<br />
NOTA:el archivo marcado con rojo ese no se puede eliminar, viene por defecto con la carpeta<br />
<br />
Ahora para poder borrar esos archivos o virus almacenados en dicha carpeta usaremos una herramienta gratuita llamada&nbsp;<span style="color: blue;"><b>Cleaner</b></span>&nbsp; la pueden descargar desde su pagina oficial:<br />
<br />
<a href="https://www.piriform.com/ccleaner">https://www.piriform.com/ccleaner</a><br />
<br />
nosotros descargaremos la versión gratuita<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="231" src="/imagenes/pop.png" width="400" /></a></div>
<br />
ya que la hallamos descargado la instalaremos.<br />
<br />
NOTA:aquí en este tutorial yo no voy a enseñar como instalarla por que se aria mas largo el tema.<br />
<br />
ahora ya que tenemos instalada la aplicación la abrimos y nos vamos hasta donde dice <span style="color: red;">Herramientas</span> y luego damos clic en <span style="background-color: white;"><span style="color: red;">Analizador De Disco </span>como se muestra en la imagen</span><br />
<span style="background-color: white;"><br /></span>
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="400" src="/imagenes/pop.png" width="293" /></a></div>
<span style="background-color: white;"><br /></span>
Ya que estamos aquí marcaremos la opción de <span style="color: red;">Todo</span> y seleccionaremos nuestra USB como se muestra en la imagen, OJO si se encuentra la unidad C:\ como marcada desmarquen la ya que en este tutorial no la usaremos ya que solo nos interesa nuestra USB<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="270" src="/imagenes/pop.png" width="400" /></a></div>
Ahora daremos clic en Analizar y nos muestra lo siguiente<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="206" src="/imagenes/pop.png" width="400" /></a></div>
<br />
Como ven nos muestra todos los archivos de nuestra USB, así que marcaremos todos aquellos archivos que se encuentren en la carpeta&nbsp;<span style="background-color: white; color: blue;">System Volume Information &nbsp;</span><span style="background-color: white;">como se muestra en la imagen siguiente</span><br />
<span style="background-color: white;"><br /></span>
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="132" src="/imagenes/pop.png" width="400" /></a></div>
<span style="background-color: white;"><br /></span>
<span style="background-color: white;">Ahora que los tenemos seleccionados daremos clic derecho y <span style="color: blue;">Eliminar Archivos&nbsp;</span></span><span style="color: blue;">Seleccionados</span><br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="251" src="/imagenes/pop.png" width="400" /></a></div>
<br />
y automáticamente se eliminaran los archivos de la carpeta&nbsp;<span style="background-color: white; color: blue;">System Volume Information</span><br />
<br />
ahora les mostrare mi USB<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/pop.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="221" src="/imagenes/pop.png" width="400" /></a></div>
<br />
<br />
como ven ya no están los archivos<br />
<br />
bueno amigos eso es todo saludos Flamer<br />
<br />
<br />
<br />