# Centinela · Agente de IA para mantenimiento de flota

> Proyecto desarrollado en el **Hackatón Bécalos**.

Interfaz web de chat para reportar el estado de las unidades de una flota de transporte. Los mensajes se envían a un flujo de **n8n**, donde un agente de IA los analiza y responde. La pantalla muestra el estado de la unidad (por ejemplo, OPERATIVO) y un puntaje.

## Cómo funciona

1. El operador escribe en el chat cómo está su unidad.
2. `script.js` manda el mensaje con `fetch` al webhook de n8n.
3. El flujo de n8n procesa el mensaje con IA y devuelve la respuesta.
4. La interfaz muestra la respuesta y actualiza el estado de la unidad.

## Tecnologías

HTML · CSS · JavaScript · n8n · IA generativa

## Cómo ejecutarlo

1. Configura la URL de tu webhook de n8n en la constante `N8N_URL` de `script.js`.
2. Abre `index.html` en el navegador.
