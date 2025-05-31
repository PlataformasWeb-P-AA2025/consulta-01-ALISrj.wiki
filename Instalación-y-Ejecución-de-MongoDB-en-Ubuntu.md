Índice

1. [Índice](Índice)
3. [Formas de Conexión](Formas-de-Conexión)

En la siguiente wiki abordaremos el proceso que hay que seguir para la instalacion y puesta en marcha de MongoDB. La propia herramienta se define como "una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzado."

# Instalación de MongoDB

## Paso 1 - Abrir la documentacion oficial:

Mongo DB al igual que muchas herramientas del entorno de palataformas web, tiene una documentación oficial, la cual nos indicará el proceso a a seguir para instalar MongoDB en Ubuntu. La documentación oficial de Mongo DB es:

[Documentación Oficial](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/)

![1](https://github.com/user-attachments/assets/7b710b10-7bd5-4d6d-a515-f8ecd9340325)

Como puedes observar el link te redirige al apartado indicado, para realizar la instalación en un sistema **Ubuntu**.

## Paso 2 - Seguir las consireaciones:

Al momento de redacción de esta wiki, MongoDB 8.0 Community Edition, soporta tres versiones específicas de la distribución de Ubuntu.

![2](https://github.com/user-attachments/assets/286ff781-692f-467d-a844-e5c64a5dcd03)

Para poder instalar MongoDB debes asegurarte de tener una de estas versiones, para saber con que versión está corriendo tu sistema, ejecuta el siguiente comando, desde una terminal:

```
cat /etc/lsb-release
```
O si tienes interfaz de usuario puedes dirigirte a Sistema > Acerca De, para así conocer la versión de tu sistema.

![3](https://github.com/user-attachments/assets/ae687e4a-9f54-4817-9616-fae51302b905)

En nuestro caso estamos usando la versión 24.04 LTS por lo que sí podemos proceder con la instalación. 

## Paso 3 - Ejecutar las instrucciones

Una vez identificada nuestra versión, vamos a ejecutar las instrucciones de la documentación oficial para poder instalar MongoDB.

### 1. Importar la llave pública

![4](https://github.com/user-attachments/assets/4269da8b-69c6-45cd-ae10-4dc7dd25e936)

Desde una terminal vamos ejecutar las siguientes instrucciones:
```
sudo apt-get install gnupg curl
```
Resultado de la ejecución:

![5](https://github.com/user-attachments/assets/4386e738-a53d-4475-a138-3b26b2fe83d3)

Ahora importamos la llave pública de MongoDB, para ello ejecutamos el siguiente comando:
```
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg \
   --dearmor
```
Resultado de la ejecución:

![6](https://github.com/user-attachments/assets/bd38f419-300b-4635-863a-f6b65a5252dc)

### 2. Creamos el archivo de lista

Para crear el archivo de lista debemos usar el comando que corresponda con nuestra versión del sistema.
 
![7](https://github.com/user-attachments/assets/68991610-dde7-4c66-8c2c-1527341c2db0)

En nuestro caso estamos usando la versión '24.04 LTS', así que usaremos el siguiente comando:
```
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

Resultado de la ejecución:

![8](https://github.com/user-attachments/assets/4a46e9be-b3bb-4203-8fb5-0df68bcaf410)

### 3. Recargar la base de datos del paquete

Para recargar la base de datos del paquete ejecutamos el siguiente comando:
```
sudo apt-get update
```

Resultado de la ejecución

![9](https://github.com/user-attachments/assets/aa272c3e-8974-4507-8e85-2d09332e8c12)

### 4. Instalar MongoDB

Si queremos instalar una versión específica de MongoDB, damos clic a la otra pestaña, la cual nos dará la información para completar el proceso de esa manera. En este caso instalaremos la versión estable más reciente de MongoDB, ejecutando la siguiente línea:

![10](https://github.com/user-attachments/assets/270f9502-e016-45de-ad9d-40f6a69c73ac)

```
sudo apt-get install -y mongodb-org
```
Resultado de la ejecución:

![11](https://github.com/user-attachments/assets/fc8cc192-495e-4cf6-ae3c-14c23d97dd0f)

# Ejecutar MongoDB

Una vez instalado MongoDB, vamos a ejecutar el proceso de MongoDB.

## Paso 5 - Identificar nuetro _init system_

Primero debemos identificar cual es el _init system_ de nuestro sistema operativo. Las versiones más recientes de Linux usan _systemd_, pero para conocer exactamente la que usa nuestro sistema operativo debemos ejecutar el siguiente comando desde la terminal:

```
ps --no-headers -o comm 1
```
Resultado de la ejecución

![image](https://github.com/user-attachments/assets/343919a3-92ea-4642-b54b-b1a5841d0fbc)

Dependiendo de la salida, "_systemd_" o "_system v init_" escogemos el apartado adecuado en la página de la documentación. Como nuestra salida fue "'systemd", escogeremos el apartado de systemd (systemctl)

[Imagen 13]


## Paso 6 - Seguir las instrucciones

### 1. Iniciar el proceso de MongoDB

![image](https://github.com/user-attachments/assets/fbf0c25b-d14a-4ccf-ba80-59449b481eff)


Para iniciar el proceso, desde la terminal ejecutamos la siguiente línea:

```
sudo systemctl start mongod
```

Resultado de la ejecución:

![image](https://github.com/user-attachments/assets/04d560d7-7921-4b0b-88b0-aacb1a139a07)

### 2. Verificar que MondoDB se está ejecutando correctamente

![image](https://github.com/user-attachments/assets/d7d4f2bf-371b-4e4d-9e16-5682aa29e17c)

A través del siguiente comando nos aseguraremos que MongoDB se está ejecutando correctamente:

```
sudo systemctl status mongod
```

Si está ejecutandose correctamente, la salida se verá de la siguiente manera:

![image](https://github.com/user-attachments/assets/01185c9a-b559-4dd9-ad06-c1aac468f012)

Felicidades ya tienes instalado y ene ejecución MongoDB!!!

## Comando adicionales

- Parar el proceso de MongoDB

```
sudo systemctl stop mongod
```

- Reiniciar el proceso de MongoDB

```
sudo systemctl restart mongod
```