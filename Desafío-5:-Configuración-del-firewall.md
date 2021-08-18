# Introducción

Para este desafío, trabajaremos con una red LAN que ya tenemos previamente montada gracias a los desafíos anteriores, la idea principal es configurar una regla para poder conectarnos en nuestra red local desde el Windows 10 hacia el Windows 7 y viceversa, no necesitamos ningún programa ya que todo lo trae incorporado nuestro sistema operativo. 

# Desarrollo

Comenzamos encendiendo el Firewall en ambas maquinas virtuales, cosa que no representa un reto con los conocimientos que tenemos a la fecha.
![Firewall_On](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_Firewall_ON.png)
Luego, comprobamos que efectivamente no podemos hacer ping de una maquina virtual a otra.

***

![Ping_Error](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_Ping_Error.png)
Nos dirigimos a la configuración avanzada del firewall para poder hacer la creación de una regla y así poder habilitar el trafico ICMP en ambas maquinas virtuales, como podemos observar en esta imagen. 

***

![Firewall_Rule](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_Firewall_Rule.png)
Tras esto, si intentamos hacer ping nuevamente, tendremos un resultado distinto al primero que realizamos con el Firewall activo.
![Ping_R_FW](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Windows_Ping_Successful_FW.png)
Sigue aprender como configurar el Firewall de Windows para bloquear una dirección IP remota, en este caso, vamos a bloquear Windows, debemos crear una regla en la que "facebook.com" se encuentre bloqueada, para conocer su IP, solo debemos ir al Símbolo del Sistema y hacer ping a "www.facebook.com" lo que nos permitirá ver la IP de la pagina web.

***

Como podemos observar la regla ya fue creada correctamente
![Facebook_Block_Rule](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Facebook_Block_Rule.png)
Y en la siguiente evidencia podemos observar el antes y el después del ping para www.facebook.com, que antes de la regla funcionaba y después de ella no, es decir, cumplimos nuestro cometido.

***

![Facebook_Ping](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Ping_Facebook.png)

# Conclusiones

Este desafío nos ayuda a desarrollar la lógica necesaria para el desarrollo de reglas firewall para permitir o bloquear trafico de la red, como pudimos observar, esto también se puede implementar tanto en redes locales, como en una red remota. 

# Bibliografía 

> Clases de Garantizar la Operatividad del Sistema  - Juliver Gil

***

