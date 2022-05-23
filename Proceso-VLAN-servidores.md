Para los servidores se usan los rangos calculados previamente para servidores

1.Se le da al router ISP una ip asociada al puerto de esta lan 

![image](https://user-images.githubusercontent.com/78616272/169789142-c4eac599-afb5-45a5-9ef5-e3a4e0dc43fe.png)




2. Se pone el servidor WEB donde se desactiva todo menos el servicio HTTP y se realiza una pagina web que esta asociada con la ip de este servidor

![image](https://user-images.githubusercontent.com/78616272/169788913-ed9bc9b3-5543-4227-87d9-a8592b191479.png)

3.Se le asigna una ip en el rango y se pone como gateway la ip que conecta al router isp (tambien se pone la ip del servidor DNS como DNS que se configura en el siguiente paso)

![image](https://user-images.githubusercontent.com/78616272/169789197-bb9590ad-63f5-4913-a71c-e5ee38ed89eb.png)

3. En el server DNS se le da una ip, se pone el gateway y por ultimo vamos a los servicios, dejamos activo solo el DNS y asociamos una URL con la IP del servidor web

![image](https://user-images.githubusercontent.com/78616272/169789931-a3e975db-7236-43c7-aae3-638604f263b9.png)


