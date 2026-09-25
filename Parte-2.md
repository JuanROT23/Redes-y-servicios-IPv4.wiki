# Parte 2: Comandos y Configuración

Para esta segunda parte nos centramos en dos cosas en especifico. La primera tener clara todas las conexiones que se tenían que hacer para que cada dispositivo este conectado. Y la segunda, empezar a ir configurando cada interfaz, cada VLAN, cada DNS y NAT, ya que en la parte anterior hicimos una de las partes más importantes de este laboratorio. 


***
## Conexiones

Para este apartado implementamos todos los elementos de la topología y dentro del salón en el que se esta manejando todo el cableado estructurado. 

<img width="1234" height="475" alt="Screenshot 2026-09-15 at 7 38 46 PM" src="https://github.com/user-attachments/assets/ec765f18-0d17-4d72-ae73-6d38f7aa6fcd" />

Como podemos observar se hicieron todas las conexiones, aunque para este caso solo vamos a utilizar 4 de los computadores que ya venían instalados en el documento base. Adicionalmente le añadimos todos los elementos restantes para el laboratorio, como lo fueron las impresoras, laptop y smartphone. 

> Todos estos elementos los conectamos en función de las bases principales del cableado estructural[3], la que nos indica una forma de estructuración de redes de tal manera que sea fácil de manera en ampliaciones y en manejo en general.

Para este caso todos los dispositivos están conectados al patch panel B para generar el manera adecuado del cableado dentro de la sala de redes como se puede evidenciar en la foto.

<img width="721" height="913" alt="Screenshot 2026-09-15 at 7 53 18 PM" src="https://github.com/user-attachments/assets/cd9f940e-714a-4ee5-95cf-35ce17d54a86" />


De aquí para adelante nos dedicamos a interconectar cada dispositivo mediante el patch panel de interconexión, organizando también los dispositivos por racks. Interconectando cada rack de la siguiente manera: 

<img width="2500" height="309" alt="Screenshot 2026-09-16 at 7 34 42 PM" src="https://github.com/user-attachments/assets/0f86f92f-a060-4e88-9510-b2e3bb7ab4f1" />

Finalmente nos quedaría interconectado todo el sistema de la siguiente manera: 

<img width="1800" height="600" alt="Screenshot 2026-09-16 at 7 36 46 PM" src="https://github.com/user-attachments/assets/af2879e5-761d-4b4f-9bc1-bca109e8f256" />


***


## Configuración de dispositivos dentro de la topología: 

En esta segunda parte vamos describir el proceso de configuración aplicado a los switches de nuestra red Soho (SW1_Intranet, SW2_Intranet y SW3_Intranet). Veresmos el proceso de configuración segmentado por 2 partes, switches (el checklist propuesto por el profesor) y las VLANs.

<img width="1381" height="598" alt="image" src="https://github.com/user-attachments/assets/3239254a-413a-4dcd-a77d-a466aedc833c" />

### Configuraciones base:

Para este primer acercamiento de configuración simplificamos el proceso de explicación en los comandos que más utilizamos para no repetir imagenes siempre, por lo que a continuación les mostramos los comandos utilizados (estos comandos fueron tomados de [4] y de los materiales propuestos por el profesor Juan Manuel Aranda King con ayuda de la IA): 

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


### Configuración de routers: 

Para este acercamiento se identificó el router borde (R_soho) para cumplir 3 acciones importantes en nuestro sistema:

1. Enrutamiento entre dominios broadcast.

2. Traducciones de direcciones IP privadas a públicas para que nuestros dispositivos puedan comunicarse con internet.

3. Enrutamiento dinámico (OSPRF).

> interface FastEthernet 0/0
> no shutdown

La combinación de estas dos lineas de comandos encienden la interfaz física principal. En Router-on-a-Stick, la interfaz física se mantiene encendida sin una IP asignada de manera directa.

> interface FastEthernet 0/0.40

