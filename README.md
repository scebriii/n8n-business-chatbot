# Chatbot Comercial con IA — n8n

Agente conversacional que atiende clientes, cualifica leads y los envia por email automaticamente.

## Que hace

- Chat embebido en web via n8n Chat Trigger
- GPT-4o-mini con memoria de conversacion (15 mensajes)
- Cualifica leads: detecta interes comercial real y recopila datos de contacto
- Envia email automatico con datos del lead al equipo de ventas (Gmail Tool)
- Herramientas integradas: calculadora, fecha/hora actual, Think (razonamiento)
- Adaptable a cualquier sector (ejemplo: padel/deportes)

## Stack

n8n · OpenAI GPT-4o-mini · Gmail API · Buffer Memory

## Setup

1. Importa `workflow.json` en n8n
2. Credenciales: OpenAI API, Gmail OAuth2
3. Edita el system prompt con tu sector y servicios
4. Reemplaza `YOUR_EMAIL` con el email donde recibir leads
5. Activa y embebe el widget de chat en tu web

## Autor

Sergio Cebrian · github.com/scebriii