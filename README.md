# final-ingenieria-gonzalo-celan

Proyecto mínimo para el final de Ingeniería.  
La idea es tener una app simple para poder contenerizarla con Docker y subirla a un repositorio remoto con Git.

---

## Contenido

- `index.html`: página estática con mi nombre y DNI.
- `Dockerfile`: definición de la imagen Docker que sirve el `index.html` usando Nginx.
- `README.md`: documentación básica del proyecto y de los comandos utilizados.

---

## Requisitos

- Docker instalado y funcionando (Docker Desktop en Windows).
- Navegador web para probar la aplicación.

---

## Cómo construir la imagen

Desde la carpeta del proyecto (`final-ingenieria-gonzalo-celan`):

~~~bash
docker build -t final-ingenieria-gonzalo-celan .
~~~

---

## Cómo ejecutar el contenedor

~~~bash
docker run -d -p 8080:80 --name final-ingenieria final-ingenieria-gonzalo-celan
~~~

Luego, abrir en el navegador:

- http://localhost:8080

---

## Cómo detener y eliminar el contenedor

Para detener el contenedor:

~~~bash
docker stop final-ingenieria
~~~

Para eliminarlo:

~~~bash
docker rm final-ingenieria
~~~
