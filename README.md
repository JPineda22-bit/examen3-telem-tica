# Servicio Telemático - Examen 3

Este repositorio contiene una aplicación web escalable, lista para ser desplegada en contenedores para un entorno de producción, siguiendo el concepto de desarrollo continuo.

## Descripción del Servicio
La aplicación es un servidor WEB construido con **Python (Flask)**. Presenta una interfaz de usuario atractiva y moderna, pensada para usuarios finales, cumpliendo con los objetivos del diseño e implementación de servicios telemáticos.

## Requisitos Previos
- Tener instalado **Docker** (y opcionalmente Docker Compose).
- Tener instalado **Git**.

## Manual del Desarrollador: Despliegue del Servicio

El servicio está completamente automatizado a través de un `Dockerfile`. Para desplegar este servicio en un servidor de producción o en tu entorno local, sigue estas instrucciones:

### 1. Clonar el Repositorio
```bash
git clone <URL_DE_TU_REPOSITORIO>
cd examen3
```

### 2. Construir la Imagen de Docker
Usa el siguiente comando para construir la imagen del contenedor basándose en el `Dockerfile` provisto:
```bash
docker build -t servicio-telematico-examen3 .
```

### 3. Desplegar / Levantar el Contenedor
Una vez construida la imagen, levanta el contenedor con el siguiente comando:
```bash
docker run -d -p 5000:5000 --name web-telematico servicio-telematico-examen3
```
- `-d`: Ejecuta el contenedor en segundo plano (detach).
- `-p 5000:5000`: Mapea el puerto 5000 del servidor anfitrión al puerto 5000 del contenedor.
- `--name web-telematico`: Asigna un nombre al contenedor.

### 4. Consumir el Servicio
Abre tu navegador de preferencia y visita la siguiente dirección:
[http://localhost:5000](http://localhost:5000)

Deberías ver una página con un diseño premium y animado, indicando que el "Servicio está En Línea".

## Estructura del Proyecto
- `app.py`: Archivo principal del servidor (controlador).
- `requirements.txt`: Dependencias de Python necesarias (Flask, Werkzeug).
- `Dockerfile`: Archivo de configuración que automatiza la construcción del servicio en un contenedor.
- `templates/index.html`: Vista principal de la aplicación (HTML, CSS animado).
- `README.md`: Este manual.

## Notas Adicionales
- Este proyecto usa contenedores Docker para garantizar la persistencia, escalabilidad y una rápida integración en la nube, tal como se solicitó en las instrucciones del examen.
- La aplicación es completamente funcional y está lista para ser consumida y modificada por otros desarrolladores (Trabajo Colaborativo).
