## Parte 3: Pruebas y verificaciones técnicas


***


### **1. Verificación de la asignación de direcciones IP y máscaras:**

Aquí queremos comprobar que los nodos terminales (los computadores, el Smartphone, la tablet y la laptop) y los servidores se le haya sido asignado correctamente su dirección IP, default gateway, mascara de subred, servidor DHCP y servidor DNS siguiendo el Subneteo realizado.

Para ello, en los PCs, laptop y servidores se usará el comando `ipconfig /all`, y para los routers y switches desde CLI se usa `show ip interface brief`.

<img width="635" height="417" alt="image" src="https://github.com/user-attachments/assets/cadf58ef-6f86-4d6b-960f-aa17c3a8fcb6" />

Se tomó como ejemplo el PC2: Pudimos observar que las asignaciones en los nodos terminales se realizaron con éxito.


Se tomo como ejemplo el Switch 3 (SW3) Y R_SOHO: En los Switches las direcciones IP aparecen como "unassigned" ya que son puertos de capa 2, simplemente estos transportan las tramas dentro de sus VLANs. Además, se muestra que los primeros puertos (6 puertos) tienen cables conectados por lo que físicamente esto esta bien. Por último cuando se muestra el estado "up/up" con la dirección IP `172.21.9.4` nos dice que la VLAN 99 esta activa por medio de los enlaces troncales y que el Switch ya es accesible dentro de la red local.

<img width="686" height="505" alt="image" src="https://github.com/user-attachments/assets/e3c1c858-d480-4c67-b93d-7e5edb6b92cc" />

En el Router se puede observar como las direcciones fueron asignadas y sus interfaces de capa 3 están activas en los estados "Status" y "Protocol"

<img width="680" height="237" alt="image" src="https://github.com/user-attachments/assets/8e9dc24e-18e7-4f5d-a396-91768046db60" />


***

### **2. Verificación de creación y estado de las VLANs:**

Aquí lo que queremos validar es que efectivamente las VLANSs 35 (Guest), 80 (Internal), 40 (Server_TI) y 99 (Native) existan en cada uno de los switches, que estén activas y que los puertos estén asignados a su VLAN.

Para ello, en los switches utilizamos el comando `show vlan brief`

<img width="632" height="300" alt="image" src="https://github.com/user-attachments/assets/587edd8f-a978-4eca-91a5-2c2df2e0792d" />

Tomamos como ejemplo el Switch 3 (SW3): Aquí validamos que las 4 VLANs han sido creadas y que están activas en el switch. Además, podemos ver como los puertos de acceso (Fa0/3 y Fa0/6) fueron asignados a sus VLANs según lo que esté conectado, y las interfaces de interconexión (Fa0/1 y Fa0/2) y la Vlan 99 no aparecen porque son los enlaces troncales.


***

### **3. Verificación de enlaces troncales (Trunks):**

Aqui queremos validar que las interfaces inter-switch y la conexión con R_SOHO operen en modo troncal y que compartan la VLAN 99. Usaremos el comando `show interfaces trunk` en el switch 3 como ejemplo.

<img width="566" height="287" alt="image" src="https://github.com/user-attachments/assets/8ce87425-c633-46b4-93b7-1a56aed01ad4" />

Con esto confirmamos que los enlaces troncales operan muy bien. Las interfaces Fa0/1 y Fa0/2 esta configuradas como troncales bajo el estándar IEE 802.1Q y se transmiten tramas de las VLANs.

***

### **4. Verificación de Conectividad Intra-VLAN e Inter-VLAN:**

Acá validamos que los equipos de la misma VLAN se comuniquen entre si, que lleguen a su default gateway, y que los equipos de diferentes VLANs se comuniquen utilizando enrutamiento "inter-VLAN" en el router R_SOHO.

Utilizaremos el comando `Ping` según la prueba que se vaya a realizar

**Para la Misma VLAN: **

