# Checkpoint 1: Motor de Razonamiento Base y Agente con Herramientas (n8n)

Este repositorio contiene la primera versión del motor de automatización inteligente desarrollado como punto de partida para el proyecto integrador. El flujo implementa un agente autónomo basado en el ciclo ReAct capaz de procesar requerimientos desestructurados y consultar dinámicamente fuentes de datos externas.

## 🚀 Arquitectura del Flujo

* **Disparador (Trigger):** Captura de mensajes e instrucciones iniciales de usuario mediante el nodo `When chat message received`.
* **Cerebro (AI Agent):** Nodo central configurado en modo *Tools Agent*, enlazado a un modelo de lenguaje de alta fidelidad y acotado mediante un System Prompt modular con guardrails estrictos de iteración.
* **Extensión y Herramientas (Tools):** Integración lateral de un nodo de **Google Sheets** (`Get row(s) in sheet`) dotado de una descripción semántica detallada para la resolución autónoma de consultas de negocio.
* **Observabilidad y Notificaciones:** Registro y envío automático del resultado de las ejecuciones mediante un nodo de mensajería (`Gmail / Send a message`).

## 🛠️ Requisitos y Ejecución
1. Importar el archivo `checkpoint1_erick_miranda.json` dentro de una instancia activa de [n8n](https://n8n.io/).
2. Configurar las credenciales OAuth2 correspondientes para Google Drive, Google Sheets y el servicio de mensajería.
3. Ejecutar pruebas manuales desde el panel de chat integrado para auditar la traza de razonamiento y el correcto funcionamiento del ciclo ReAct.
