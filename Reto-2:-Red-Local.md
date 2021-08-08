# Introducción

Tenemos que hablar de varias herramientas, y comandos que utilizamos en el desarrollo de este reto. El CMD o más conocido como Símbolo del Sistema (en inglés, 'Command Prompt') es una interfaz basada en texto dentro de un sistema operativo, a través de la que los usuarios envían comandos al sistema operativo, estos responden acorde a los argumentos enviados. 

Ejemplo: `ping 192.168.1.20`

## ¿Qué significa el comando 'ping'?

Es un comando que genera una herramienta de diagnostico que permite hacer una verificación del estado de una determinada conexión de un host local con al menos un equipo remoto contemplado en una red. 

## ¿Qué significa 'Firewall de Windows'?

El Cortafuegos de Windows es una herramienta que protege el equipo de software malicioso o atacantes que intenten conectarse al equipo del usuario de forma remota. Permite además establecer reglas para indicar qué conexiones se deben aceptar y cuáles denegar en caso de que se quieran crear excepciones al comportamiento habitual.

***

Gracias a Windows tenemos acceso a una herramienta llamada _Panel de Control_ en la que podemos acceder a todas las herramientas de configuración del Sistema Operativo. Entre ellas, la configuración de la red, y por ende, la de la IPv4 del equipo. 


# Desarrollo

Nuestra travesía comienza siguiendo estos pasos:

1. Acceder al panel de control
2. Click en 'redes e internet'
3. Click en 'centro de redes y recursos compartidos'
4. Click en 'cambiar la configuración del adaptador'
5. **Click derecho** en el adaptador de red principal
6. Click en 'propiedades'
7. Click en 'Protocolo IPv4'

Una vez allí, debemos asignar las dirección IP de la maquina virtual en cuestión, las IP que utilizo son '192.168.1.10' y '192.168.1.10' esto para Windows 10 y Windows 7 respectivamente. 

**Debemos obtener un resultado así:**

![IPv4_Win_10](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_10_IPV4.png)
![IPv4_Win_7](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_7_IPV4.png)

Luego debemos deshabilitar el Firewall de Windows, esto lo conseguimos siguiendo estos pasos:

![Firewall_OFF](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_Firewall_Off.png)

1. Acceder al panel de control
2. En la barra de busqueda colocar 'firewall de windows'
3. Click en 'Activar o desactivar firewall de windows'
4. Desactivar el firewall tanto para redes publicas como privadas

Por ultimo, debemos hacer ping hacia la otra maquina virtual, como observamos en la imagen. 

![Ping_R](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_Ping_Successful.png)

**¡Lo conseguimos!** ambos ping fueron exitoso y no tuvieron perdida de paquetes. 

# Conclusiones

Este reto es sumamente aportante a que nosotros aprendamos al manejo de configuraciones 'basicas' de un Sistema Operativo como Windows, que tengamos que adentrarnos en configuraciones como asignar una IPv4 o Desactivar el Firewall. Nociones sencillas que nos facilitaran el trabajo en un futuro a lo largo de los demás retos de la asignatura. Apenas es el comienzo de algo grande. 

# Bibliografía 

> Clases de Garantizar la Operatividad del Sistema  - Juliver Gil

***

> [Los comandos CMD para la terminal de Windows](https://www.ionos.es/digitalguide/servidores/know-how/comandos-cmd/)

***

> [Símbolo del sistema (Wikipedia)](https://es.wikipedia.org/wiki/S%C3%ADmbolo_del_sistema)

***

> [¿Qué es el comando Ping y cómo funciona?](https://computerhoy.com/noticias/internet/que-es-comando-ping-como-funciona-42607#:~:text=En%20esencia%2C%20Ping%20es%20un,desde%20la%20red%20o%20no.)

***

> [Firewall de Windows (OSI)](https://www.osi.es/es/herramientas-gratuitas/firewall-de-windows#:~:text=El%20firewall%20de%20Windows%20permite,crear%20excepciones%20al%20comportamiento%20habitual.)

***