Se hace ping con la IP de un Host de la misma VLAN. Para ello entramos al command Prompt de la PC1 y hacemos ping con la PC3 (172.21.0.11) ya que se encuentran en la misma VLAN

<img width="460" height="207" alt="image" src="https://github.com/user-attachments/assets/c49b5343-259b-4c28-93d1-eeaac4dac14a" />

**Para el Gateway: **

Tomaremos la PC1 y haremos ping con su puerta de enlace (172.21.0.1)

<img width="461" height="225" alt="image" src="https://github.com/user-attachments/assets/d662d9ab-f985-4c0b-8f9a-78c1907ba31a" />
 
**Para otra VLAN: **

Haremos ping con la IP de un host de otra VLAN. Para ello tomaremos la PC1 y hacemos ping con la dirección del PC2 el cual pertenece a otra VLAN. Con esto confirmamos que a pesar de que ambas pertenecen a VLANs distintas, con el enrutamiento Inter-VLAN pueden comunicarse.

<img width="487" height="230" alt="image" src="https://github.com/user-attachments/assets/b621b043-4ea2-4b32-ba02-b014fdc31def" />


***

### **5. Verificación protocolo STP:**

Acá hay que validar que el STP esté activo para poder prevenir bucles de capa 2, es decir, en la conexión entre los switches. Además, queremos verificar cual fue el switch elegido para ser el "Puente Raíz". Usaremos el comando `show spanning-tree` sobre el switch 3.

<img width="621" height="446" alt="image" src="https://github.com/user-attachments/assets/58288bc3-e553-46b5-9dab-e245bb4956aa" />

Confirmamos que el STP opera correctamente por cada VLAN en el switch y así prevenir bucles en la topología. Con la salida, podemos identificar la prioridad del switch.

Además, identificamos el dispositivo puente raíz asignando Fa0/1 con ese rol y la interfaz Fa0/2 el rol de puerto designado. Así, los dos puertos estarán en estado "Forwarding" sin bloquear el tráfico.


***

### **6. Verificación de acceso remoto VTY:**

Validaremos que debe ser posible iniciar sesión remota desde un PC a las direcciones IP de administración de los switches y el router R_SOHO. Usaremos el comando `telnet` desde el PC y `show users` en los swtiches y routers.

Como ejemplo, haremos telnet desde la PC2 con la IP de administración del switch 3 (172.21.9.4)

<img width="568" height="137" alt="image" src="https://github.com/user-attachments/assets/d4a35e90-2230-493d-a0f7-38c81cba2d11" />

La linea con el asterisco indica la sesion que abrimos remotamente con la IP 172.21.9.4, confirmando que las lineas virtuales terminales responden como debe ser y que hay conectividad entre el equipo de gestion y el switch usando enrutamiento inter-VLAN.

Ahora desde el switch 3 entraremos al CLI para ver la sesión activa:

<img width="562" height="213" alt="image" src="https://github.com/user-attachments/assets/ba842552-0387-45ba-a726-c99d20b3a86a" />

Con esto confirmamos que las interfaces virtuales terminales ya están configuradas y aceptan unas conexiones remotas, controlando las sesiones desde una red interna (En la imagen se ve el historial de sesiones de Telnet)


***

### **7. Verificación de enrutamiento dinámico WAN:**

Validaremos que los routers de la nube WAN (los routers de la topología) conozcan las rutas públicas de la topología. Como ejemplo tomaremos el router ISP_BOG y utilizaremos `show ip route` para verificar la tabla de enrutamiento, y para ver los vecinos y los estados usaremos show `ip ospf neighbor`.

<img width="786" height="462" alt="image" src="https://github.com/user-attachments/assets/2d481293-6b2e-452f-a3b4-7c6b518c30cb" />

Confirmamos que hay relaciones directas en estado FULL con los routers vecinos con las interfaces serial0/0/0 y serial0/2/1, lo cual permite que al hacer `show ip route` genere rutas hechas dinámicamente usando OSPF (la letra O nos lo indica).