Creamos una dubinterfaz lógica asociada al puerto físico.

> encapsulation dot1Q 40

Aqui definimos el protocolo de encapsulado.

> ip address 172.21.8.1 255.255.255.0

Asignamos la dirección IP que va a servir como la puerta por defecto 

> ip helper-address 172.21.8.2

Convertimos el router en un agente de retransmisión DHCP. Transformando las solicitudes DHCP de difusión local en mensajes de unidifución dirigidos hacia la IP central del servidor DHCP

### Traducción de direcciones: NAT

> ip nat inside

Designamos la la interfaz como la zona interna/privada del proceso NAT.

> ip nat outside

Aqui designamos la interfaz hacia el proveedor de servicios (ISP) como la zona externa / pública del proceso NAT.

> access-list 1 permit 172.21.0.0 0.0.255.255

Definimos una Lista de Control de Acceso que identifica todo el bloque de subredes privadas internas elegibles para la traducción IP. El parámetro 0.0.255.255 corresponde a la máscara wildcard.

> ip nat inside source list 1 interface FastEthernet 0/1 overload

Habilitamos la Traducción de Direcciones por Puerto.

### Enrutamiento dinámico con OSPF[6]:

> router ospf 1

Activamos el proceso del protocolo de enrutamiento dinámico OSPF con el Identificador de Proceso local 1.

> network 172.21.0.0 0.0.255.255 area 0

Publicamos las subredes de la LAN SOHO e ingresa sus interfaces al Área.

> network 201.250.5.0 0.0.0.255 area 0

Publicamos el enlace WAN hacia el ISP en el Área 0.

> exit

Bajamos un nivel jerárquico en la configuración 

> copy running-config startup-config

Guardamos la información de manera permanente

Ahora es importante aclarar, por qué utilizamos OSPF? 

En este caso la razón directa por la cual encontramos OSPF la mejor opción es porque es un estándar abierto multiproveedor que utiliza un algoritmo de estado de enlace (Dijkstra) para calcular la ruta de menor costo basándose en el ancho de banda, lo que garantiza una rápida convergencia sin bucles de enrutamiento y una excelente escalabilidad jerárquica por áreas que optimiza el consumo de CPU y memoria en los routers al propagar cambios en la red[7].

### Configuración DNS Server y DHCP 

**DHCP**

<img width="697" height="738" alt="image" src="https://github.com/user-attachments/assets/9386213b-a230-49f4-a256-6ada052b2ac6" />

En esta imagen podemos observar como se activa el proceso de DHCP que se basa en el proceso DORA[8]. En este caso nosotros solo tuvimos que asignarle una dirección IP y activar los servicios, definiendo cada VLAN con su mascara (si es necesario también el del WLC y DNS) según el subneteo previamente realizado y el inicio de la dirección IP.

Cómo funciona?  

**D:** Discover 

Acá es cuando un dispositivo nuevo sin una dirección IP pregunta si hay un servidor DHCP activo para poder pasar a los diferentes procesos.

**O:** Offer

Acá es donde nuestro DHCP server dice: "Si estoy yo, tengo estas direcciones con sus parámetros", es decir, le ofrece al nuevo disposito una dirección Ip.

**R** Request

El dispositivo nuevo acepta la oferta dada por el servidor DHCP

**A:** Acknowledgment

El servidor recibe la aceptación y registra en su tabla para que el nuevo dispositivo tenga acceso a la dirección IP

**DNS**

Este es un protocolo de la capa de aplicación encargado de mapear o traducir el nombre de dominio que utilizamos en nuestra aplicación [9]. Este lo configuramos en la parte de servicios del servidor DNS, aclarando la dirección y el nombre que utilizamos.

<img width="1386" height="800" alt="image" src="https://github.com/user-attachments/assets/ce147ac2-6859-4331-b172-f79b1dafe654" />

Para la configuración del DNS seguimos las instrucciones dadas por el profesor, poniendo primero nuesrtas inciales y el dominio .net

