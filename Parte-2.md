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


### Configuración WLC[10]

Para este paso final vamos a configurar el controllador que nos va a ayudar a que nuestros dispositivos de red inalambricos tengan acceso a internet y puedan navegor como cualquier otro dispositivo. 

<img width="767" height="629" alt="image" src="https://github.com/user-attachments/assets/9fba05d9-7c19-4e12-99e1-0cfb11459930" />

Aquí en esta primera imgane podemos identificar la configuración base de nuestro controlador, definimos los parametros básicos del sistema como por ejemplo el nombre del equipo. 

<img width="2128" height="756" alt="image" src="https://github.com/user-attachments/assets/54ad97e1-1e70-4d08-b1a4-57e3d53b4c80" />

Aquí es donde configuramos las interfaces virtuales, donde podemos visualisar las redes lógicas mapeadas en el controlador, como la son la 99 (172.21.9.2), la 80(172.21.4.3)

<img width="2133" height="1154" alt="image" src="https://github.com/user-attachments/assets/59dd623a-dbd3-4fd0-bd06-735be4e0f124" />

En la sección WLANs, el controlador gestiona los identificadores de servicio inalámbrico broadcasted por el Access Point (LAP1):

* Guest: Configurada en la VLAN 35 con políticas de seguridad adaptadas (como WPA2-PSK).

* Internal: Configurada en la VLAN 80 para el acceso del personal o usuarios internos de la red SOHO.

<img width="2131" height="751" alt="image" src="https://github.com/user-attachments/assets/de949953-a5b5-4c90-a129-aeda03c3ae49" />

En la pestaña WIRELESS -> Access Points -> All APs, se confirma que el LAP1 (modelo AIR-CAP3702I-A-K9) se ha comunicado exitosamente con el controlador mediante el túnel CAPWAP.

Aquí podemos observar su dirección IP asignada (172.21.9.10), su dirección MAC, el estado administrativo en Enabled y el estado operacional en REG (Registrado), lo que valida que el Access Point ya está recibiendo la configuración de las redes Wi-Fi creadas en el WLC.

<img width="682" height="733" alt="image" src="https://github.com/user-attachments/assets/12fb4dbb-c0b8-4f04-acfc-cdf0a0a23755" />

Finalmente digitamos los datos que habíamos puesto previamente en la configuración desde el dispositivo celular y validamos que este funcionando correctamente. 

A pesar de comprobar que toda la estructura lógica (interfaces dinámicas, SSIDs, la IP del WLC en el servidor DHCP y el etiquetado de los enlaces troncales y de acceso) estaba configurado correctamente, la asociación automática no terminó de funcionar. Concluimos que este comportamiento responde a una limitación técnica del simulador Cisco Packet Tracer respecto a la negociación del protocolo CAPWAP, un problema de sincronización y emulación que suele presentarse en entornos virtuales similares.

### Tabla de direccionamiento

<img width="640" height="1223" alt="image" src="https://github.com/user-attachments/assets/5a73fd0c-3693-41cb-a3ea-6b177c945882" />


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

# Uso de IA: Gemini 3.6 flash

Mensaje: 

> ¿Por qué pudo haber fallado la configuración de nuestro WLC? 

Respuesta: 

