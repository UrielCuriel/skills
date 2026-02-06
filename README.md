# Skills for AI Agents

Este repositorio contiene una colección de habilidades (skills) para agentes de IA, diseñadas para ser utilizadas con el Protocolo de Contexto de Modelo (MCP) y publicadas en [Smithery.ai](https://smithery.ai).

## Descripción

El objetivo de este proyecto es almacenar y organizar configuraciones de habilidades que permiten a los agentes de IA realizar tareas complejas de manera autónoma, interactuando con herramientas locales y APIs.

## Habilidades Disponibles

Actualmente el repositorio incluye las siguientes habilidades:

*   **[Smart Git Commit (Español)](commit-es/SKILL.md)**: Una habilidad avanzada para generar mensajes de commit siguiendo el estándar de *Conventional Commits*, pero completamente en español. Analiza el estado actual de git, los diffs y crea mensajes descriptivos y semánticos automáticamente.

## Estructura del Proyecto

Cada habilidad se encuentra en su propio directorio y contiene un archivo de definición (generalmente `SKILL.md` o `prompt.md`) que describe cómo debe comportarse el agente.

```
.
├── commit-es/          # Habilidad para commits en español
│   └── SKILL.md        # Definición del prompt y herramientas
└── README.md
```

## Uso con Smithery.ai

Para utilizar estas habilidades en tu flujo de trabajo con Smithery:

1.  Asegúrate de tener un cliente compatible con MCP (como Claude Desktop o una implementación personalizada).
2.  Importa este repositorio o la habilidad específica a través de la plataforma Smithery.ai (una vez publicado).

## Contribución

¡Las contribuciones son bienvenidas! Si tienes una nueva habilidad que te gustaría compartir:

1.  Crea una nueva carpeta con el nombre de la habilidad.
2.  Añade tu archivo de definición de la habilidad (ej. `SKILL.md`).
3.  Envía un Pull Request.
