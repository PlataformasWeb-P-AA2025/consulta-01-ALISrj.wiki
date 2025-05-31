Para poder establecer una conexión y crear base de datos existen dos formas, una mediante la terminal (mongosh) y la otra con una herramienta con interfaz de usuario de los mismos creadores de mongo (Mongo Compass). Ambas herramientas tienen la misma utilidad, con la diferencia que una trabaja solo en la terminal y la otra viene con interfaz gráfica, abordaremos las dos opciones:

## Mongosh

1. Verificar y levantar MongoDB 

Si estás haciendo estos pasos, justo después de haber completado todos los pasos de instalacion, ya tendrás el servicio de MongoDB instalado y levantado, pero si no, vamos a verificar que está instalado y levantarlo:

Para verificar que MongoDB está instalado:
```
mongod -- version
```
Para levantar y verificar la ejecución de MongoDB:
```
sudo systemctl start mongod
sudo systemctl status mongod
```

![image](https://github.com/user-attachments/assets/1378022f-9005-4382-b9e5-34cb74e58a2f)

Si todo está funcionando correctamente, veremos breve informacion acerca de la versión de MongoDB y el estado se mostrará activo y corriendo.

2. Verificar mongosh

Para poder usar mongosh, verificamos que se instaló con:
```
mongsh --version
```
![image](https://github.com/user-attachments/assets/2bdf407c-93dd-4d5a-9ae5-107ef075a81c)

Si todo salió bien, se mostrará la version que tenemos de mongosh. No confundas mongosh con mongod, mongosh es la herramienta para conectarnos al servicio de mongod que nos permite crear las bases de datos.

3. Usar mongosh

Finalmente para conectarnos, dentro de la terminal ejecutamos:
```
mongosh
```

![image](https://github.com/user-attachments/assets/28d5fca1-4870-4362-b082-5babebdb3e1b)

Podemos ver como mongosh se está ejecutando con la versión 2.5.1 usando el mongod con la versión 8.0.9.

Podemos empezar a ejecutar comandos de MongoDB, para crear y administrar bases de datos!!!