# Chatwoot + osTicket Integration

## Descripción

Sistema de integración entre **Chatwoot** y **osTicket** mediante **Webhooks y APIs REST**.

El proyecto permite automatizar la creación de tickets en osTicket a partir de conversaciones gestionadas en Chatwoot, procesando la información recibida, generando un transcript estructurado y enviándolo automáticamente al sistema de soporte.

La solución fue desarrollada como una demostración de integración entre plataformas empresariales, automatización de procesos y comunicación entre servicios mediante APIs.

---

# Objetivo del proyecto

Construir un servicio capaz de:

- Integrar plataformas de atención al cliente.
- Recibir eventos mediante Webhooks.
- Procesar y normalizar conversaciones.
- Generar historiales de conversación estructurados.
- Crear tickets automáticamente en osTicket.
- Reducir tareas manuales en procesos de soporte.
- Mejorar trazabilidad y continuidad operacional.

---

# Arquitectura general

```
Cliente
   |
   v
Chatwoot
   |
   |
 Webhook
   |
   v
Node.js Integration Service
   |
   |
 API REST
   |
   v
osTicket
```

---

# Funcionamiento del sistema

1. Un usuario inicia una conversación en Chatwoot.
2. Chatwoot genera eventos mediante Webhooks.
3. El servicio Node.js recibe la información.
4. Se procesan y normalizan los mensajes.
5. Se genera un transcript limpio de la conversación.
6. Cuando la conversación es cerrada o resuelta:
   - Se envía la información mediante API REST.
   - osTicket crea automáticamente un nuevo ticket.

---

# Tecnologías utilizadas

## Backend / Integración

- Node.js
- JavaScript
- APIs REST
- Webhooks
- JSON

## Plataformas integradas

- Chatwoot
- osTicket

## Infraestructura

- Docker
- Docker Compose
- Linux / WSL2

---

# Componentes del proyecto

## Chatwoot

Plataforma utilizada para gestionar conversaciones y atención de usuarios.

Repositorio oficial:

https://github.com/chatwoot/chatwoot


## osTicket

Sistema utilizado como plataforma de gestión de tickets.

Sitio oficial:

https://osticket.com


## Integration Service

Servicio desarrollado en Node.js encargado de la comunicación entre plataformas.

Responsabilidades:

- Recepción de Webhooks.
- Procesamiento de conversaciones.
- Construcción de transcript.
- Envío de tickets mediante API REST.

Archivos principales:

```
integration-service/

├── server.js
├── sender.js
├── package.json
└── package-lock.json
```

---

# Estructura del proyecto

```
chatwoot-osticket-integration/

│
├── Osticket/
│   └── docker-compose.yml
│
├── integration-service/
│   ├── server.js
│   ├── sender.js
│   ├── package.json
│   └── package-lock.json
│
├── test_chat.html
│
├── .gitignore
│
└── README.md

```

---

# Requisitos

- Node.js 18+
- Docker
- Docker Compose
- Git

---

# Instalación

## 1. Clonar repositorio

```
git clone https://github.com/Edwward2/chatwoot-osticket-integration.git

cd chatwoot-osticket-integration
```

---

# Configuración del servicio de integración

Ingresar a la carpeta:

```
cd integration-service
```

Instalar dependencias:

```
npm install
```

Ejecutar servicio:

```
node server.js
```

Servicio disponible:

```
http://localhost:3001
```

---

# Configuración osTicket

Ingresar a la carpeta:

```
cd Osticket
```

Ejecutar contenedores:

```
docker compose up -d
```

Acceso:

```
http://localhost:8080
```

---

# Configuración Webhook Chatwoot

Configurar en Chatwoot:

Endpoint:

```
http://TU_IP:3001/webhook
```

Eventos utilizados:

```
conversation_updated

conversation_status_changed
```

---

# Ejemplo de transcript generado

```
[Agente]
Hola, ¿en qué puedo ayudarte?

[Cliente]
Necesito soporte con mi cuenta.

[Agente]
Revisaremos tu solicitud.
```

---

# Integración API osTicket

Endpoint utilizado:

```
POST /api/tickets.json
```

Ejemplo de información enviada:

```json
{
  "name": "Cliente",
  "email": "cliente@test.com",
  "subject": "Chat Chatwoot #15",
  "message": "Transcript completo",
  "topicId": 1,
  "source": "API"
}
```

---

# Estado actual

Implementado:

- Webhooks desde Chatwoot.
- Procesamiento de conversaciones.
- Filtrado de mensajes automáticos.
- Generación de transcript.
- Comunicación mediante API REST.
- Creación automática de tickets.
- Entorno Docker para osTicket.

---

# Compatibilidad

- Linux
- Windows + Docker Desktop
- WSL2
- macOS

---

# Próximas mejoras

- Manejo avanzado de errores.
- Sistema de logs.
- Autenticación entre servicios.
- Panel de monitoreo.
- Integración con más plataformas ITSM.

---

# Propósito del proyecto

Proyecto desarrollado como parte de un portafolio de automatización e integración de sistemas.

Demuestra experiencia en:

- Desarrollo backend con Node.js.
- Integración mediante APIs REST.
- Arquitecturas orientadas a eventos.
- Automatización de procesos.
- Integración de herramientas empresariales.
- Optimización de flujos de soporte TI.

---

# Autor

**Eduardo Muñoz**

Proyecto desarrollado como práctica de integración de plataformas, automatización y desarrollo de soluciones tecnológicas.
