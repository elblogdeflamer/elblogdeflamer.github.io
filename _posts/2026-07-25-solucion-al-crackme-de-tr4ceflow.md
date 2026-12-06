---
layout: post
title: "Solucion al Crackme De Tr4ceflow"
date: 2026-07-25
---

<p>Hola amigos hoy veremos la solución del crackme de tr4ceflow, este reto o crackme mejor dicho lo resolví hace tiempo en uno de los retos que ponía el maestro Ricardo Narvaja en el grupo de crackslatinos y es de nivel 3, ya que lo encontré en la página de crackmes.one y hay dice su nivel... Bueno sin tanta palabra pasamos a verlo</p><p>si ejecutamos el crackme nos arroja un mensaje que tenemos que eliminar</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-25 085418.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="160" data-original-width="283" height="160" src="/imagenes/Captura de pantalla 2026-07-25 085418.png" width="283" /></a></div><br /><p>Bueno eso lo hacemos nopeando la api MessageBoxA que arroja ese mensaje así que para eso lo haré desde un editor hexadecimal y nos quedaría así</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-25 084713.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="735" data-original-width="1694" height="278" src="/imagenes/Captura de pantalla 2026-07-25 084713.png" width="640" /></a></div><br /><p>Pueden usar el x32dbg para eso y encontrar el mensaje y nopearlo por si lo quieren hacer de ese modo</p><p>Ahora pasamos a explicar como funciona o como genera el serial válido, para empezar el nombre debe contener mínimo 2 dígitos y máximo 5 si no nos arroja el mensaje incorrecto, otra cosa el nombre ingresado su dígitos son convertidos a mayúsculas.</p><p>después de esto el crackme busca el dígito menor del nombre cuando digo menor me refiero a su código ASCII como por ejemplo el menor vendría siendo el dígito A otra cosa el crackme no acepta números en el campo nombre si pones te manda el cartelito incorrecto.</p><p>Ya que tiene el dígito menor este dígito se le es restado 2 y después entra en un bucle y a cada dígito sele resta dicho valor y en cada vuelta de le resta 1 ejemplo si ingresamos como nombre la palabra "<span style="color: red;">papa</span>"... Nota lo convierte a mayúsculas y quedaría así "<span style="color: red;">PAPA</span>" y A=65-2 es igual a 63</p><p>Digito&nbsp; &nbsp;|&nbsp; &nbsp;Valor ASCII&nbsp; &nbsp;|&nbsp; Digito Menor&nbsp;&nbsp;|&nbsp; Resultado&nbsp;&nbsp;|</p><p>P ------------- 80 --------------- 63 -------------- 17</p><p>A -------------65 --------------- 62 -------------- 3</p><p>P ------------- 80 --------------- 61 -------------- 19</p><p>A ------------ 65 --------------- 60 -------------- 5</p><p>después el campo serial tiene que ser de 8 a 10 dígitos si no nos manda el cartelito de error, ya que tenemos el serial este es dividido por los siguientes valores</p><p>37&nbsp; 41&nbsp; 43&nbsp; 47&nbsp; 53</p><p>Como ven es para 5 digitos, ya que cuando divida por 37 el residuo de la división tiene que dar 17 como en el primer digito de la tabla anterior y después divide por 41 y el residuo de la división tiene que dar 3 y así después divide por 43 y el residuo tiene que dar 19 y así... Como no tengo el serial para "<span style="color: red;">papa</span>" no les puedo poner la tabla como ejemplo</p><p>Y si se preguntan como hice el keygen, pues les digo que mi keygen da nombres al azar y no saca el serial de un nombre en especifico y como me dijo mi amigo tincopasan eso no es un keygen ya que no te genera un serial para un nombre específico, pero en fin se me hizo más fácil ami y funciona para el crackme ya que te manda el cartelito correcto aquí una foto del keygen de aquella ves que lo hice para crackslatinos</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-25 093556.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="439" data-original-width="362" height="400" src="/imagenes/Captura de pantalla 2026-07-25 093556.png" width="330" /></a></div><div><br /></div>Como perdí el código fuente de aquella vez no puedo mostrárselos así que ahora lo hice en JavaScript y HTML aquí el código... Si quieren probarlo ya saben copean y pegan en el bloc de notas como keygen.html<div><br /></div><div>
  
  
  
  
<div style="background-color: white; overflow-x: scroll; overflow-y: hidden; overflow: scroll hidden;">
<pre class="prettyprint"><code class="py">&lt;html&gt;
&lt;head&gt;
&lt;title&gt;Generador De Claves&lt;/title&gt;
&lt;style&gt;
.textbox
{
   background-color:black;
   color:lime;
   border-radius:8px;
   border:2px solid;
   height:30px;
   width:300px;
   text-align:center;
   font-size:15px;
}
.textbox:hover
{
   border-color: white;
}
.mark
{
   color:lime;
   font-size:35px;
}
.boton
{
   background-color:black;
   color:lime;
   border-radius:8px;
   border:2px solid;
   height:30px;
   width:100px;
}
.boton:hover
{
   border-color: white;
}
&lt;/style&gt;
&lt;/head&gt;
&lt;body bgcolor="black"&gt;
&lt;marquee class="mark"&gt;Keygen Crackme tr4ceflow   ...:::By Flamer:::...&lt;/marquee&gt;&lt;br&gt;
&lt;br&gt;&lt;br&gt;
&lt;center&gt;
&lt;input type="text" id="nick" placeholder="Nombre" class="textbox" disabled&gt;
&lt;input type="button" value="Copiar" onclick="copiar1()" class="boton"&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="text" id="pass" placeholder="Serial" class="textbox" disabled&gt;
&lt;input type="button" value="Copiar" onclick="copiar2()" class="boton"&gt;
&lt;br&gt;&lt;br&gt;
&lt;input type="button" id="g" value="Generar" onclick="auto()" class="boton"&gt;&amp;emsp;
&lt;input type="button" id="d" value="Detener" onclick="detente()" class="boton" disabled&gt;
&lt;/center&gt; 
&lt;script&gt;
let t=0;
function copiar1() 
{
   let c=document.getElementById('nick'); 
   document.getElementById('nick').disabled=false;
   c.select();
   document.execCommand('copy');
   document.getElementById('nick').disabled=true;
}
function copiar2() 
{
   let c=document.getElementById('pass'); 
   document.getElementById('pass').disabled=false;
   c.select();
   document.execCommand('copy');
   document.getElementById('pass').disabled=true;
}
function inverso(a, m)
{
    let m0 = m;
    let x0 = 0;
    let x1 = 1;

    while (a &gt; 1)
    {
        let q = Math.floor(a / m);

        let t = m;
        m = a % m;
        a = t;

        t = x0;
        x0 = x1 - q * x0;
        x1 = t;
    }

    if (x1 &lt; 0)
        x1 += m0;

    return x1;
}

