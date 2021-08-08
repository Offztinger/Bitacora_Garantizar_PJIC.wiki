# Introducción

Avanzamos en los retos, y seguimos adquiriendo información, en este caso utilizamos 3 aplicativos:

> 1. Wireshark: Capturar el tráfico
> 2. XAMPP: Alojar servidores locales
> 3. FileZilla: Cliente FTP

Debemos instalar tanto Wireshark y XAMPP en una de las dos maquinas virtuales, y FileZilla en la maquina contraria. Esto para poder capturar el tráfico.

# Desarrollo

El primer paso es tener instalado los aplicativos, abrir XAMPP e iniciar el Servidor Apache, desde la otra computadora conectarse desde el navegador a la dirección IP y el puerto 80, en mi caso desde el Windows 7, me conecto al Windows 10, con 192.168.1.10:80, obtendremos este resultado: 

![WShark](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Wireshark_VM.png?raw=true)

El segundo paso es conectarnos al servidor de FileZilla, y lograr hacer una transferencia de archivo, como observamos en esta imagen: 

![FileZilla_VM](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Filezilla_VM.png)

Por ultimo debemos evidenciar trafico en internet, en mi caso coloque una cacnión de YouTube y capture el trafico HTTP, como observamos en la imagen: 

![Internet](https://github.com/Offztinger/Bitacora_Garantizar_PJIC/blob/master/Wireshark_Internet.png)

# Conclusiones

Un reto que nos evidencia como funciona las conexiones y el tráfico en la red, todo muy basico dentro de una red local y bastante controlado. Sin embargo muy nutritivo para el desarrollo de nuestras aptitudes. 

# Bibliografía 

> Clases de Garantizar la Operatividad del Sistema  - Juliver Gil

***