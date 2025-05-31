Índice

1. [Índice](Índice)
2. [Instalación y Ejecución de MongoDB en Ubuntu](Instalación-y-Ejecución-de-MongoDB-en-Ubuntu)

Para poder establecer una conexión y crear base de datos existen dos formas, una mediante la terminal (mongosh) y la otra con una herramienta con interfaz de usuario de los mismos creadores de mongo (Mongo Compass). Ambas herramientas tienen la misma utilidad, con la diferencia que una trabaja solo en la terminal y la otra viene con interfaz gráfica, abordaremos las dos opciones:

## Mongosh

1. Verificar y levantar MongoDB 

Si estás haciendo estos pasos, justo después de haber completado todos los pasos de instalacion, ya tendrás el servicio de MongoDB instalado y levantado, pero si no, vamos a verificar que está instalado y levantarlo:

Para verificar que MongoDB está instalado:
```
mongod --version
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

Podemos ver como mongosh se está ejecutando con la versión 2.5.1 usando mongod con la versión 8.0.9.

Podemos empezar a ejecutar comandos de MongoDB, para crear y administrar bases de datos!!!

## Mongo Compass

1. Acceder a la documentación Oficial

Para instalar Mongo Compass accedemos a la [documentación oficial](https://www.mongodb.com/docs/compass/current/install/?msockid=02b89363185366ca3d8486f6194f6744), y nos ubicamos en el apartado de Linux.

![image](https://github.com/user-attachments/assets/34b1b74c-92e8-47b1-8422-97fb01b5a80d)

2. Descargar e Instalar Mongo Compass

Si vamos a instalar Mongo Compass en Ubunto o Debian, debemos escoger el apartado .deb.

![image](https://github.com/user-attachments/assets/a1d69f5d-9268-441a-a075-400e1fbfdf96)

Verificamos los requisitos del sistema y ejecutamos en la terminal:

```
wget https://downloads.mongodb.com/compass/mongodb-compass_1.45.4_amd64.deb
sudo apt install ./mongodb-compass_1.45.4_amd64.deb
```

![image](https://github.com/user-attachments/assets/02c31930-b193-4ecd-9531-833d5ca73b04)

3. Ejecutar Mongo Compass

Para ejecutar Mongo Compass, tenemos dos opciones, buscar la aplicación en el sistema, o ejecutar:
```
mongodb-compass
```

![image](https://github.com/user-attachments/assets/41d08ae1-b477-4f8d-9adb-c955a7e53bc6)

Ya podemos usar Mongo Compass, para crear y administrar bases de datos

