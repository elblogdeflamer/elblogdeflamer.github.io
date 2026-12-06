---
layout: post
title: "Solucion al Reto Crackme 1 by RedH@wK"
date: 2026-04-06
---

<p>Hola amigos hoy vengo con la solución del reto 1 de redH@wK, al principio yo creía que era necesario un nombre y un serial, pero la cosa era más sencilla de lo que parecía. Aquí una foto del reto.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-06 132046.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="167" data-original-width="299" height="167" src="/imagenes/Captura de pantalla 2026-04-06 132046.png" width="299" /></a></div><br /><p>Analizándolo un poco me di cuenta de que está hecho en VB6 y está en P-Code así que al abrirlo con x64dbg no pude ver el código ensamblador. Me dijeron en crackslatinos que poniendo un breakpoint en msvbvm60.dll podía verlo analizándolo y ver lo que hacía, pero yo buscaba cómo verlo de perdida en ASM, así que busqué algunas herramientas; una de ellas fue VB Decompiler, el cual me daba el código en P-Code aquí una imagen.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-06 133130.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="920" data-original-width="960" height="384" src="/imagenes/Captura de pantalla 2026-04-06 133130.png" width="400" /></a></div><br /><p>y tambien la herramienta VBDEC, la cual me mostraba lo mismo que la anterior aquí una imagen.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-06 133326.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="1008" data-original-width="1308" height="309" src="/imagenes/Captura de pantalla 2026-04-06 133326.png" width="400" /></a></div><div><br /></div>Pero como no sé traducir ese lenguaje, así que le pedí ayuda a ChatGPT. Primero le pregunté si sabía leer o traducir el lenguaje P-Code y me dijo que sí, así que le pasé el código y me mostró lo siguiente.<div><br /></div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-06 133712.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="737" data-original-width="881" height="335" src="/imagenes/Captura de pantalla 2026-04-06 133712.png" width="400" /></a></div><div class="separator" style="clear: both; text-align: center;"><br /></div><div class="separator" style="clear: both; text-align: center;">Codigo</div><div class="separator" style="clear: both; text-align: center;"><br /></div><br /><div>

<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">Dim txt As String
txt = txtPassword.Text

If txt = "" Then
    Form1.Show
    Me.Hide
Else
    MsgBox "Serial no valido. Vuelve a intentarlo"
    txtPassword.SetFocus
    SendKeys "{Home}+{End}"
End If
</code></pre></div>




</div><div><br /></div><div>Como vemos, el código está más limpio y entendible, y vemos que solo hace una comparación el campo del serial solo pregunta si este está vacío y, si lo está nos muestra el cartelito correcto, así que quitamos el signo de interrogación y en el campo nombre ponemos el que gusten; solo el campo serial quedaría en blanco y ya queda y muestra lo siguiente.</div><div><br /></div><div><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-04-06 101008.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="185" data-original-width="372" height="159" src="/imagenes/Captura de pantalla 2026-04-06 101008.png" width="320" /></a></div><br />&nbsp;<br /><p>O mejor dicho, como en la imagen siguiente.</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/ff.jpg" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="185" data-original-width="372" height="159" src="/imagenes/ff.jpg" width="320" /></a></div><br /></div><div><div>jajajajajaja esta imagen es de un amigo de Crackslatinos. Saludos&nbsp; EdePC, y buena imagen.</div><div><br /></div><div>Bueno espero les haya gustado Saludos&nbsp; Flamer</div></div><div><p><br /></p></div>