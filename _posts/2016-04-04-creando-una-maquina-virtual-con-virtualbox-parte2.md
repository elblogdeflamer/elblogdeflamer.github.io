---
layout: post
title: "Creando Una Maquina Virtual Con VirtualBox  [Parte2]"
date: 2016-04-04
tags: ["2016"]
---

Hola amigos en esta segunda parte instalaremos el windows xp SP3 en nuestra maquina virtual, para eso iniciamos nuestra maquina virtual dando clic en iniciar<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="240" src="/imagenes/polo.png" width="320" /></a></div>
<br />
ahora ya que la hemos iniciado daremos clic en: Dispositivos--Unidades Ópticas--Choose Disk Image<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="251" src="/imagenes/polo.png" width="400" /></a></div>
<span style="color: red;"><br /></span>
<span style="color: red;">Nota 1:</span> Yo instalare windows xp sp3 desde un archivo imagen, pero también pueden insertar un cd en las unidades señaladas<br />
<br />
<span style="color: red;">Nota 2:</span> Yo no subiré el archivo imagen ustedes tendrán que buscar su copia del windows xp o cualquier otro sistema que quieran instalar<br />
<br />
<br />
Ahora ya que elegimos nuestro archivo imagen reiniciaremos la maquina virtual así<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="210" src="/imagenes/polo.png" width="320" /></a></div>
<br />
y acto seguido empezara la instalación de nuestro sistema<br />
<br />
<span style="color: red;">Nota:</span> El proceso de la instalación del windows xp me lo brincare, ya que si no el tutorial se aria mas largo y no voy a enseñar como instalar windows xp<br />
<br />
<br />
Bueno ahora que ya tenemos el windows xp instalado pasaremos a compartir una carpeta con la maquina anfitrión, para eso tendremos que instalar el Guest edditions, para eso daremos clic en Dispositivos---Insertar imagen de CD de las&lt;&lt;Guest edditions&gt;&gt;<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="201" src="/imagenes/polo.png" width="320" /></a></div>
<br />
ahora en la siguiente ventana solo daremos next<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/p1.bmp" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="254" src="/imagenes/p1.bmp" width="320" /></a></div>
<br />
<br />
de nuevo daremos next<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/p2.bmp" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="251" src="/imagenes/p2.bmp" width="320" /></a></div>
<br />
<br />
ahora daremos clic al botón Install y esperamos un momento<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/p3.bmp" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="245" src="/imagenes/p3.bmp" width="320" /></a></div>
<br />
<br />
y por ultimo daremos clic en finish, en donde se reiniciar la maquina virtual para que se efectúen los cambios<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/p4.bmp" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="248" src="/imagenes/p4.bmp" width="320" /></a></div>
<br />
<br />
después de esto crearemos la carpeta que queremos compartir, dicha carpeta la crearemos en la maquina anfitrión, yo la creare en el escritorio y le pondré el nombre de "<span style="color: #3d85c6;">CompartidaconVirtualBox</span>"<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" src="/imagenes/polo.png" /></a></div>
<br />
<div class="separator" style="clear: both; text-align: center;">
</div>
<br />
ahora nos iremos a la maquina virtual y daremos clic en<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="162" src="/imagenes/polo.png" width="400" /></a></div>
<br />
<br />
luego en la siguiente ventana daremos clic ala carpetita con el signo del mas<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="193" src="/imagenes/polo.png" width="320" /></a></div>
<br />
<br />
en la siguiente ventana daremos clic en la flecha asía abajo y luego en otro<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="243" src="/imagenes/polo.png" width="320" /></a></div>
<br />
después de esto buscaremos la carpeta "<span style="color: #3d85c6;">CompartidaconVirtualBox</span>" que creamos anteriormente la seleccionamos y damos clic en aceptar<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="314" src="/imagenes/polo.png" width="320" /></a></div>
<br />
<br />
después de esto marcaremos las opciones que mas nos convengan yo marcare la de solo lectura y &nbsp;automontar, para luego dar clic en aceptar<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="253" src="/imagenes/polo.png" width="320" /></a></div>
<br />
ahora nos iremos al símbolo del sistema de la maquina virtual y teclearemos lo siguiente<br />
<br />
<b>Net Use x: &nbsp;\\vboxsvr\CompartidaconVirtualBox</b><br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/p5.bmp" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="200" src="/imagenes/p5.bmp" width="400" /></a></div>
<br />
<br />
ahora si todo salio bien ya tenemos nuestra carpeta compartida con &nbsp;la maquina virtual y para ver donde esta nos iremos a mi pc y observaran algo asi<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/p6.bmp" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="167" src="/imagenes/p6.bmp" width="400" /></a></div>
<br />
<br />
ahora si quieren quitar la carpeta compartida dan clic derecho a la unidad y luego clic en desconectar<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/p7.bmp" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="287" src="/imagenes/p7.bmp" width="320" /></a></div>
<br />
<br />
<br />
después de esto pasan a eliminarla de aquí<br />
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="/imagenes/polo.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="225" src="/imagenes/polo.png" width="400" /></a></div>
<br />
<br />
<br />
<br />
bueno amigos creo que eso es todo espero les halla gustado el tutorial saludos Flamer<br />
<br />