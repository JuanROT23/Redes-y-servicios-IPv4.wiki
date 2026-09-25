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

Aqui queremos validar que las 



***

### **4. Verificación de Conectividad Intra-VLAN e Inter-VLAN:**

Acá validamos que los equipos de la misma VLAN se comuniquen entre si, que lleguen a su default gateway, y que los equipos de diferentes VLANs se comuniquen utilizando enrutamiento "inter-VLAN" en el router R_SOHO.

Utilizaremos el comando `Ping` según la prueba que se vaya a realizar

### Para la Misma VLAN: 
Se hace ping con la IP de un Host de la misma VLAN. Para ello entramos al command Prompt de la PC1 y hacemos ping con la PC3 (172.21.0.11) ya que se encuentran en la misma VLAN

<img width="460" height="207" alt="image" src="https://github.com/user-attachments/assets/c49b5343-259b-4c28-93d1-eeaac4dac14a" />

### Para el Gateway: 
Tomaremos la PC1 y haremos ping con su puerta de enlace (172.21.0.1)

<img width="461" height="225" alt="image" src="https://github.com/user-attachments/assets/d662d9ab-f985-4c0b-8f9a-78c1907ba31a" />
 
### Para otra VLAN: 
Haremos ping con la IP de un host de otra VLAN. Para ello tomaremos la PC1 y hacemos ping con la dirección del PC2 el cual pertenece a otra VLAN. Con esto confirmamos que a pesar de que ambas pertenecen a VLANs distintas, con el enrutamiento Inter-VLAN pueden comunicarse.

<img width="487" height="230" alt="image" src="https://github.com/user-attachments/assets/b621b043-4ea2-4b32-ba02-b014fdc31def" />