Bajo esta configuración cualquier dispositivo puede ingresar por medio de la web todos los dispositivos que estén en la topología desde que haya sido configurados correctamente. 

Además configuramos el server HTTP, para activar este proceso y seguidamente modificamos el texto para que dijera un mensaje al ingresar a la página.

<img width="1370" height="900" alt="image" src="https://github.com/user-attachments/assets/12fe1999-d73f-4785-bb55-651c24e53008" />

Acá prendimos el servicio.

<img width="1386" height="900" alt="image" src="https://github.com/user-attachments/assets/fc6dda31-0f69-4cd4-9f15-82004817175f" />

Y acá modificamos la información en pantalla.


### Configuración WLC

Para este paso final vamos a configurar el controllador que nos va a ayudar a que nuestros dispositivos de red inalambricos tengan acceso a internet y puedan navegor como cualquier otro dispositivo. 

<img width="767" height="629" alt="image" src="https://github.com/user-attachments/assets/9fba05d9-7c19-4e12-99e1-0cfb11459930" />

Aquí en esta primera imgane podemos identificar la configuración base de nuestro controlador, definimos los parametros básicos del sistema como por ejemplo el nombre del equipo. 

<img width="2130" height="1154" alt="image" src="https://github.com/user-attachments/assets/8e8a6a8f-f93f-4b0e-8aa7-fc21954f0c70" />

Aquí es donde configuramos las interfaces virtuales, donde podemos visualisar las redes lógicas mapeadas en el controlador, como la son la 99 (172.21.9.2), la 80(172.21.4.3)

<img width="761" height="825" alt="image" src="https://github.com/user-attachments/assets/167c822d-1268-435a-b99a-1c6aefb94fde" />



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

**Fecha:** 16 de septiembre de 2026

**Lugar:** Campus Universidad de la Sabana

** Personas implicadas **

1. Luis Felipe Bonilla 

2. Juan Esteban Bustos

**Objetivo del día:** Empezar con la configuración básica de switches y VLANs basandonos en los requerimientos del problema, siguiendo el paso a paso propuesto por el profesor e identificar esos procesos claves del proceso de configuración.

**Actividades realizadas:** 

1. Generar los comandos y aplicarlos dentro del apartado de configuraciones. 

2. Validar los procesos que acabos de realizar.

**Hora:**

11:10 PM - 1:00 PM 

5:00 PM - 8:00 PM 

**Estado:** 

Finalizado

**Validación revisión**

Juan David Ortiz Rendon

### Acta 2.2

**Fecha:** 

21 de septiembre de 2026

**Lugar:**

Campus Universidad de la Sabana y virtualidad

**Personas Implicadas:**

1. Juan Esteban Bustos Marín

2. Juan David Ortiz Rendon 

3. Luis Felipe Bonilla Patino

**Objetivo del día:**

Realizar la confirguración de los routers y hacer la respectiva validación

**Actividades realizadas:**

* Implementar los comandos para la configuración de routers 

* Validación posterior de los procesos de configuración 

**Hora:**

11:20 AM - 1:00PM 

6:00 PM - 8:00PM

**Estado:** Finalizado

** Validado por:**

Luis Felipe Bonilla Patino

### Acta 2.3

**Fecha:**

22 de Septiembre de 2026

**Lugar:**

Campus Universidad de la Sabana

**Personas implicadas:**

1. Luis Felipe Bonilla Patino 
2. Juan Esteban Bustos Marin 
3. Juan David Ortiz Rendon

**Objetivo de la sesión:**

Analizar, comprender y realizar los procesos de configuración DNS y las respectivas pruebas necesarias.

**Actividades realizadas:**

Configuración del DNS y validación de funcionamiento

**Hora:** 

9:20 AM - 11:50 AM 

1:30 PM - 3:00 PM

**Estado:**

Finalizado

**Revisado por:**

Juan Esteban Bustos Marin


***

# Uso de IA:










