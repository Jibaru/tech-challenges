# Plataforma de Procesamiento y Catalogación de Videos

Objetivo: Construir un sistema tres microservicios que colaboran vía **gRPC** y que realizan:

1. **Ingesta y procesamiento de video**
2. **Generación de metadatos**
3. **Indexación y búsqueda usando un motor basado en binary tree + linked list**


# 1. Arquitectura General

```mermaid
flowchart LR

ClientAPI[REST Client / curl] -->|POST /videos| IngestionSvc

subgraph Ingestion Service
IngRPC[gRPC Client]
end

IngestionSvc -->|gRPC SendVideoTask| ProcessorSvc

subgraph Processor Service
Proc[gRPC Server/Client]
FF[FFmpeg Tasks]
end

ProcessorSvc -->|gRPC SendMetadata| MetadataSvc

subgraph Metadata Service
Meta[gRPC + REST]
IndexEngine[(Binary Tree + Linked List Index)]
Storage[(Video metadata + files)]
end

ClientAPI2[REST Client / curl] -->|GET /search?q=...| MetadataSvc
```


# 2. Microservicios

## 2.1. **Ingestion Service**

* Recibe una solicitud REST para registrar un nuevo video desde un cliente.
* Valida y guarda temporalmente el archivo.
* Enviaa la tarea al Processor Service vía gRPC.

Endpoints:

* `POST /videos` → recibe un archivo o una URL.
* Internamente via gRPC llama a processor service para enviarle la informacion.

Requisitos:

* Soportar archivos grandes usando streaming.
* No hace procesamiento, solo delega.


## 2.2. **Processor Service**

* Procesa el video recibido.

Algunas posibles tareas:

1. Extraer miniatura.
2. Crear versión 480p y 720p del video.
3. Detectar silencios y generar intervalos donde no hay audio.
4. Extraer texto del video.

Luego envía el resultado a Metadata Service via gRPC.

Debería poder soportar gRPC streaming para enviar archivos procesados (como los videos en otras resoluciones) o resultados pesados.

## 2.3. **Metadata Service**

* Guarda los metadatos generados.
* Almacena referencias de archivos.
* Indexa la información con un motor interno simple basado en BST + LinkedList.
* Exponer una REST API de búsqueda.

### Motor de búsqueda que podrias implementar

Implementa un índice en memoria con BST y/o LinkedList (y/o persistido en disco si deseas).

Debe soportar:

* Insertar nuevos metadatos.
* Buscar por título o texto simple (ejemplo, lo que se dice en el video).
* Devolver la información en JSON.

REST Endpoint posible:

* `GET /search?q=word`

# Sugerencias

* Sin dependencias excesivas distintas de ffmpeg y gRPC.
* Servicios deben poder levantarse independientemente.
* Contemplar casos de error o fallas de red.

# Opcional

* Agregar un endpoint en el metadata service para eliminar un video (reto: que pasaría si quieren eliminar un video que aun se está procesando).
