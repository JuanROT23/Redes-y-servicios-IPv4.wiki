# Parte 1: Definición y construcción

Para esta actividad vamos a tener que configurar un entorno más grande, aplicando los conceptos vistos de VLANs y la configuración de diferentes protocolos para poder crear una topología de red más cercana a una de la vida real. Para este laboratorio definimos 3 partes esenciales donde iremos abordando las partes que consideramos importantes para el desarrollo. 

Para este primer apartado vamos a identificar 2 cosas cruciales: 

1. Subneto de las VLANs 
2. Identificación de elementos
3. Escenarios de la topología

## Subneto de VLANs Y host requeridos

<img width="748" height="372" alt="Screenshot 2026-09-13 at 1 55 41 PM" src="https://github.com/user-attachments/assets/ba3f317d-b355-402e-bc74-1fc9f5ae2fee" />

Para este primer escenario encontramos el uso de 4 VLANs que van a formar parte de un direccionamiento IPv4[2] que consta de la configuración punto decimal de 4 octetos. En este caso la propuesta dada para manejar por el profesor fue 172.16+X.0.0/16 y teniendo en cuenta que nuestro grupo es el número 5 quedaría de la siguiente manera: 

> 172.21.0.0/16

Para este primer acercamiento no hemos hecho nada con las submascaras para el subneto. Tendiendo en cuenta el direccionamiento identificamos la submarcara: 

> 255.255.0.0 

Ahora que ya sabemos la submascara lo que vamos a hacer es modificarla para que cada grupo de VLANs puedan cumplir con el requerimiento de host necesarios por el problema: 

> VLANs: 35 y 80 = 1022 => 1111111110 (10 bits)

> VLANs: 40 y 99 = 254 => 11111110 (8 bits)

Como para este caso ambos grupos de VLANs requieren de cantidad de host requeridos vamos a tener que reservar 0's de derecha a izquierda en cada[1]:

> 255.255.0.0 => 11111111.11111111.11111100.00000000 (Acá reservamos lo bits para el primer el grupo de VLANs con 1022 host requeridos). Dando una nueva submarcada de 255.255.252.0 (0/22) con un bit incremental de 4 bits. Esto nos da un total de 1024 número de subredes y un total de 62 IP's disponibles. 

> 255.255.0.0 => 11111111.11111111.11111111.00000000 (Acá reservamos lo bits para el primer el grupo de VLANs con 254 host requeridos). Dando una nueva submascara de 255.255.255.0 (0/24) con bit incremental de 1 bit. Esto nos da un total de 256 número de subredes y un total de 254 IP's disponibles.


***

<img width="296" height="324" alt="Screenshot 2026-09-13 at 2 26 25 PM" src="https://github.com/user-attachments/assets/544c2ce4-4bd0-4874-9ade-79d103ca9b18" />

Para este segundo caso ya manejamos es un red empresarial con servidores pero aún nos siguen requiriendo una cantidad de host especifica, en este caso son 10 host. 

> Dirección IP: 203.0.113+X.0/23 => 203.0.118.0/23

> 255.255.254.0 => 10 = 10100 (5 bits) => 11111111.11111111.11111111.11110000 (acá reservamos los bits para los 10 host requeridos).
Dando una nueva submascara de 255.255.255.240 (0/28) con bit incremental de 16. Esto nos da un total de 32 subredes con un total de 14 IP's disponibles. 


***

<img width="647" height="264" alt="Screenshot 2026-09-13 at 2 35 09 PM" src="https://github.com/user-attachments/assets/84d94873-c540-48ff-abd3-cf4112ceac89" />

Finalmente el ultimo escenario identificamos la IP 97.110.80+X.0/24. Dandonos como resultado la que vamos a usar para este experimento: 

> 97.110.85.0/24


***

# Acta 1: Definición

**Fecha**: 10 Septiembre 2026

**Lugar**: Campus universidad de la Sabana 

** Personas Implicadas **

1. Juan David Ortiz Rendon
2. Luis Felipe Bonilla Patino
3. Juan Esteban Bustos Marin

**Objetivo del día**

Comprender y leer atentamente el laboratorio. Identificar esos primeros aspectos generales como las configuración de submascaras para los requerimientos de host y finalmente familiarizarnos con la topología.

**Registro de actividades**

1. **Analizando los contenidos:** Acá nos sentamos a revisar de manera continua y crítica que requería este laboratorio y que conocimientos previos teníamos que tener para realizarlo. 

**Hora:** 11:00AM - 12:00PM

**Estado:** Finalizado

2. **Realización de ecuaciones y VLSM:** Acá identificamos cuáles eran las direcciones IP y que requerimientos de host nos estaban pidiendo para cumplir con las condiciones del laboratorio.

**Hora:** 2:00PM - 3:00PM

**Estado:** Finalizado 

### Decisiones tomadas: 

**Decisión 1:** Subneteo para requerimientos del host

> Justificación: Para este primer acercamiento sabíamos que teníamos que cumplir con unos requerimientos para los host, identificamos las redes, sus respectivas subredes y realizamos el respectivo proceso de subneteo visto en clase, esto para cumplir con el requerimiento del laboratorio y expandir nuestro conocimiento frente a subnetio y configuración de redes.

### Pendientes: 

1. Configuración de VLANs
2. Configuración de protocolos
3. Pruebas técnicas de funcionamiento

### Validación revisión

Juan David Ortiz Rendon

# Uso de IA:

Para este primer acercamiento de nuestro laboratorio no tuvimos que hacer uso de IA ya que el subneteo visto en clase nos sirvio para realizar este proceso. Simplemente se realizo una validación.

**Mensaje:**

> Podrías validar con la información que te mande de las IP el subneteo que realicé?

**Respuesta:**

> Tras revisar el subneteo para el Grupo 5, se confirma que el cálculo binario y las máscaras resultantes son totalmente correctos: para el Escenario 1 de la red SOHO (172.21.0.0/16), el primer grupo de VLANs (35 y 80) requiere 10 bits de host ($2^{10}-2 = 1022$ IPs útiles), generando una máscara 255.255.252.0 (/22) con 64 subredes de 1022 IPs cada una, mientras que el segundo grupo (VLANs 40 y 99) necesita 8 bits de host ($2^8-2 = 254$ IPs útiles), resultando en una máscara 255.255.255.0 (/24) con 256 subredes de 254 IPs disponibles; para el Escenario 2 de Servidores (203.0.118.0/23), alojar 10 hosts exige 4 bits de host ($2^4-2 = 14$ IPs útiles), lo que ajusta la máscara a 255.255.255.240 (/28) ofreciendo 32 subredes con saltos de 16 y 14 IPs útiles por subred; finalmente, el Escenario 3 para la red WAN se calcula correctamente como 97.110.85.0/24 ($80 + 5 = 85$).

**Validación:** 

Acá realmente lo que hicimos fue retroceder pasos en la lecturar propuestas para las clases hasta llegar a la clase de subneteo y revisar nuevamente si los resultados que nos habían dado hacen sentido y si fue así.