***
### **8. Verificación de la traducción de direccions (NAT/PAT):**

Comprobar que el router R_SOHO traduzca las IPs privadas a la IP pública asignada en su interfaz WAN cuando sale hacia Internet. Utilizaremos `show ip nat translations` para ver la tabla de traducciones activas.

Primero generamos trafico hacia internet, por lo que entramos desde un pc en el web browser y colocamos http://lfbpjebmjdor.net (http://Iniciales_nombres_estudiantes.net).

<img width="1653" height="372" alt="image" src="https://github.com/user-attachments/assets/bb18f3ca-9f66-4a64-b6b7-43eb8741661a" />

Luego ejecutamos `show ip nat translations` y obtenemos:

<img width="626" height="127" alt="image" src="https://github.com/user-attachments/assets/1eb47cdb-4bd6-4d5b-af48-91deeb8013fb" />

Con esto validamos el funcionamiento del NAT con PAT en R_SOHO. Observamos que la IP privada 172.21.4.11 se traduce correctamente a la IP publica 201.250.5.1 asignada a la interfaz externa del router.


***

### **9. Verificación de resolución de nombres (DNS) y Servicio Web (HTTP):**

Confirmaremos que los usuarios dentro de la red SOHO puedan traducir el nombre del dominio personalizado (que en nuestro caso será `http://lfbpjebmjdor.net`) a la IP publica del servidor web y poder cargar la página por el puerto 80, tal y como se solicita en el laboratorio. Utilizaremos el comando `nslookup` y Accederemos desde el Web Browser de un PC al dominio ya mencionado.

<img width="286" height="142" alt="image" src="https://github.com/user-attachments/assets/394b8988-b0e8-4587-af66-05c72ea31416" />

<img width="1648" height="391" alt="image" src="https://github.com/user-attachments/assets/cc2e617c-44c5-4bdf-b729-2f3a7f5ecc44" />


***

# Acta 3: Finalización

## Acta 3.1

**Fecha**: 25-09-2026

**Lugar**: Campus universidad de la Sabana 

** Personas Implicadas **

1. Juan David Ortiz Rendon
2. Luis Felipe Bonilla Patino
3. Juan Esteban Bustos Marin

**Objetivo del día** Revisar cada uno de los requerimientos del laboratorio para validar que se cumplan completamente y garantizar que se puedan realizar todas las pruebas de validación necesarias.


**Registro de actividades**

* Revisar, releer y analizar el pdf proporcionado por el profesor para verificar que se cumpla todo.


**Hora:** 12:00 pm

**Estado:** Finalizado


## Acta 3.2

**Fecha**: 25-09-2026

**Lugar**: Campus universidad de la Sabana 

** Personas Implicadas **

1. Juan David Ortiz Rendon
2. Luis Felipe Bonilla Patino
3. Juan Esteban Bustos Marin

**Objetivo del día** Reunirse en una hora establecida para realizar el video de 5 minutos donde se explique claramente el desarrollo y los resultados obtenidos tras terminar los requerimientos del laboratorio.


**Registro de actividades**

* Establecer un horario donde todos los integrantes tengan disponibilidad

* Organizar las ideas y lo que cada uno de los integrantes explicará en el video

* Grabar cada parte y luego juntar las partes del video

**Hora:** 2:30 pm

**Estado:** Finalizado

## Acta 3.3

**Fecha**: 25-09-2026

**Lugar**: Campus universidad de la Sabana 

** Personas Implicadas **

1. Juan Esteban Bustos Marin

**Objetivo del día** Documentar todas las pruebas realizadas usando comandos para cada una de ellas y adjuntando imágenes para demostrar su funcionamiento


**Registro de actividades**

* Establecer cuantas pruebas se deben realizar

* Documentar cada prueba una por una con imágenes y su explicación

**Hora:** 4:00 pm

**Estado:** Finalizado

**Revisado por:** Juan David Ortiz y Luis Felipe Bonilla
