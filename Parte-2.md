# Parte 2: Comandos y Configuración

Para esta segunda parte nos centramos en dos cosas en especifico. La primera tener clara todas las conexiones que se tenían que hacer para que cada dispositivo este conectado. Y la segunda, empezar a ir configurando cada interfaz, cada VLAN, cada DNS y NAT, ya que en la parte anterior hicimos una de las partes más importantes de este laboratorio. 


***
## Conexiones

Para este apartado implementamos todos los elementos de la topología y dentro del salón en el que se esta manejando todo el cableado estructurado. 

<img width="1234" height="675" alt="Screenshot 2026-09-15 at 7 38 46 PM" src="https://github.com/user-attachments/assets/ec765f18-0d17-4d72-ae73-6d38f7aa6fcd" />

Como podemos observar se hicieron todas las conexiones, aunque para este caso solo vamos a utilizar 4 de los computadores que ya venían instalados en el documento base. Adicionalmente le añadimos todos los elementos restantes para el laboratorio, como lo fueron las impresoras, laptop y smartphone. 

> Todos estos elementos los conectamos en función de las bases principales del cableado estructural[3], la que nos indica una forma de estructuración de redes de tal manera que sea fácil de manera en ampliaciones y en manejo en general.

Para este caso todos los dispositivos están conectados al patch panel B para generar el manera adecuado del cableado dentro de la sala de redes como se puede evidenciar en la foto.

<img width="721" height="913" alt="Screenshot 2026-09-15 at 7 53 18 PM" src="https://github.com/user-attachments/assets/cd9f940e-714a-4ee5-95cf-35ce17d54a86" />


De aquí para adelante nos dedicamos a interconectar cada dispositivo mediante el patch panel de interconexión, organizando también los dispositivos por racks. Interconectando cada rack de la siguiente manera: 

<img width="2500" height="309" alt="Screenshot 2026-09-16 at 7 34 42 PM" src="https://github.com/user-attachments/assets/0f86f92f-a060-4e88-9510-b2e3bb7ab4f1" />

Finalmente nos quedaría interconectado todo el sistema de la siguiente manera: 

<img width="1800" height="800" alt="Screenshot 2026-09-16 at 7 36 46 PM" src="https://github.com/user-attachments/assets/af2879e5-761d-4b4f-9bc1-bca109e8f256" />


***


## Configuración de dispositivos dentro de la topología: 

En esta segunda parte vamos describir el proceso de configuración aplicado a los switches de nuestra red Soho (SW1_Intranet, SW2_Intranet y SW3_Intranet). Veresmos el proceso de configuración segmentado por 2 partes, switches (el checklist propuesto por el profesor) y las VLANs.

<img width="1381" height="598" alt="image" src="https://github.com/user-attachments/assets/3239254a-413a-4dcd-a77d-a466aedc833c" />

### Configuraciones base:

Para este primer acercamiento de configuración simplificamos el proceso de explicación en los comandos que más utilizamos para no repetir imagenes siempre, por lo que a continuación les mostramos los comandos utilizados: 

> enable

Acá pasamos del modo privilegiado de las configuraciones para tener más control y accesibilidad sobre los procesos que haremos a continuación.

> configure terminal

Acá pasamos al modo de configuración global, esto para hacer procesos que van a afectar a todo el dispositivo.

> hostname SW1_Intranet

Le asignamos su respectivo nombre al switch (he decir que este proceso lo repetimos varias veces para los diferentes switches en la topología, pero en este caso en concreto para la explicación solo estamos tomando el SW1).

> enable secret class

Con este comando pudimos asignarle una contraseña para proteger el ingreso al modo privilegiado.

> line console 0

Acá ingresamos al modo de configuración de la línea física de consola.

> password cisco

Definimos su respectiva clave.

> login

Solicita la contraseña definida previamente al momento de intentar acceder por consola.

> line vty 0 15

