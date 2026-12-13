# ai-kit-ui-livewire — el chat RAG para Laravel

> Ficha de portafolio. Documentación de uso: [`README.md`](README.md) · Guía de desarrollo: [`DEVELOPMENT.md`](DEVELOPMENT.md)

## Qué es

La interfaz de chat de la suite ai-kit: un componente Livewire que se suelta en cualquier vista Blade y da un asistente RAG con **streaming token a token**, **citas navegables** e **historial de conversación**, sin escribir una línea de JavaScript ni configurar un bundler.

- **Paquete**: `freddymx/ai-kit-ui-livewire` (MIT) en Packagist
- **Versión actual**: v0.6.0
- **Stack**: PHP 8.5+, Laravel 12 o 13, Livewire 4.4, `league/commonmark`
- **Depende de**: `freddymx/ai-kit-core ^0.6` (motor RAG) — dependencia dura
- **Commits**: 31 (22 jul – 12 dic 2026)

## El problema que resuelve

Indexaste tu base de conocimiento con el core y ahora quieres que los usuarios pregunten contra ella. Las opciones habituales son reconstruir un chat a mano (estado, streaming, scroll, markdown, sanitizado, citas, historial, permisos) o instalar un paquete de chat genérico que no sabe nada de RAG ni de tu modelo de conversaciones.

Este paquete resuelve la parte tediosa y delega el resto: el componente llama al `ChatService` del core, de modo que las respuestas son **idénticas** a las que devolverían el CLI, la API HTTP o el servidor MCP.

La decisión estructural es `<livewire:ai-kit.chat />` y nada más:

```blade
<livewire:ai-kit.chat collection="handbook" :history="true" />
```

## Funcionalidad

- **Streaming** de la respuesta token a token sobre SSE (ruta `ai-kit.stream`, eventos `delta` y `done`), con **fallback no-streamed** que funciona íntegramente dentro de Livewire si el servidor no soporta SSE.
- **Citas**: cada respuesta muestra chips de fuente (documento · fragmento · porcentaje de relevancia). Al pulsar se abre el **pasaje original** con su medidor de relevancia.
- **Historial**: con `:history="true"` y usuario autenticado, una barra lateral lista las conversaciones anteriores, permite recargar una o empezar una nueva, y **borrar** una conversación con confirmación — borrando también sus mensajes, y **solo si pertenece al participante autenticado**.
- **Selector de base de conocimiento**: opcional (`:collection-selector="true"` o `AI_KIT_UI_COLLECTION_SELECTOR=true`). Al cambiar de base se reinician mensajes, conversación y borrador, de modo que las respuestas nunca mezclan fuentes de dos bases. Por defecto está oculto para no alterar los embeds existentes.
- **Estado vacío** con mensaje accionable cuando la base no existe o no tiene contenido indexado.
- **Markdown** GitHub-flavored con el HTML escapado.
- **Cabecera *grounded***: identidad, colección activa, indicador de estado y acción de nueva conversación.
- **Sin paso de build**: vistas Blade publicables (`vendor:publish --tag=ai-kit-ui-views`), estilos en variables CSS `--ck-*` y soporte de `prefers-color-scheme`.

Cada prop booleano cae en el valor de configuración cuando se omite, así que el comportamiento por defecto se define en `config/ai-kit.php` y se puede sobrescribir instancia a instancia.

## Calidad

- **22 tests / 70 aserciones** (Pest 5), **verificados en verde el 13 de diciembre de 2026**.
- Cobertura: renderizado del componente, streaming y su fallback, historial y su borrado, y el aislamiento del texto frente a los estilos del host.

## Detalles que cuentan en una entrevista

- **La guerra contra la especificidad CSS.** Tres commits seguidos (`f5191f0`, `af09f25`, `51d562b`) corrigieron la alineación del texto de las burbujas. El motivo: el host aplicaba reglas a `p` y `li` que ganaban por especificidad al valor *heredado* de `.ck-bubble`, así que el `text-align` no se propagaba. La solución fue fijar `text-align: left !important` en la raíz, en la burbuja **y en cada elemento markdown hijo** (`p, ul, ol, li, h1–h6, blockquote, table, th, td, pre, code`), y un test congela esos selectores. Es la clase de detalle que solo aparece cuando el componente vive dentro de aplicaciones que no controlas.
- **Que el historial no sea una puerta trasera.** El borrado va por un servicio con comprobación de participante en el core, no por un `delete()` en el componente. La UI no decide permisos; los pide.
- **Streaming con salida.** Si SSE falla, el chat sigue respondiendo: el componente tiene un camino alternativo dentro de Livewire en lugar de dejar al usuario con una caja vacía.

## Para el currículum

> **ai-kit-ui-livewire** —componente de chat RAG para Laravel/Livewire 4 publicado en Packagist (MIT)—: respuestas en streaming sobre SSE con fallback no-streamed, citas de fuente navegables con pasaje y relevancia, historial de conversación por usuario con borrado seguro, selector de base de conocimiento, markdown sanitizado y diseño sin paso de build (Blade + variables CSS). 22 tests.

## Límites honestos

- Solo chat: no hay subida de documentos ni panel de administración (eso vive en `ai-kit-filament`).
- El historial necesita un usuario autenticado; sin sesión no hay barra lateral.
- El markdown se renderiza con CommonMark y HTML escapado: no hay syntax highlighting ni imágenes incrustadas.
- El streaming depende de que la instalación de Livewire soporte SSE; fuera de ahí, el camino de fallback responde al final.

## Ficha técnica

| | |
| --- | --- |
| Paquete | `freddymx/ai-kit-ui-livewire` (MIT) |
| Versión | v0.6.0 |
| Requisitos | PHP 8.5+, Laravel 12 | 13, Livewire 4.4 |
| Dependencia | `freddymx/ai-kit-core ^0.6` |
| Tests | 22 tests / 70 aserciones |
| Commits | 31 |
| Volumen | ~1.200 líneas |
