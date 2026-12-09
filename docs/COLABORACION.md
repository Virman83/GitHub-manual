# Colaboración: Issues, Projects y Pull Requests

## 1. Issues: registrar trabajo y errores

![Navegación de Issues](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

Un Issue representa un error, una tarea o una propuesta. Para crear uno:

1. Abre la pestaña **Issues**.
2. Pulsa **New issue**.
3. Selecciona una plantilla o una incidencia en blanco.
4. Escribe un título concreto.
5. Describe el contexto y los pasos para reproducir.
6. Indica el resultado actual y el esperado.
7. Añade versión, capturas y logs sin secretos.
8. Asigna etiquetas y responsables si procede.
9. Envía la incidencia.

![Selector de plantillas de Issue](https://docs.github.com/assets/cb-35262/images/help/issues/blank-issue-link.png)

### Plantilla de error

~~~markdown
## Entorno
Sistema operativo, versión de la aplicación y configuración.

## Pasos para reproducir
1.
2.
3.

## Resultado actual

## Resultado esperado

## Evidencias
Adjuntar capturas o logs sin credenciales.

## Frecuencia
Siempre / Intermitente / Una vez.
~~~

Un buen Issue debe poder comprenderse sin tener que preguntar al autor qué quería decir.

## 2. Labels y milestones

Etiquetas recomendadas:
- bug
- feature
- enhancement
- documentation
- good first issue
- help wanted
- priority: high
- priority: medium
- priority: low

Usa nombres y colores coherentes. Las milestones agrupan trabajo asociado a una versión o fecha objetivo. No conviertas una fecha orientativa en compromiso sin validarlo con el equipo.

## 3. Projects: tablero de trabajo

![Pestaña Projects](https://docs.github.com/assets/cb-4169/images/help/projects-v2/tab-projects.png)

Projects permite ver Issues y Pull Requests en tablas, tableros Kanban o roadmaps.

### Crear un tablero

1. Abre Projects desde el perfil o la organización.
2. Pulsa **New project**.
3. Selecciona Board para un tablero visual o Table para una tabla.
4. Asigna un nombre y crea el proyecto.
5. Añade Issues y Pull Requests existentes.
6. Configura campos Status, Priority, Assignees y Iteration si son útiles.
7. Crea vistas filtradas para backlog, sprint o incidencias.
8. Define automatizaciones integradas solo después de probar sus filtros.

![Menú de Projects](https://docs.github.com/assets/cb-789/images/help/projects-v2/open-menu.png)

Ejemplo de flujo:
- Backlog: trabajo aceptado pero no iniciado.
- Ready: preparado para desarrollo.
- In progress: en desarrollo.
- In review: en revisión.
- Done: terminado y verificado.

Evita duplicar el estado de una tarea en varios tableros sin una regla clara.

Fuente: [Inicio rápido de Projects](https://docs.github.com/es/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects).

## 4. Pull Requests: propuesta de integración

![Aviso Compare & pull request](https://docs.github.com/assets/cb-34097/images/help/pull_requests/pull-request-compare-pull-request.png)

Un PR conecta una rama de origen con una rama de destino. Antes de crearlo, revisa el diff localmente y comprueba que no hay archivos temporales.

Pasos:
1. Sube la rama de trabajo.
2. Abre Pull requests → New pull request.
3. Selecciona base y compare.
4. Escribe un título descriptivo.
5. Resume el problema y la solución.
6. Indica pruebas realizadas.
7. Solicita revisores.
8. Responde a comentarios.
9. Espera a que se cumplan los checks requeridos.
10. Fusiona con la estrategia acordada.

### Plantilla recomendada

~~~markdown
## Objetivo
¿Qué necesidad o Issue resuelve?

## Solución
¿Qué se ha cambiado y por qué?

## Pruebas
- [ ] Pruebas automatizadas
- [ ] Prueba manual
- [ ] Compatibilidad comprobada

## Riesgos
Migraciones, cambios incompatibles o efectos secundarios.

Closes #123
~~~

La expresión Closes #123 vincula el PR al Issue 123 y puede cerrarlo automáticamente al fusionar, si el PR se integra en la rama predeterminada.

## 5. Revisiones de código

El revisor debe valorar:
- Corrección funcional.
- Claridad y mantenibilidad.
- Pruebas y casos límite.
- Seguridad y manejo de errores.
- Compatibilidad y migraciones.
- Rendimiento cuando sea relevante.
- Documentación.

Los comentarios deben ser concretos y respetuosos. Distingue errores bloqueantes de sugerencias.

## 6. Estrategias de merge

- **Merge commit:** conserva la historia de ramas.
- **Squash and merge:** agrupa los commits del PR en uno.
- **Rebase and merge:** reproduce los commits en la rama base.

Acordad una estrategia común. No uses rebase para reescribir commits compartidos sin coordinación.

Fuente: [Crear un Pull Request](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request).