Acá accedemos al modo de configuración de las lineas virtuales, habilitando hasta 16 seciones simultaneas de acceso remoto

> password cisco

> login

> exit

Para estos ultimos son conceptos que vimos anteriormente por lo que solo quedaría repetir el proceso. Finalmente se regresa un nivel anterior en la jerarquía de configuración

### Creación y segementación de las VLANs

En este apartado digitamos los comandos necesarios para la configuración y creación de nuestras VLANs previamente identificadas. 

> vlan 35 

Acá lo que hacemos es crear directamente la red de área local en la base de datos del switch

> name Guest

Y acá le asigmanos su respectivo nombre

Este proceso lo realizamos para todas las VLANs requeridas

### Configuración de IP de administrador y salida 

A continuación veremos en una pequeña fracción lo que se hizo para la configuración de IPs, variando según el switch (he de rescatar que la información completa de enrutamiento la tendrán al final de este apartado para que puedan validar las direcciones asignadas).

> interface vlan 99

Aqui accedemos a la interfaz virtual del switch, para la VLAN 99 asignada en esta topología como la de administración.

> ip address 172.21.9.3 255.255.255.0

Asignamos una dirección IP para la interfaz virtual de switch.

> no shutdown

Habilitamos administrativamente la interfaz.

> exit

Bajamos un nivel de jerarquía

> ip default-gateway 172.21.9.1

Definimos la IP del router que actua como la puerta predeterminada.

### Configuración de puertos de acceso

> interface range FastEthernet 0/10 - 15

Seleccionamos un rango de interfaces físicas para aplicarle a la misma configuración.

> switchport mode access

Configuramos el puerto en modo de acceso, esto ya que solo pertenecerá a una única VLAN y enviará tramas Ethernet estándar (sin etiquetar) hacia los dispositivos finales (PCs, teléfonos, impresoras, etc).

> switchport access vlan 35

Vinculamos los puertos seleccionados a la VLAN de "Guest", esto para aislar su tráfico en ese dominio broadcast.

### Configuración de puertos troncales:

> interface range FastEthernet 0/1 - 3, GigabitEthernet 0/1

Aqui lo que hacemos es seleccionar los puertos de interconexión con el Router, el WLC y los demás switches.

> switchport mode trunk

Definimos las conexión como truncal, esto para poder manejar por el mismo medio físico el tráfico de las diferentes VLANs que tenemos en nuestra topología mediante el uso de etiquetas para identificar de donde viene cada VLAN

> switchport trunk native vlan 99

Se define la VLAN 99 como una VLAN nativa, por lo que el tráfico de su información no va a llegar con etiqueta de VLAN (esto por ser la de administración)

> exit

Bajamos un nivel jerarquico 

> copy running-config startup-config

En este paso final lo que hacemos es asegurarnos que a la hora de apagar o reiniciar los cambios no se pierdan, pasando la información de la memoria volátil a la memoria no volátil






***

# Acta 2: Realización

### Acta 2.0

**Fecha:** 14 de Septiembre 2026

**Lugar:** Campus Universidad de la Sabana

** Personas implicadas **

1. Juan Esteban Bustos 
2. Juan David Ortiz Rendon
3. Luis Felipe Bonilla Patino

**Objetivo del día**

Comprender y aplicar conocimientos de cableado estructural, generando la práctica a la hora de la aplicación en el caso del laboratorio y dominar el cableado de nuestra sala de redes.

**Actividades realizadas**

1. Comprender el cableado: Se hice una recapitulación de los conceptos previos vistos en clase y una lluvia de ideas de las practicas que se hicieron en compañía del profesor. Adicionalmente se hizo la practica aplicando lo charlado previamente en nuestro archivo del laboratorio. 

**Hora:** 11:10AM - 12:20PM

**Estado:** Finalizado

**Validación revisión**

Luis Felipe Bonilla Patino

### Acta 2.1






