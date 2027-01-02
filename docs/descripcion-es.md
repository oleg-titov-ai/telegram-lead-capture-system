# Descripción del proyecto — Telegram Lead Capture System

## Resumen

**Telegram Lead Capture System** muestra una arquitectura para recibir solicitudes desde un formulario web o un bot de Telegram, guardarlas en PostgreSQL y generar avisos según el resultado y la configuración del cliente.

La solución utiliza n8n como orquestador y puede adaptarse a varios clientes, sitios web o sucursales. El [flujo de ejemplo](../n8n/workflow-placeholder.json) contiene ramas conectadas, pero está inactivo y requiere configuración y pruebas locales.

## Funciones principales

- formulario de captación en el sitio web;
- bot de Telegram con preguntas breves;
- almacenamiento de leads en PostgreSQL;
- estado de conversación del bot;
- notificaciones para gerentes;
- configuración multi-cliente;
- placeholders seguros para demostración.

## Flujo del formulario web

```text
Formulario web
      ↓
Webhook de n8n
      ↓
Validación y normalización
      ↓
PostgreSQL
      ↓
Respuesta pública al formulario
      ↓
Aviso al responsable o grupo, si corresponde
```

La función SQL actual comprueba que el cliente exista y esté activo, pero no valida el consentimiento ni todos los campos obligatorios antes de guardar una solicitud. La validación del diagrama es un objetivo pendiente, no una garantía de la implementación. El nodo de normalización utiliza `demo-client` cuando falta `client_slug` o está vacío; es un valor de demostración, no una credencial. Antes de conectar varios clientes, exige un identificador de enrutamiento explícito y válido y comprueba que una solicitud sintética sin él no se asigne al cliente de demostración. El flujo de ejemplo puede responder HTTP 200 incluso cuando el resultado contiene `ok=false`; comprueba el cuerpo de la respuesta, el registro en PostgreSQL y el resultado del aviso por separado. Consulta las [notas de arquitectura](architecture.md) y prueba los rechazos con datos sintéticos antes de habilitar el webhook público.

## Flujo del bot

```text
Cliente abre el bot
      ↓
Filtro: solo chat privado
      ↓
Bot hace preguntas
      ↓
PostgreSQL guarda el estado
      ↓
Lead completado
      ↓
Aviso al gerente, si corresponde
```

El flujo debe rechazar o gestionar los mensajes sin texto y las respuestas en blanco sin avanzar la conversación. La función SQL de ejemplo aún no valida que la respuesta contenga texto antes de pasar al siguiente paso. Consulta las [notas del flujo](../n8n/workflow-notes.md) y comprueba este caso con datos sintéticos antes de habilitar el bot.

## Valor previsto para el negocio

- reducir el tiempo de respuesta y la pérdida de solicitudes;
- centralizar los registros;
- reutilizar el diseño en distintos despliegues;
- facilitar una futura integración con CRM.

Son objetivos del diseño, no resultados medidos. La reducción de costes y tiempos deberá evaluarse en un despliegue verificado.

## Seguridad

El repositorio público no debe contener tokens, contraseñas, IDs reales, URLs privadas de webhooks ni datos reales de clientes.
