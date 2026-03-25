# Despliegue de Software - 2026-1 _Entrega 2

## Integrantes:
- MATEO GONZALEZ ESCUDERO
- JUAN DAVID ALVAREZ RAMIREZ
- JESSICA JOHANNA OBANDO GARCIA
- LUKAS JIMENEZ BUENO

---
### Video: https://youtu.be/hkX52dDxYxg
---

## ¿Cómo abordamos el proceso de despliegue?

El proceso de despliegue se realizó en dos etapas principales. Inicialmente, se construyó la aplicación utilizando Docker, creando una imagen a partir de un Dockerfile configurado para compilar y publicar el proyecto BlazingPizza.Server. Durante esta etapa se validó que la API funcionara correctamente de manera local dentro del contenedor.

Posteriormente, se realizó la orquestación mediante Kubernetes en entorno local utilizando Docker Desktop. Para ello, se definieron los manifiestos YAML correspondientes al Deployment y al Service, permitiendo desplegar la aplicación como un contenedor replicado y exponerla mediante un NodePort. Además, se configuraron variables de entorno como `ASPNETCORE_ENVIRONMENT=Development` para habilitar funcionalidades como Swagger.

---

## ¿Qué errores encontramos y cómo los resolvimos?

Durante el proceso se presentaron varios inconvenientes técnicos:

### Error de TargetFramework vacío:
Los archivos `.csproj` utilizaban variables como `$(TargetFrameworkVersion)` que no estaban definidas en el entorno Docker.  
**Solución:** Se reemplazaron por valores explícitos como `net7.0`.

### Fallo en restauración de dependencias (dotnet restore):
Ocurría debido a referencias a otros proyectos con configuraciones incompletas.  
**Solución:** Se ajustaron todos los proyectos relacionados (Client, Shared, Components) para usar versiones fijas de paquetes.

### Contenedor terminando inmediatamente (CrashLoopBackOff):
La imagen inicial ejecutaba `bash` en lugar de la aplicación.  
**Solución:** Se corrigió el `ENTRYPOINT` en el Dockerfile para ejecutar `dotnet BlazingPizza.Server.dll`.

### Uso de imagen incorrecta en Kubernetes:
El Deployment estaba apuntando a una imagen antigua (`blazingpizzaserver:dev`).  
**Solución:** Se actualizó el YAML para usar la nueva imagen (`blazingpizza-api:latest`) y se redeployó.

---

## ¿Cómo se distribuyeron las responsabilidades del equipo?

El trabajo se distribuyó de forma colaborativa entre los cuatro integrantes:

- Mateo Gonzalez: Lideró la configuración de Docker, corrección del Dockerfile y solución de errores de compilación.
- LuKas Jiménez: Apoyó en la validación funcional de la aplicación, pruebas de acceso (Swagger) y documentación del proceso.
- Jessica Johana Obando: Participó en la configuración de Kubernetes, creación de manifiestos YAML y pruebas de despliegue.
- Juan David Álvarez: Apoyó en la estructura del proyecto y validación de dependencias entre los distintos módulos.

---

![Blazing Pizza](https://user-images.githubusercontent.com/1874516/77244515-c889ce00-6bd2-11ea-9a45-47452c084464.png)

## Evidencias:
Video: https://youtu.be/hkX52dDxYxg
 
Docker local
<img width="1452" height="945" alt="image" src="https://github.com/user-attachments/assets/bdb6cba6-28d8-4d8e-afae-2808c5303aef" />
<img width="1465" height="947" alt="image" src="https://github.com/user-attachments/assets/7be9d272-9484-408e-bc9d-1fa19550bd03" />
<img width="1456" height="943" alt="image" src="https://github.com/user-attachments/assets/40dbd537-dcbe-4cfc-b585-79c22efd902e" />

Kubernetes
<img width="1462" height="948" alt="image" src="https://github.com/user-attachments/assets/09f2b3ee-fde5-4078-bdce-040d7aa0f2c0" />
<img width="1462" height="942" alt="image" src="https://github.com/user-attachments/assets/e1a685eb-e25e-486f-92a1-5b49767e48b6" />
<img width="1452" height="943" alt="image" src="https://github.com/user-attachments/assets/124b0301-16a8-4271-a61d-a93e654b9c58" />
<img width="1453" height="940" alt="image" src="https://github.com/user-attachments/assets/3628ba74-3602-4886-96ea-af94feb26b16" />
<img width="1439" height="935" alt="image" src="https://github.com/user-attachments/assets/850a7caa-343f-4d73-be5a-7c54070162d0" />