function CRT(modulos, residuos)
{
    let M = 1;

    for (let i = 0; i &lt; modulos.length; i++)
        M *= modulos[i];

    let r = 0;

    for (let i = 0; i &lt; modulos.length; i++)
    {
        let Mi = M / modulos[i];
        let inv = inverso(Mi % modulos[i], modulos[i]);
        r += residuos[i] * Mi * inv;
    }

    r %= M;

    if (r &lt; 0)
        r += M;

    return r;
}

function calcularP1(nombre)
{
    let p1 = [];
    let d = nombre.charCodeAt(0);

    // Buscar el menor ASCII
    for (let i = 1; i &lt; nombre.length; i++)
    {
        let c = nombre.charCodeAt(i);

        if (c &lt; d)
            d = c;
    }

    d -= 2;

    for (let i = 0; i &lt; nombre.length; i++)
    {
        let c = nombre.charCodeAt(i);
        p1[i] = c - d;
        d--;
    }

    return p1;
}

function nombreAleatorio()
{
    const letras = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    let largo = Math.floor(Math.random() * 4) + 2; // 2 a 5 letras
    let nombre = "";

    for (let i = 0; i &lt; largo; i++)
        nombre += letras[Math.floor(Math.random() * letras.length)];

    return nombre;
}

function generar()
{
   const modulos = [37,41,43,47,53];
   let nombre,numero;
   for(let i=0;i&lt;10;i++)
   {
       nombre = nombreAleatorio();

       let p1 = calcularP1(nombre);

    // completar residuos si el nombre tiene menos de 5 letras
       while(p1.length&lt;5)
           p1.push(0);

       numero = CRT(modulos,p1);
   }
   document.getElementById("nick").value=nombre;
   document.getElementById("pass").value=numero;
   t=setTimeout("generar()",10);
}   
function auto()
{
   generar();
   document.getElementById('g').disabled=true;
   document.getElementById('d').disabled=false;
}
function detente()
{
   clearTimeout(t);
   document.getElementById('g').disabled=false;
   document.getElementById('d').disabled=true;
}
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre></div>  
  
  
  
  
  
  
  
  
  <br /><p>Y aqui una foto</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-25 094022.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="255" data-original-width="756" height="135" src="/imagenes/Captura de pantalla 2026-07-25 094022.png" width="400" /></a></div><br /><p>Una cosa tengo que aclarar la primera vez que lo hice no use chatgpt, no existían las IA en aquel entonces me toco quebrarme la cabeza por días así que esta vez si, porque no quise batallar para eso solo hice lo que hace el crackme y le pedí a la IA que lo revirtiera y guala tenemos el keygen</p><p>bueno en fin espero les haya gustado saludo flamer y una foto del reto ya solucionado</p><div class="separator" style="clear: both; text-align: center;"><a href="/imagenes/Captura de pantalla 2026-07-25 094436.png" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="152" data-original-width="502" height="121" src="/imagenes/Captura de pantalla 2026-07-25 094436.png" width="400" /></a></div><br /><p>Quiero mandar saludos a todos los crackslatinos en especial a ricardo por el reto, tincopasan por decirme que eso no es un keygen...pero funciona no jajaja, apuromafo, softdat, @papitapro1234,&nbsp; EdePC y a MCKSys Argentina y demás</p><p><br /></p></div>