---
name: jira-propose
description: Crea una propuesta OpenSpec a partir de una issue de Jira usando Atlassian MCP. Úsalo cuando el usuario escriba "/jira-propose <JIRA_KEY> [CHANGE_ID]".
---

# Jira to OpenSpec

Esta skill utiliza una issue de Jira como fuente de entrada para OpenSpec.

## Uso

/jira-propose <JIRA_KEY> [CHANGE_ID]

Ejemplos:

/jira-propose PROJ-123

/jira-propose PROJ-123 add-task-filtering

## Responsabilidad

Esta skill actúa únicamente como adaptador entre Jira y OpenSpec.

Debe:

1. recuperar la información de Jira mediante Atlassian MCP;
2. preservar fielmente el contexto recuperado;
3. determinar el identificador del cambio OpenSpec;
4. delegar el análisis y creación de la especificación en la skill `openspec-propose`.

No debe crear por sí misma proposal, specs, design ni tasks.

No debe implementar código.

---

## Paso 1 - Interpretar argumentos

Interpreta el primer argumento como:

JIRA_KEY

Interpreta el segundo argumento, si existe, como:

CHANGE_ID

JIRA_KEY es obligatorio.

Si no se proporciona, solicita una clave de Jira y detén el proceso.

Ejemplo:

PROJ-123

---

## Paso 2 - Recuperar Jira

Utiliza las herramientas disponibles mediante el MCP de Atlassian/Jira para recuperar la issue JIRA_KEY.

Obtén, cuando estén disponibles:

- issue key;
- issue type;
- summary;
- description;
- acceptance criteria;
- campos explícitos de business rules;
- priority;
- labels;
- parent o epic;
- linked issues que aporten contexto relevante;
- comentarios que contengan aclaraciones relevantes sobre los requisitos.

No realices ninguna operación de escritura sobre Jira.

No:

- edites la issue;
- añadas comentarios;
- cambies su estado;
- modifiques campos.

---

## Paso 3 - Preservar el contexto

Mantén toda la información recuperada de Jira disponible como contexto para OpenSpec.

Preserva la procedencia de la información.

Cuando sea posible, distingue entre:

- Description;
- Acceptance Criteria;
- otros campos Jira;
- Epic / Parent;
- Linked Issues;
- comentarios, conservando autor y fecha cuando sean relevantes.

No conviertas todavía esta información en una especificación.

En esta fase:

- NO generes requisitos OpenSpec;
- NO conviertas Acceptance Criteria en escenarios;
- NO diseñes la solución;
- NO generes tasks;
- NO inventes requisitos;
- NO resuelvas silenciosamente ambigüedades.

Tu responsabilidad es recuperar y preservar la fuente Jira.

El análisis funcional corresponde a OpenSpec.

---

## Paso 4 - Determinar CHANGE_ID

Si el usuario proporciona CHANGE_ID, utilízalo sin modificarlo.

Si no proporciona CHANGE_ID, deriva uno a partir del summary de Jira.

El identificador debe ser:

- corto;
- descriptivo;
- kebab-case.

Ejemplo:

Summary:

Filter tasks by status and category

CHANGE_ID:

add-task-filtering

Evita identificadores genéricos como:

- change
- update
- modification
- feature

---

## Paso 5 - Delegar en OpenSpec

Una vez recuperado todo el contexto de Jira, utiliza la skill:

openspec-propose

equivalente a:

/openspec-propose <CHANGE_ID>

Proporciona a `openspec-propose` como contexto funcional toda la información recuperada de Jira durante los pasos anteriores.

Indica expresamente a OpenSpec que:

- la issue JIRA_KEY es la fuente de la necesidad funcional;
- debe analizar el contenido de Jira para determinar requisitos y alcance;
- debe identificar ambigüedades, supuestos y preguntas abiertas;
- debe conservar trazabilidad con JIRA_KEY en proposal.md;
- debe seguir el flujo y las convenciones oficiales de OpenSpec;
- no debe inventar funcionalidad no respaldada por Jira.

No dupliques dentro de esta skill el análisis que corresponde a `openspec-propose`.

---

## Paso 6 - Convenciones del proyecto

Los artefactos OpenSpec deben escribirse en español de España.

Mantén en inglés los identificadores técnicos existentes, incluyendo:

- clases;
- métodos;
- funciones;
- packages;
- endpoints;
- tablas;
- campos;
- enums;
- comandos;
- nombres de componentes técnicos.

Cuando OpenSpec transforme Acceptance Criteria en escenarios verificables, utiliza cuando resulte apropiado:

DADO

CUANDO

ENTONCES

No inventes criterios de aceptación que no estén respaldados por Jira.

---

## Paso 7 - Finalizar

Después de que `openspec-propose` termine, informa de:

- Jira issue utilizada;
- CHANGE_ID utilizado;
- ruta del cambio OpenSpec;
- artefactos creados;
- preguntas abiertas detectadas.

No ejecutes `openspec-apply-change`.

La implementación debe comenzar únicamente cuando el usuario la solicite explícitamente.