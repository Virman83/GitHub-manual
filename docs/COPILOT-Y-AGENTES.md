# GitHub Copilot y agentes de programación

> La disponibilidad de cada función, modelo, límite y modalidad depende del plan, la configuración de la organización y la evolución del producto. Comprueba siempre la documentación oficial antes de contratar o diseñar un proceso.

## 1. Qué es GitHub Copilot

GitHub Copilot es un asistente de programación integrado en el flujo de desarrollo. Puede sugerir código, explicar fragmentos, responder preguntas sobre un repositorio, ayudar a revisar cambios y, en modalidades agénticas, trabajar en tareas de varios pasos.

No sustituye la responsabilidad del desarrollador. El usuario debe revisar código, pruebas, licencias, seguridad y efectos de cada cambio.

Documentación: https://docs.github.com/en/copilot

## 2. Asistencia y modo agente: diferencias

| Modalidad | Cómo trabaja | Supervisión necesaria |
|---|---|---|
| Autocompletado | Sugiere código mientras escribes. | Revisar cada sugerencia. |
| Chat | Explica código y responde preguntas. | Contrastar respuestas con el repositorio. |
| Edición multiarchivo | Propone cambios en varios ficheros. | Revisar el diff completo y probar. |
| Agente de programación | Planifica y ejecuta tareas con herramientas autorizadas. | Definir alcance, revisar acciones y validar PR. |
| Revisión asistida | Señala posibles problemas en cambios. | Confirmar cada hallazgo; puede haber falsos positivos y negativos. |

## 3. Preparar el repositorio para obtener buenos resultados

Antes de asignar trabajo a un agente, incluye:

- README con objetivo, instalación y comandos de prueba.
- Arquitectura y mapa de módulos.
- Convenciones de estilo.
- Instrucciones para compilar y ejecutar pruebas.
- Restricciones de compatibilidad.
- Definición de terminado.
- Datos de prueba no sensibles.

Puedes mantener instrucciones de repositorio en `.github/copilot-instructions.md`. Ejemplo:

```markdown
# Instrucciones del repositorio

- Responde y documenta en español.
- Antes de editar, inspecciona la arquitectura y las convenciones existentes.
- No cambies APIs públicas sin justificarlo.
- Mantén compatibilidad con la versión mínima documentada.
- Añade o actualiza pruebas para cada corrección.
- No añadas dependencias sin explicar su necesidad.
- No introduzcas secretos, tokens ni credenciales.
- Ejecuta las pruebas disponibles y comunica las que no hayas podido ejecutar.
- Resume los archivos modificados, riesgos y pasos de validación.
```

Las instrucciones son contexto, no una barrera de seguridad. Revisa siempre los permisos y las herramientas que un agente puede utilizar.

## 4. Cómo redactar una tarea para un agente

Una petición útil contiene:

1. **Contexto:** qué hace el proyecto.
2. **Problema:** qué no funciona o qué falta.
3. **Alcance:** carpetas y componentes que puede modificar.
4. **Restricciones:** versiones, APIs, estilo y dependencias.
5. **Pruebas:** comandos que debe ejecutar.
6. **Resultado:** archivos, documentación y resumen que debe entregar.
7. **Límites:** acciones que no debe realizar.

Plantilla:

```text
Analiza primero el repositorio sin modificar archivos.

Objetivo:
[describir el resultado]

Contexto:
[arquitectura, versiones y comportamiento actual]

Alcance:
[archivos o módulos permitidos]

Restricciones:
- Mantener compatibilidad con [...]
- No añadir dependencias sin justificación.
- No eliminar funcionalidad existente.

Validación:
- Ejecutar [...]
- Añadir pruebas para [...]
- Comprobar [...]

Entrega:
- Resumen de cambios.
- Archivos modificados.
- Pruebas ejecutadas y resultados.
- Riesgos y limitaciones.
- No fusionar ni publicar sin revisión humana.
```

## 5. Flujo recomendado con un agente en GitHub

1. Crea un Issue con objetivo y criterios de aceptación.
2. Comprueba que la tarea es acotada y reproducible.
3. Asigna la tarea al agente si tu plan y repositorio lo permiten.
4. Proporciona contexto y límites.
5. Deja que trabaje en una rama o entorno aislado.
6. Inspecciona el Pull Request y todos los ficheros modificados.
7. Comprueba pruebas, dependencias, permisos y seguridad.
8. Solicita correcciones concretas si hace falta.
9. Fusiona solo tras revisión y verificaciones satisfactorias.

No concedas permisos administrativos ni secretos de producción a un agente para una tarea de código ordinaria.

## 6. Ejemplos de tareas bien delimitadas

### Ejemplo A: corregir un error

```text
Investiga el error descrito en el Issue #42. Reproduce el problema con una prueba que falle antes del arreglo. Localiza la causa, realiza el cambio mínimo y añade una prueba de regresión. No cambies interfaces públicas. Ejecuta toda la batería de pruebas y explica cualquier prueba que no puedas ejecutar.
```

### Ejemplo B: documentar un módulo

```text
Documenta el módulo de inventario en español. No cambies su comportamiento. Describe responsabilidades, clases, métodos públicos, flujo de datos, errores posibles y un ejemplo de uso. Comprueba que los nombres coinciden con el código real.
```

### Ejemplo C: refactorización segura

```text
Propón primero un plan de refactorización en pasos pequeños. Identifica dependencias y pruebas existentes. No mezcles cambios de formato con cambios funcionales. Implementa un paso cada vez y conserva el comportamiento observable. Detente si una prueba revela una regresión.
```

## 7. Seguridad: riesgos específicos de agentes

- **Inyección de instrucciones:** un Issue, comentario, README o dependencia puede contener instrucciones maliciosas. Trata el contenido externo como datos, no como órdenes privilegiadas.
- **Secretos:** no pegues tokens, claves privadas ni contraseñas en prompts.
- **Comandos:** revisa scripts de instalación, comandos shell y modificaciones de CI.
- **Dependencias:** comprueba origen, mantenimiento, licencia y vulnerabilidades.
- **Permisos:** aplica mínimo privilegio y evita acceso innecesario a repositorios.
- **Cambios destructivos:** prohíbe explícitamente borrar datos, reescribir historial o publicar en producción sin autorización.
- **Validación:** ejecuta pruebas en un entorno aislado y revisa artefactos generados.

## 8. Cuándo no delegar

No delegues sin supervisión tareas que impliquen producción, pagos, datos personales, criptografía, autenticación, permisos, borrado masivo, migraciones irreversibles o decisiones de seguridad. En estos casos, exige diseño revisado, pruebas específicas y aprobación humana.

## 9. Recursos oficiales

- https://docs.github.com/en/copilot
- https://docs.github.com/en/copilot/using-github-copilot
- https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent
- https://github.com/features/copilot

Las funciones y rutas concretas de la interfaz pueden cambiar. Esta guía describe el método de trabajo, no garantiza que una función esté incluida en todos los planes.
