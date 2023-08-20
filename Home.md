# Laboratorio de Administración de Redes #1

***

## 1. Introducción

Para la primera práctica de laboratorio del curso de Administración de Redes, al grupo de trabajo se le dio la tarea de realizar el montaje de una topología de red empresarial dada por el docente en Cisco Packet Tracer, para entre tantos objetivos de la práctica, hacer un repaso de los conceptos relacionados con redes LAN e IPv4. Para ello, al grupo de trabajo se le pidió ya dentro de la topología dada, desarrollar un esquema de direccionamiento IPv4de acuerdo a las necesidades de la red, hacer las configuraciones de los dispositivos, servicios y demás dentro de la topología, entre otros requerimientos que se irán abordando a lo largo del informe de laboratorio. Cabe mencionar que a lo largo de la creación de la topología y la configuración de dispositivos y servicios, el grupo de trabajo se rigió de acuerdo a los pasos a seguir en el procedimiento dado por el profesor, así como el material de estudio para poder manejar un trabajo organizado y fácil de exponer tanto en el presente informe de laboratorio como en el video expuesto al docente, en donde se responde los ítems y preguntas existentes en el documento entregado por el docente.

***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Después de revisar los ítems y requerimientos del laboratorio, el grupo de trabajo hizo uso de la topología de red empresarial para detectar los distintos dispositivos con los que el grupo de trabajo iba a trabajar, separándolos a partir de si eran dispositivos intermedios o terminales. En el caso de los dispositivos terminales se podían evidenciar 8 PC's enumerados consecutivamente, 2 impresoras, 4 ip phones, aparte de los servidores. En el caso de los dispositivos intermedios, se podían evidenciar 6 routers, 1 multilayer switch y 6 switches. A continuación se puede apreciar una imágen con la topología de red, en donde los dispositivos intermedios están señalizados con un color rojo y los dispositivos terminales con un color azul.

![Image1](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/94ddcdb7aa03958b6a7a0963f685f346b2151d45/1_se%C3%B1alizado.jpg)
> Imagen 1 - Topología de red con dispositivos clasificados.


### 2.2 Sala de Redes

4 de los routers estan asignados como Internet Service Providers, uno para Internet, uno para Bogotá, uno para Madrid y el FL que conecta Bogotá y Madrid. A esto se le añade la intranet de Bogota que se conecta al ISP de Bogotá, esta intranet esta conformada por una zona demilitarizada (DMZ) que contiene un servidor WEB y otro DNS, y 3 switches que conectan 4 computadores, 2 ip phones, 2 impresoras y un servidor DHCP al resto de la topología. Similarmente, la intranet de Madrid cuenta con la misma estructura, excepto por el servidor DHCP y la zona DMZ.

![Tabla 1]()
> Tabla 1 - .


### 2.3 Topología

Para el caso de esta práctica de laboratorio, la topología de red empresarial fue previsualizada, o mejor dicho ya venía prediseñada gracias al docente, es decir, dentro del documento dado al grupo de trabajo, en el apartado de "Procedimiento", en la figura 1 del documento (ver al final del párrafo) se podía visualizar la topología con la que se trabajó este laboratorio, en donde están presentes: una Zona Desmilitarizada donde se encuentran un servidor WEB y un servidor DNS con su respectivo switch. Así, también contamos con una sede, o mejor dicho red LAN llamada INTRANET en Bogotá con sus respectivos dispositivos, así como una red LAN llamada INTRANET en Madrid y la WAN Internet donde se encuentran los routers interconectados entre si (mejor identificador como ISP).

![Image2](https://github.com/CamiloSanchezCuestas/PrimerLab/blob/170ed084f74802b4097dc8350ac9a0eae2121ae3/2.png)
> Imagen 2 - Topología de red señalizada por redes LAN y WAN.

#### 2.3.1 Subneteo



![Imagen 3]()
> Imagen 3 - .


#### Direccionamiento



![Image 4]()
> Imagen 4 - .



![Image 5]()
> Imagen 5 - .

 
***

## 3. Configuración y Verificación.

### 3.1 Configuración básica


#### 3.1.1 Configuración básica switches y routers


#### 3.1.2 Configuración básica controlador


#### 3.1.3 Configuración hosts


#### 3.1.4 Configuración servidores


### 3.2 .

#### 3.2.1 Configuración avanzada (Wireless) controlador y access point [4]

#### 3.2.2 Configuración avanzada DHCP

#### 3.2.3 Configuración Avanzada Lan servidores

#### 3.2.6 Configuración Avanzada Per VLAN Rapid Spanning Tree y RIPv2

##### 3.2.6.1 Per Vlan Rapid Spanning Tree


##### 3.2.6.2 RIPv2





### 3.4 Verificación General 

#### 3.4.1 Verificación configuración routers y switches





#### 3.4.2 Verificación DHCP





#### 3.4.3 





#### 3.4.4 Verificación Conectividad Vlans

###### 3.4.4.1 Conectividad misma Vlan





###### 3.4.4.2 Conectividad diferente Vlan



#### 3.4.5 Verificación Socket-TCP


#### 3.4.6 Verificación RIPV2

#### 3.4.7 Verificación servidores WEB Y DNS


#### 3.4.10 Verificación acceso a pagina WEB

***
## 4. RESULTADOS Y ANÁLISIS

### 4.1 Pregunta 1





### 4.2 Pregunta 2



### 4.3 Pregunta 3




***
## 5. Retos y Recomendaciones del grupo de trabajo

A lo largo de la práctica de laboratorio se presentaron problemas, obstáculos y retos que pudieron frenar la realización del mismo, pero después de hacer la debida investigación dichos retos fueron fáciles de superar. A continuación se exponen los retos que tuvo que enfrentar el grupo de trabajo y que solución encontraron para estos mismos:

Durante el establecimiento de la topología de red empresarial dada por el docente dentro de nuestro archivo .pkt, se nos presentaron obstáculos al trabajar con el router recomendado para la práctica de laboratorio, ya que este no contaba con un puerto designado para el cable serial, el cual es esencial para generar conexión con otros routers. Después de investigar y evaluar soluciones, el grupo de trabajo optó por una actualización de los routers que habilitara la conectividad serial, para hacer de esto posible se apagaron todos los routers y se les agregó el módulo "NM-4A/S". Dicho módulo proporciona los puertos necesarios para el cable serial requerido y así genera la conexión entre routers. Ya con este problema resuelto el grupo de trabajo fue capaz de seguir adelante con la asignación de direcciones IP, tal como se vio en el apartado de montaje.
***
## 6. Conclusiones



***

***
## 7. Referencias

[1] 

[2] 

[3] 

[4] 
‌