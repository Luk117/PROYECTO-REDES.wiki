Se conectan los routers por medio de las interfaces y correspondientes IP para conectar la lan de server con la de campus con los rangos lan del wan en subnetting

R1

![image](https://user-images.githubusercontent.com/78616272/169790464-d1b936de-c3f3-4f81-9d90-ab54e6ed650c.png)

ISP

![image](https://user-images.githubusercontent.com/78616272/169790548-684804c6-a869-4677-badf-91bd6e1c8d94.png)


Ahora es necesario poner RIP en todos los router para enviar la tabla de enrutamiento y proveer vias de conexión


R1

![image](https://user-images.githubusercontent.com/78616272/169791111-23fc3a80-7e5c-46c6-b16a-e474400da568.png)

ISP

![image](https://user-images.githubusercontent.com/78616272/169791386-bcec77b6-ae37-466b-b23d-d1aae7618c80.png)

Despues de esto hay conexion de desde los PC hasta el servidor

![image](https://user-images.githubusercontent.com/78616272/169791608-23060da4-39a4-4696-8d76-675a357db9ce.png)


Por ultimo es importante poner en el DHCP que el DNS es la IP del servidor WEB para que los PC puedan acceder a la pagina web

![image](https://user-images.githubusercontent.com/78616272/169791871-3866865b-1102-40fb-9242-1431583419fe.png)







