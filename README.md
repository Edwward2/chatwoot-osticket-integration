Chatwoot + osTicket Integration

Servicio de integración para conectar una plataforma de atención conversacional con un sistema de gestión de tickets mediante Webhooks y APIs REST.

El proyecto permite automatizar el traspaso de conversaciones desde Chatwoot hacia osTicket, transformando chats resueltos en tickets estructurados con su respectivo historial de conversación (transcript).

Desarrollado como solución de integración empresarial para optimizar procesos de soporte, reducir tareas manuales y mejorar la trazabilidad de requerimientos.

Arquitectura
Cliente
   |
   v
Chatwoot
   |
   | Webhook
   v
Node.js Integration Service
   |
   | API REST
   v
osTicket
Características principales
Integración mediante Webhooks de Chatwoot.
Procesamiento automático de conversaciones.
Generación de transcript estructurado.
Filtrado de mensajes automáticos.
Detección de conversaciones cerradas/resueltas.
Creación automática de tickets en osTicket.
Comunicación mediante APIs REST.
Servicio desplegable mediante Node.js.
Entorno de pruebas con Docker.
Tecnologías utilizadas
Backend / Integración
Node.js
JavaScript
APIs REST
Webhooks
JSON
Plataformas integradas
Chatwoot
osTicket
Infraestructura
Docker
Docker Compose
Linux / WSL2
Componentes del sistema
Chatwoot

Plataforma de atención al cliente utilizada para gestionar conversaciones.

Repositorio oficial:

https://github.com/chatwoot/chatwoot

osTicket

Sistema de gestión de tickets utilizado como destino de los casos generados.

Sitio oficial:

https://osticket.com

Integration Service

Servicio desarrollado en Node.js encargado de:

Recibir eventos desde Chatwoot.
Procesar información de conversaciones.
Generar transcript.
Enviar tickets mediante API REST a osTicket.

Archivos principales:

integration-service/

├── server.js
├── sender.js
├── package.json
└── package-lock.json
Estructura del proyecto
chatwoot-osticket-integration/

├── Osticket/
│   └── docker-compose.yml

├── integration-service/
│   ├── server.js
│   ├── sender.js
│   ├── package.json
│   └── package-lock.json

├── test_chat.html

├── .gitignore

└── README.md
Instalación
Requisitos
Node.js 18+
Docker
Docker Compose
Git
Clonar proyecto
git clone https://github.com/Edwward2/chatwoot-osticket-integration.git

cd chatwoot-osticket-integration
Ejecutar Integration Service
cd integration-service

npm install

node server.js

Servicio disponible:

http://localhost:3001
Ejecutar osTicket
cd Osticket

docker compose up -d

Acceso:

http://localhost:8080
Configuración Webhook Chatwoot

Endpoint:

http://TU_IP:3001/webhook

Eventos utilizados:

conversation_updated
conversation_status_changed
Flujo del proceso
Usuario inicia conversación en Chatwoot.
Chatwoot genera evento mediante Webhook.
Node.js recibe y procesa la información.
Se limpia y estructura el historial.
Al cerrar la conversación se genera un ticket.
osTicket recibe la información mediante API REST.
Ejemplo de resultado

Conversación Chatwoot:

[Agente]
Hola, ¿en qué puedo ayudarte?

[Cliente]
Necesito soporte con mi cuenta.

↓

Ticket generado en osTicket:

Título:
Chat Chatwoot #15

Contenido:
Transcript completo de la conversación
Estado del proyecto

Implementado:

✅ Recepción de Webhooks
✅ Procesamiento de conversaciones
✅ Generación de transcript
✅ Integración API REST osTicket
✅ Creación automática de tickets
✅ Despliegue mediante Docker

Objetivo del proyecto

Proyecto desarrollado para demostrar capacidades en:

Integración entre plataformas empresariales.
Desarrollo backend con Node.js.
Consumo y creación de APIs REST.
Automatización de procesos operativos.
Arquitecturas orientadas a eventos.
Optimización de flujos de soporte TI.
