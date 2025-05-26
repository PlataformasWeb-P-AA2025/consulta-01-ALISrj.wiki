En la siguiente wiki abordaremos el proceso que hay que seguir para la instalacion y puesta en marcha de MongoDB.

# Instalación de MongoDB

## Paso 1 - Abrir la documentacion oficial:

Mongo DB al igual que muchas herramientas del entorno de palataformas web, tiene una documentación oficial, la cual nos indicará el proceso a a seguir para instalar MongoDB en Ubuntu. La documentación oficial de Mongo DB es:

[Documentación Oficial](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/)

![1](https://github.com/user-attachments/assets/7b710b10-7bd5-4d6d-a515-f8ecd9340325)

Como puedes observar el link te redirige al apartado indicado, para realizar la instalación en un sistema **Ubuntu**.

## Paso 2 - Seguir las consireaciones:

Al momento de redacción de esta wiki, MongoDB 8.0 Community Edition, soporta tres versiones específicas de la distribución de Ubuntu.
![2](https://github.com/user-attachments/assets/286ff781-692f-467d-a844-e5c64a5dcd03)
Para poder instalar MongoDB debes asegurarte de tener una de estas versiones, para saber con que versión está corriendo tu sistema, ejecuta el siguiente comando:

```
cat /etc/lsb-release
```
O si tienes interfaz de usuario puedes dirigirte a Sistema > Acerca De, para así conocer la versión de tu sistema.

![3](https://github.com/user-attachments/assets/ae687e4a-9f54-4817-9616-fae51302b905)

En nuestro caso estamos usando la versión `24.04 LTS` por lo que sí podemos proceder con la instalación. 

## Paso 3 - Ejecutar las instrucciones

Una vez identificada nuestra versión, vamos a ejecutar las instrucciones de la documentación oficial para poder instalar MongoDB.

1. Importar la llave pública
![4](https://github.com/user-attachments/assets/4269da8b-69c6-45cd-ae10-4dc7dd25e936)

Desde una terminal vamos ejecutar las siguientes instrucciones:
```
sudo apt-get install gnupg curl
```
### Resultado de la ejecución:
![5](https://github.com/user-attachments/assets/4386e738-a53d-4475-a138-3b26b2fe83d3)

Ahora importamos la llave pública de MongoDB
```
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg \
   --dearmor
```
### Resultado de la ejecución:
![6](https://github.com/user-attachments/assets/bd38f419-300b-4635-863a-f6b65a5252dc)

