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


## Configuración de VLANs

1. Configurar y crear las VLANs:

En los 3 Switches se pone

<img width="692" height="592" alt="image" src="https://github.com/user-attachments/assets/cfe07daa-5f24-4876-bbec-e801207bebc8" />

Y con el comando "show vlan brief" se observa que se crean las Vlans

<img width="723" height="277" alt="image" src="https://github.com/user-attachments/assets/3d2d6858-172d-475a-a784-c96ae24a935c" />


2. Asignar Puertos de Acceso en:

SW2_Intranet

<img width="678" height="247" alt="image" src="https://github.com/user-attachments/assets/be21fb63-c17a-4ac5-b015-b957cbee5c7f" />

SW3_Intranet

<img width="677" height="262" alt="image" src="https://github.com/user-attachments/assets/fed25dd1-76da-41f9-9b4b-0a6f2c7025fc" />

3. Configurar enlaces truncales:

Se hace en todos los switches

<img width="950" height="427" alt="image" src="https://github.com/user-attachments/assets/5a482491-8516-4603-a735-f5c7340f1ef5" />

sale:
<img width="605" height="248" alt="image" src="https://github.com/user-attachments/assets/6361fffc-9e87-4394-9836-f2b675ae7b5a" />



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