> El fallo de asociación del WLC (WLC 3504) con el Access Point (LAP 3702i) y la consecuente falta de conexión DHCP en los dispositivos móviles se debió a las siguientes posibles causas principales identificadas durante las pruebas:Descarte de tráfico CAPWAP en Capa 2 (Error ICMP Destination Unreachable): Al revisar el modo simulación, noto que los paquetes CAPWAP del LAP se descartaban en el switch SW1_Intranet. Esto ocurrie inicialmente por un desajuste en los modos de puerto:Enlace WLC-Switch: Si el puerto de SW1_Intranet no estaba configurado explícitamente como enlace troncal (switchport mode trunk), el switch descartaba el tráfico destinado a transportar múltiples VLANs (35 e internal 80).Puerto del LAP: El puerto en SW2_Intranet debía configurarse en modo acceso (switchport mode access) y asignarse a la VLAN 99 de administración (switchport access vlan 99) para estar en el mismo dominio de broadcast que la IP de gestión del WLC (172.21.9.2).   Enlaces Inter-Switch: Los enlaces troncales entre SW1 y SW2 debían permitir el paso del tráfico etiquetado de la VLAN 99.Limitaciones de emulación en Cisco Packet Tracer: A pesar de haber validado que toda la configuración lógica en la CLI y la asignación manual de IP en la GUI eran teóricamente correctas, el simulador puede presentar bugs documentados en la negociación de túneles CAPWAP. Al intentar ingresar a menús avanzados del WLC, el software arroja la alerta "This feature is not supported in Packet Tracer", lo que confirma que el motor del simulador bloquea o no procesa adecuadamente la sincronización final entre el controlador y el AP.


***

Mensaje: 

> Puedes ayudarme listando los comandos de configuraciones para familiarizarme más y entender más a fondo sobre temas de configuración por comandos en Cisco? 

Respuesta: 

> Basándome en los documentos y fuentes proporcionadas sobre la configuración de equipos de red Cisco, aquí tienes el listado de los comandos básicos de configuración para switches y routers:Nombrar el switch / router: Switch(config)# hostname name   Establecer la contraseña del modo privilegiado: Switch(config)# enable secret password   Entrar a la configuración de la línea de consola: Switch(config)# line console 0   Establecer la contraseña de consola: Switch(config-line)# password password   Requerir inicio de sesión en consola/VTY: Switch(config-line)# login   Entrar al modo de configuración de líneas virtuales (VTY): Switch(config)# line vty 0 15   Establecer la contraseña de VTY (Telnet): Switch(config-line)# password password   Configurar un mensaje de bienvenida (Banner MOTD): Switch(config)# banner motd # message #   Configurar la interfaz de VLAN: Switch(config)# interface vlan number   Asignar dirección IP a una interfaz: Switch(config-if)# ip address address mask   Configurar un puerto para modo de acceso: Switch(config-if)# switchport mode access   Asignar una VLAN de acceso a un puerto: Switch(config-if)# switchport access vlan number   Configurar la velocidad del puerto a 100 Mbps: Switch(config-if)# speed 100   Configurar el modo dúplex a full: Switch(config-if)# duplex full   Configurar la velocidad en autoconfiguración: Switch(config-if)# speed auto   Configurar el dúplex en autoconfiguración: Switch(config-if)# duplex auto   Activar una interfaz (No apagar): Switch(config-if)# no shutdown   Configurar la puerta de enlace predeterminada (Default Gateway): Switch(config)# ip default-gateway address   Habilitar la autenticación HTTP usando una base de datos local: Switch(config)# ip http authentication enable   Configurar el servicio HTTP en el switch: Switch(config)# ip http server   Crear un mapeo estático en la tabla de direcciones MAC: Switch(config)# mac-address-table static mac-address vlan { 1-4096, ALL } interface interface-id   Guardar los cambios de configuración: Switch# copy running-config startup-config   Desactivar la búsqueda de DNS no deseada: R1(config)# no ip domain-lookup   Eliminar la base de datos de VLAN: Switch# delete flash:vlan.dat   Eliminar la configuración de inicio (Startup-config): Switch# erase startup-config   


***

### Qué análisis tuvimos al respecto frente a la ayuda de la IA?

Nosotros ya teníamos conocimientos previos vistos en clase sobre algunos temas de configuración por comandos, sin embargo no lo teniamos muy familiarizado a la hora de la practica, por lo que la IA nos ayudo mucho a terminar de sentar esas bases de configuración para este laboratior. Adicionalmente con el problema que tuvimos con el WLC intentamos muchas de las cosas que nos llego a recomendar sin embargo no dimos con el chiste y no pudimos realizar el proceso de forma correcta, por lo que el diagnostico que nos dió nos da más o menos una idea, sin embargo intentamos hacer las solcuiones que logramos identificar y aún así siguio sin funcionar.














