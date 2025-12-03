# 🚀 API REST con Express.js - Gestión de Usuarios

Este proyecto es un servidor web básico construido con **Node.js** y **Express**. Implementa una API RESTful que permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre una lista de usuarios almacenada en memoria.

## 📋 Características

- Servidor web escuchando en el puerto 3000.
- Manejo de rutas HTTP (GET, POST, PUT, DELETE).
- Parseo de cuerpos JSON (`express.json`).
- Estructura de datos en memoria (array de objetos).

---

## 🛠️ Requisitos previos

Para ejecutar este proyecto necesitas tener instalado en tu computadora:
- [Node.js](https://nodejs.org/) (versión 14 o superior recomendada).

## ⚙️ Instalación y Ejecución

Sigue estos pasos para correr el proyecto en tu máquina local:

### 1. Clonar el repositorio
Descarga el proyecto o clona este repositorio:
```bash
git clone https://github.com/alfonso1410/API-REST-con-node.js-y-Express

2. Instalar dependencias
Dado que la carpeta node_modules no se incluye en el repositorio, debes instalar las librerías necesarias (Express) ejecutando:
npm install

3. Iniciar el servidor
Ejecuta el siguiente comando para levantar el servidor:
node index.js

Verás el mensaje:

Servidor corriendo exitosamente en http://localhost:3000

📡 Documentación de la API (Endpoints)
Puedes probar estas rutas utilizando Thunder Client, Postman o el navegador.

1. Ruta Raíz
Método: GET

URL: http://localhost:3000/

Descripción: Verifica que el servidor está funcionando.

2. Obtener todos los usuarios
Método: GET

URL: http://localhost:3000/user

Respuesta: Devuelve la lista completa de usuarios en formato JSON.

3. Crear un nuevo usuario
Método: POST

URL: http://localhost:3000/user

Body (JSON): Debes enviar un JSON con el nombre y la edad. El ID se genera automáticamente.
{
  "nombre": "Nuevo Estudiante",
  "edad": 20
}

¡Claro que sí! Dado que tu código es una API REST (un servidor que recibe y envía datos JSON), el README debe explicar no solo cómo encender el servidor, sino cómo usar las rutas (endpoints) que programaste, para que quien lo revise sepa qué enviar en el Postman o Thunder Client.

Aquí tienes un README.md profesional diseñado exactamente para tu código.

Copia y pega esto en tu archivo README.md:

Markdown

# 🚀 API REST con Express.js - Gestión de Usuarios

Este proyecto es un servidor web básico construido con **Node.js** y **Express**. Implementa una API RESTful que permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre una lista de usuarios almacenada en memoria.

## 📋 Características

- Servidor web escuchando en el puerto 3000.
- Manejo de rutas HTTP (GET, POST, PUT, DELETE).
- Parseo de cuerpos JSON (`express.json`).
- Estructura de datos en memoria (array de objetos).

---

## 🛠️ Requisitos previos

Para ejecutar este proyecto necesitas tener instalado en tu computadora:
- [Node.js](https://nodejs.org/) (versión 14 o superior recomendada).

## ⚙️ Instalación y Ejecución

Sigue estos pasos para correr el proyecto en tu máquina local:

### 1. Clonar el repositorio
Descarga el proyecto o clona este repositorio:
```bash
git clone <URL_DE_TU_REPOSITORIO>
2. Instalar dependencias
Dado que la carpeta node_modules no se incluye en el repositorio, debes instalar las librerías necesarias (Express) ejecutando:

Bash

npm install
3. Iniciar el servidor
Ejecuta el siguiente comando para levantar el servidor:

Bash

node index.js
(Nota: Si tu archivo principal tiene otro nombre, como app.js o server.js, cambia el comando por el nombre correcto).

Verás el mensaje:

Servidor corriendo exitosamente en http://localhost:3000

📡 Documentación de la API (Endpoints)
Puedes probar estas rutas utilizando Thunder Client, Postman o el navegador.

1. Ruta Raíz
Método: GET

URL: http://localhost:3000/

Descripción: Verifica que el servidor está funcionando.

2. Obtener todos los usuarios
Método: GET

URL: http://localhost:3000/user

Respuesta: Devuelve la lista completa de usuarios en formato JSON.

3. Crear un nuevo usuario
Método: POST

URL: http://localhost:3000/user

Body (JSON): Debes enviar un JSON con el nombre y la edad. El ID se genera automáticamente.

JSON

{
  "nombre": "Nuevo Estudiante",
  "edad": 20
}
4. Actualizar un usuario existente
Método: PUT

URL: http://localhost:3000/user/:id (Ejemplo: /user/1)

Body (JSON): Puedes enviar el campo que quieras modificar.
{
  "edad": 29
}

5. Eliminar un usuario
Método: DELETE

URL: http://localhost:3000/user/:id (Ejemplo: /user/2)

Descripción: Elimina al usuario con el ID especificado.

💻 Tecnologías utilizadas
JavaScript (Node.js)

Express.js (Framework web)
