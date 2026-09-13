# Parte 1: Definición y construcción

Para esta actividad vamos a tener que configurar un entorno más grande, aplicando los conceptos vistos de VLANs y la configuración de diferentes protocolos para poder crear una topología de red más cercana a una de la vida real. Para este laboratorio definimos 3 partes esenciales donde iremos abordando las partes que consideramos importantes para el desarrollo. 

Para este primer apartado vamos a identificar 2 cosas cruciales: 

1. Subneto de las VLANs 
2. Identificación de elementos
3. Escenarios de la topología

## Subneto de VLANs

<img width="748" height="372" alt="Screenshot 2026-09-13 at 1 55 41 PM" src="https://github.com/user-attachments/assets/ba3f317d-b355-402e-bc74-1fc9f5ae2fee" />

Para este primer escenario encontramos el uso de 4 VLANs que van a formar parte de un direccionamiento IPv4[2] que consta de la configuración punto decimal de 4 octetos. En este caso la propuesta dada para manejar por el profesor fue 172.16+X.0.0/16 y teniendo en cuenta que nuestro grupo es el número 5 quedaría de la siguiente manera: 

> 172.21.0.0/16

Para este primer acercamiento no hemos hecho nada con las submascaras para el subneto. Tendiendo en cuenta el direccionamiento identificamos la submarcara: 

> 255.255.0.0 

Ahora que ya sabemos la submascara lo que vamos a hacer es modificarla para que cada grupo de VLANs puedan cumplir con el requerimiento de host necesarios por el problema: 

> VLANs: 35 y 80 = 1022 => 1111111110 (10 bits)

> VLANs: 40 y 99 = 254 => 11111110 (8 bits)

Como para este caso ambos grupos de VLANs requieren de cantidad de host requeridos vamos a tener que reservar 0's de derecha a izquierda en cada[1]:

> 255.255.0.0 => 11111111.11111111.11111111.11000000 (Acá reservamos lo bits para el primer el grupo de VLANs con 1022 host requeridos). Dando una nueva submarcada de 255.255.255.192 (0/26) con un bit incremental de 64 bits. Esto nos da un total de 1024 número de subredes y un total de 62 IP's disponibles. 

> 255.255.0.0 => 11111111.11111111.11111111.00000000 (Acá reservamos lo bits para el primer el grupo de VLANs con 254 host requeridos). Dando una nueva submascara de 255.255.255.0 (0/24) con bit incremental de de 1 bit. Esto nos da un total de 256 número de subredes y un total de 254 IP's disponibles.
  