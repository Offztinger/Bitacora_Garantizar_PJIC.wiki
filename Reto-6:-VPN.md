# Introducción

Este desafío consiste en la interconexión de equipos por medio de una VPN, primero debemos entender este concepto, y algunos de los tipos de VPN.

## ¿Qué es una VPN?

VPN son las siglas en inglés de virtual private network (red privada virtual), y se trata de un servicio de seguridad que encripta tu navegación por internet y protege tu identidad y privacidad online. Con los protocolos de una conexión VPN puedes ocultar tu dirección IP gracias a una red privada y acceder con tu dispositivo de forma segura a aplicaciones, páginas web y plataformas de entretenimiento desde cualquier parte del mundo.

### ¿Qué tipos de VPN existen?

1. La VPN de acceso remoto (Remote Access VPN) permite a los usuarios conectarse a una red privada para acceder a servicios y recursos de forma remota. Esta conexión es segura y se realiza a través de internet mediante un remote access server.

2. Una VPN site-to-site o de sitio a sitio se utiliza principalmente en las empresas. Las organizaciones con instalaciones en diferentes ubicaciones geográficas utilizan esta VPN para conectar la red de una instalación a la red en otra, y en otra ubicación geográfica.

Una vez definido, podemos empezar con el desarrollo del desafio.

# Desarrollo

Primero debemos apagar el firewall de Windows, esto para evitar la creación de reglas para el uso de las configuraciones que vamos a aplicar en este desafío.

![Firewall_Off](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_Firewall_Off.png)

Segundo, debemos activar las conexiones entrantes, y crear un usuario en una de las maquinas virtuales, en este caso se creo un usuario llamado "Mantener" a nombre de "Alejandro Calvo" y con la contraseña "123".

![Conexion_Entrante](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Conexion_Entrante_Win10.png)

Ahora, desde la otra maquina virtual, que también debe tener el firewall desactivado, debemos conectarnos a la primera, por medio de una VPN, esto lo realizamos desde el _Centro de redes y recursos compartidos_, luego configurar una nueva conexión de red, y finalizar configurando una VPN.

![VPN](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/VPN.png)

Luego desde la otra maquina virtual debemos conectarnos a la maquina virtual donde tenemos la VPN, colocando las credenciales. Al hacerlo podemos verificar desde Wireshark en la maquina virtual que aloja la VPN. 

![VPN_Wireshark](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/VPN_Trafico.png)

Ahora vamos a hacer un desarrollo con acceso a internet, finalizamos el tema de la red local. Debemos descargar una herramienta llamada "Windscribe" dentro del navegador, este nos enmascara nuestra IPv4 en una VPN del servidor más cercano, como podemos observar en la imagen:

![Windscribe ](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windscribe_Chrome.png)

# Conclusiones 

Este desafio nos enseña al manejo de conexiones entrantes, esto incluye desde el manejo de perfiles, la creación del rango de la red, y como conectarse desde otro equipo en la red local y monitorear el trafico, es sumamente funcional para trabajar nuestras habilidades para el manejo de VPN y redes.

# Bibliografía

# Bibliografía 

> Clases de Garantizar la Operatividad del Sistema  - Juliver Gil

***

> [¿Qué es una VPN?](https://nordvpn.com/es/what-is-a-vpn/)

***

> [Tipos de VPN y sus protocolos](https://www.kionetworks.com/blog/data-center/tipos-de-vpn-y-sus-protocolos)

***













