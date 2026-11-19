# Taller de Docker

Trabajo individual de **Gabriel Gonzalez**. Correo institucional: **gabrielgoso@unisabana.edu.co**.

Aplicación Flask con Redis y cinco réplicas detrás de Traefik, más una aplicación Spring Boot individual con Dockerfile multi-stage.

## Contenido

- [Imágenes](Imagenes)
- [Caché de capas](Cache-de-capas)
- [Compose](Compose)
- [Balanceo](Balanceo)
- [Registro](Registro)
- [Proyecto Java](Proyecto)
- [Reflexión final](Reflexion-final)

Las pruebas locales verificaron servicios saludables, persistencia de Redis y cinco hostnames distintos en veinte peticiones. El workflow del repositorio realiza la validación Docker y publica las imágenes en GitHub Container Registry.

[Repositorio](https://github.com/Gaxxenor/Taller_Docker) · [Ejecuciones de CI](https://github.com/Gaxxenor/Taller_Docker/actions)

Material base: [César Augusto Vega Fernández, Universidad de La Sabana](https://github.com/CesarAVegaF312/DYAS-Docker). Adaptación educativa CC BY-NC-SA 4.0; partes basadas en Aula de Software Libre.