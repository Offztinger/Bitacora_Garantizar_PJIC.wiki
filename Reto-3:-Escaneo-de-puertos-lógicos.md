# Introducción

La preparación de este reto consiste en la instalación de Zenmap en el sistema operativo anfitrión, y en las maquinas virtuales instaladas. Esto para poder hacer un escaneo de puertos, pero, esto genera varias incógnitas para el desarrollo del desafío.

## ¿Qué es un puerto lógico? 

Se denomina 'puerto lógico' a una zona o localización de la memoria de acceso aleatorio (RAM) de la computadora que se asocia con un puerto físico o un canal de comunicación, y que proporciona un espacio para el almacenamiento temporal de la información que se va a transferir entre la localización de memoria y el canal de comunicación. En el ámbito de Internet, un puerto es el valor que se usa, en el modelo de la capa de transporte, para distinguir entre las múltiples aplicaciones que se pueden conectar al mismo host, o puesto de trabajo.

Aunque muchos de los puertos se asignan de manera arbitraria, ciertos puertos se asignan, por convenio, a ciertas aplicaciones particulares o servicios de carácter universal. De hecho, la IANA (Internet Assigned Numbers Authority) determina las asignaciones de todos los puertos comprendidos entre los valores [0, 1023] (hasta hace poco, la IANA solo controlaba los valores desde el 0 al 255). Por ejemplo, el servicio de conexión remota telnet, usado en Internet se asocia al puerto 23. Por tanto, existe una tabla de puertos asignados en este rango de valores y que son los servicios y las aplicaciones que se encuentran en el listado denominado Selected Port Assignments.

## ¿Qué es 'Zenmap'?

Zenmap es una herramienta gratuita que podemos utilizar para escanear los puertos. Podemos saber cuáles tenemos abiertos, para evitar problemas a la hora de usar algunos programas o acceder a un servidor. Se trata de la interfaz gráfica del popular programa de código abierto Nmap, que permite hacer un escaneo de puertos completo de cualquier equipo conectado.

# Desarrollo

La instalación de Zenmap en un sistema operativo Windows es de las más sencillas del caso, puesto que solo debemos dar Siguiente varias veces para llegar al final del proceso de instalación. Una vez el aplicativo se encuentre instalado, podremos abrirlo y seleccionar un objetivo al que analizar. El primer paso es analizar el 'localhost' desde el sistema operativo anfitrión. Este es el resultado:

[Zenmap Anfitrion](https://raw.githubusercontent.com/Offztinger/Bitacora_Garantizar_PJIC/master/Zenmap_Anfitrion.png)

Siguiente paso, instalar Zenmap en ambas maquinas virtuales, y poner como objetivo la otra maquina virtual, es decir, si nos encontramos en el Windows 7 debemos apuntar al Windows 10, y viceversa. Luego escanear, con ello obtenemos este resultado:

![Zenmap_VM](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Zenmap_VM.png)

Ahora debemos escanear paginas web desde el sistema operativo anfitrión, hagamos una prueba con 'Facebok.com', este es el resultado:

![Zenmap_Facebook](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Zenmap_Facebook.png)

# Conclusiones

Este reto es de pura lógica, y constancia, si no tenemos los retos anteriores, no podremos desarrollar este reto. Acá, en conjunto a la herramienta podemos analizar objetivos, como facebook, direcciones IP, entre otros. Nutritivo para poder seguir desarrollando aptitudes en el área. 

# Bibliografia

> Clases de Garantizar la Operatividad del Sistema  - Juliver Gil

***

> [Puerto (informática)](https://es.wikipedia.org/wiki/Puerto_(inform%C3%A1tica)#:~:text=Se%20denomina%20%E2%80%9Cpuerto%20l%C3%B3gico%E2%80%9D%20a,de%20memoria%20y%20el%20canal)

***

> [Conoce Zenmap, la interfaz gráfica de Nmap para escanear puertos](https://www.redeszone.net/tutoriales/configuracion-puertos/zenmap-interfaz-grafica-escanear-puertos/)