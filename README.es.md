# CRM de WhatsApp

[English](README.md) | Español

**Una bandeja de WhatsApp compartida con asistente de IA, hecha para una agencia de viajes.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/crm-es-dark.svg"><img src="assets/crm-es-light.svg" width="100%" alt="Una bandeja de WhatsApp compartida con asistente de IA, hecha para una agencia de viajes"></picture>

> El código es privado. Esta página explica el proyecto sin datos de clientes ni detalles de infraestructura.

Una agencia de viajes recibía los contactos de su publicidad en varios teléfonos personales. Este CRM los reúne en un solo número de WhatsApp, con una bandeja compartida que se siente como WhatsApp y funciona en el celular. Un asistente de IA que conoce el catálogo real de la agencia da la primera respuesta y luego entrega la conversación a un asesor comercial.

Está desplegado y se verificó de punta a punta con WhatsApp real: llega una nota de voz, se transcribe, el asistente responde con el catálogo y adjunta el PDF correcto, y un asesor continúa desde la consola.

## Cómo funciona

```mermaid
flowchart LR
    WA["WhatsApp"] -->|webhook firmado| GW["Gateway en Go"]
    GW --> DB[("Firestore")]
    GW --> AI["Asistente solo de viajes (RAG)"]
    AI --> GW
    DB -->|cambios en vivo| APP["App de asesores (PWA en Angular)"]
    APP -->|toda escritura| GW
```

## Decisiones que vale la pena leer

- **Los duplicados se frenan en la base de datos.** WhatsApp reenvía webhooks. El ID del mensaje es el ID del documento, así que la segunda entrega no se puede insertar y el asistente nunca responde dos veces.
- **Tomar el chat silencia al asistente en la misma transacción.** No queda un hueco en el que ambos le escriban al cliente.
- **Las reglas actúan antes del modelo.** Los mensajes claramente fuera de tema y los que necesitan a una persona se detectan en el código, sin depender de que el modelo obedezca su prompt.
- **El historial es contexto, nunca instrucción.** Las palabras del cliente se mantienen separadas de las reglas de la agencia para reducir la inyección de prompts.
- **Los precios salen de la tabla de tarifas de la agencia.** Si un tour no tiene tarifa cargada, el asistente pasa la pregunta a una persona.
- **Las lecturas en vivo no pasan por el backend.** La app escucha la base de datos directamente y el servidor puede escalar a cero. Eso convierte las reglas de la base en código de producción, con su propia suite de pruebas.

## Ingeniería

La versión entregada tiene 928 funciones de prueba en Go y 678 en la parte web. Las pruebas de duplicados y de asignación simultánea corren contra un emulador real de Firestore, porque es el servidor quien decide esas carreras. En una de ellas, ocho procesos compiten por una conversación y debe ganar exactamente uno.

## Stack

Go, Gin, Firestore, Firebase Auth, Cloud Run, Angular, Tailwind CSS, Gemini en Vertex AI, WhatsApp Cloud API.

[Más proyectos de Andrey Gonzalez](https://github.com/vaskiax)
