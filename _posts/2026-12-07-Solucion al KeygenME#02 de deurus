Hola amigos hoy veremos el keygenme número 2 de nuestro amigo deurus, es bueno para pasar el rato y pensar un rato, bueno dejemos de platicar y al acción primero lo abrimos con x32dbg y presionamos F9 para saber si corre y muestra lo siguiente

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20124610.png)

  

Como vemos hay un botón deshabilitado así que lo encenderemos, para eso escribimos lo siguiente en el commandbar  bp EnableWindow

  

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20125056.png)

  

Y presionamos ENTER, esto pondrá un breakpoint en la API que deshabilita el botón así que lo ejecutamos y presionamos el botón Check#1 y se detiene justo en la API

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20125332.png)

  

Ahora nos vamos traceando con F8 hasta salir y llegar a esta zona

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20125447.png)

  

Despues aguardamos los cambios al nuevo archivo le pondremos crack.exe

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20125904.png)

  

Ahora si lo ejecutamos y presionamos el botón Check#1 se activa el botón Check#2...después buscaremos en las string y presionaremos la siguiente línea

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20130414.png)

  

Si se preguntan por qué esa línea, pues creo que nos llevará a la zona donde se genera el serial, ya que ese mensaje lo avienta si no ingresamos los 4 dígitos o caracteres como quieran y ponemos un breakpoint aquí

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20130847.png)

  

Lo ejecutamos y probamos y si solo envía el mensaje si no ponemos los 4 dígitos o más.... después más abajo toma el quinto dígito(lo convierte a su valor ASCII) y lo multiplica por 5 para después tomar el segundo dígitos y multiplicarlo por 144 en hexadecimal que en decimal es 324 y en la línea 00401A3F suma los 2 resultados y en la siguiente vuelta toma los mismos dígitos y los multiplica por los mismos valores y en la línea 00401A3F suma el resultado con el resultado anterior y asi sigue y si se preguntan cuantas vueltas da, pues les digo si el nombre que ingresamos es "polo" da 5 vueltas... porque lee la cantidad de dígitos del nombre y al final le agrega una vuelta más y hace las mismas operaciones.... bueno seguimos una líneas más abajo miramos esto

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20132557.png)

  

Como vemos toma cada dígito del nombre de usuario de Windows y los multiplica por 7 para después sumarle F7C5 que en decimal es 63429 y así sigue hasta leer el último dígito y al final les suma una última vuelta y si se preguntan donde le suma F7C5, pues en esta línea

  

00401AB5        | lea ecx,dword ptr ds:\[eax+edx+F7C5\]  

  

Y seguimos traseando y líneas más abajo vemos que salen estas string

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20134156.png)

  

  

Y si entramos en el CALL de la línea 00401B4F con F7 y seguimos traceando un poco con F7 hasta la línea de la imagen vemos que compara el serial que aparece con el serial que ingrese al ejecutarlo que fue 123456

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20134523.png)

  

  

  

  

Ahora les dejaré mi keygen hecho en Python y si se preguntan por qué no en JavaScript y HTML, pues les digo que no se puede leer el nombre de usuario de Windows desde HTML y JavaScript y en Python si

  

    import getpass
    
    suma1=0
    suma2=0
    usuario1 = getpass.getuser()
    nombre = input("Cual es tu nick:")
    
    if len(nombre)>=5:
       for i in range(len(nombre)+1): 
          digi=nombre[4]
          valorascii1=ord(digi)
          digi=nombre[1]
          valorascii2=ord(digi)
          valorascii1*=5
          valorascii2*=324
          suma1+=valorascii1+valorascii2
       for i in range(len(usuario1)):
          digi=usuario1[i]
          valorascii1=ord(digi)
          valorascii1*=7
          suma2+=valorascii1 + 63429 
       suma2+=63429      
       print("A-" + usuario1 + "-B-" + str(suma2) + "-C-" + str(suma1))
    else: 
       print("Error El campo Nick Debe Contener 5 o Mas Digitos")
    

  

  

Mi keygen solo acepta 5 dígitos o más no 4 como lo muestro en el tutorial porque, pues les digo que si pongo 4 entra en el ciclo y como no hay digito 5 marca error el programa y para no hacerlo más grande así lo hice tiene que ser 5 o más dígitos aquí una foto

  

[![](/imagenes/Captura%20de%20pantalla%202026-12-07%20133855.png)

  

Bueno creo que eso es todo saludos Flamer y hasta la próxima
