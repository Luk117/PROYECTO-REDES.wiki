# Topologia

![image](https://user-images.githubusercontent.com/78616272/169776999-83f1323b-11a9-4811-8631-fc5bb828f774.png)
![image](https://user-images.githubusercontent.com/78616272/169777030-be4008bb-5b54-4a3a-bf2c-718e4efc457a.png)



## VLAN campus

![image](https://user-images.githubusercontent.com/78616272/169781807-43e60f9b-a9c2-412c-a109-edba5fc88ca7.png)


Esta tiene 13 nodos terminales.


La vlan de campus tiene 12 PC de los cuales se identifican los siguientes por color y vlan

PC0,4,8 -  Rojo VLAN 55/Servicio Tecnico
PC1,5,9 -  Verde VLAN 40/Docentes
PC2,6,10 - Azul VLAN 20/Estudiantes
PC3,7,11 - Naranja VLAN 35/Biblioteca

Adicional 1 servidor DHCP

![image](https://user-images.githubusercontent.com/78616272/169782058-25e02f6b-9b10-4c11-9d85-177b7b79e03b.png)


En la parte superior contamos con  nodos intermedios siendo los diferentes switches y tenemos el router R1.

![image](https://user-images.githubusercontent.com/78616272/169782089-274d7e82-836c-4082-ab99-993c812881eb.png)


## VLAN Servers

Tenemos un nodo intermedio el cual es un switch conectado a la VLAN y a dos servidores, 1 que actua com servidor web y otro como DNS

![image](https://user-images.githubusercontent.com/78616272/169782390-681063d5-a4f4-4f6a-b08f-1826e0fcd14a.png)


## VLAN Wan

Tenemos los router que interconectan las LAN y el cloud

![image](https://user-images.githubusercontent.com/78616272/169782472-1dc35b79-01d1-4f32-9090-bf70cbd5cdf3.png)

## IOT

Tenemos un cable modem conectado al cloud para pasar la informacion y un gateway conectado a multiples dispositivos inteligentes

![image](https://user-images.githubusercontent.com/78616272/169782820-5d86d766-637c-4a67-9576-52507da2bde8.png)




***




# **Subnetting**


El paso a seguir después de montar la topología consiste en hacer el subnetting antes de configurar cosas para evitar errores 


# Campus

![image](https://user-images.githubusercontent.com/78616272/169776345-57e2d82c-fb92-4bc5-be2d-5de62e49b052.png)

# Servidores

![image](https://user-images.githubusercontent.com/78616272/169776568-bca19d38-6a1b-486b-87a7-ec6ada6b7f60.png)

# Wan

