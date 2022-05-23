1. Se empiezan a crear las VLAN en los diferentes switches conectados a las PC y se asignan las interfaces que corresponden a cada vlan
por ejemplo se asocia la vlan de servicio tecnico a un puerto a donde va conectado un pc de servico tecnico.

SW1:

![image](https://user-images.githubusercontent.com/78616272/169784306-e7a2e36b-fcf4-4832-a2b5-40c2608865b8.png)

SW2:

![image](https://user-images.githubusercontent.com/78616272/169784200-91696e41-578d-4214-858b-1c419de6d77c.png)

SW4:

![image](https://user-images.githubusercontent.com/78616272/169784397-994901bc-b3d3-4194-b308-289b07138ecc.png)

2. El proceso continua al hacer trunking en el SW3 en todos los puertos a donde va conectado los switches y el router

![image](https://user-images.githubusercontent.com/78616272/169785208-63a22e32-3465-4360-bef1-bf8b81ec93b1.png)

3. Se realiza el proceso de dividir la interfaz a donde va conectado el switch 3 para asignarle a cada division una vlan y una direccion ip de las cuales hicimos el subnetting para el campus. esto con ayuda del protocolo 802.1Q 

De paso usamos un rango inutilizado para la interfaz general fa0/0  el cual es el 190.34.0.0 (se uso desde el 190.34.1.0 en las vlan)

Esto para vincular ese rando al servidor DHCP 

![image](https://user-images.githubusercontent.com/78616272/169785607-c7070eb3-8695-4b2c-97df-33b320c1e76d.png)


4. Configuramos el servidor DHCP desactivando los otros servicios y poniendo las diferentes vlan. adicional indicamos que la ip 190.34.0.0 es el gateway para que reconozca las vlan y pueda asociarlas a cada equipo. Adicional se indica que cada rango empiece desde el host 2 para cumplir con la cantidad de users necesarios

![image](https://user-images.githubusercontent.com/78616272/169787629-c49f8d58-867c-41bd-8f87-eb35f7cd68a3.png)


![image](https://user-images.githubusercontent.com/78616272/169786622-e80a48a3-2dbe-425a-adde-92c6dbcebb8b.png)

5.  Le indicamos a los PC nuevamente que usen DHCP ya que no hace update solo y verificamos que cada equipo tenga su vlan correspondiente asignada automaticamente, EJ: el pc0 que deberia ser de la vlan 55/ServicioTecnico/190.34.1.0

se le asigna automaticamente un numero de host

![image](https://user-images.githubusercontent.com/78616272/169787029-f0a170c1-d81e-4304-98a4-43cf82a17afc.png)

Con esto ya se ve una conexion entre VLANs y se puede probar la conexion entre mismas vlan y diferentes

Misma VLAN 

![image](https://user-images.githubusercontent.com/78616272/169788083-664d438f-7c4b-49b1-bbb4-1594d0e2f2bc.png)

Diferente Vlan

![image](https://user-images.githubusercontent.com/78616272/169788304-889e7496-03bf-4ecf-9d9e-159758a710b3.png)









