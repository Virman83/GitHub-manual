# Guía visual: pantallas de GitHub explicadas

Esta guía acompaña las capturas oficiales enlazadas en el manual. Para evitar confundir una ilustración con una captura literal de tu cuenta, los diagramas de esta página son **esquemas didácticos anotados**: reproducen la organización general de los controles y no muestran datos reales ni garantizan que la interfaz actual sea idéntica.

## 1. Página principal de un repositorio

![Esquema anotado de la navegación del repositorio](../assets/visual/repositorio-anotado.svg)

| Zona | Qué encontrarás | Qué comprobar |
|---|---|---|
| Código | Archivos, carpetas, ramas y commits. | Rama seleccionada y README. |
| Issues | Tareas, errores y propuestas. | Estado, etiquetas y responsables. |
| Pull requests | Cambios propuestos. | Rama base, revisiones y checks. |
| Actions | Automatizaciones. | Última ejecución y errores. |
| Settings | Configuración. | Permisos, reglas y seguridad. |

**Procedimiento:** abre el repositorio, identifica la rama por defecto, revisa el README y localiza las secciones que utilizarás antes de modificar nada.

## 2. Crear una rama de trabajo

![Esquema anotado de ramas](../assets/visual/ramas-anotado.svg)

1. Abre el selector de ramas.
2. Escribe un nombre nuevo, por ejemplo `feature/nueva-funcion`.
3. Crea la rama a partir de la base correcta.
4. Comprueba que el selector muestra la rama nueva.
5. Realiza cambios sin tocar directamente `main`.

**Error habitual:** crear la rama desde una rama desactualizada. Antes de empezar, sincroniza la base con el remoto.

## 3. Crear un Pull Request

![Esquema anotado de Pull Request](../assets/visual/pull-request-anotado.svg)

1. Comprueba la rama base y la rama de comparación.
2. Lee el diff completo.
3. Explica el objetivo y las pruebas.
4. Vincula el Issue relacionado.
5. Solicita revisión.
6. Espera a que los checks requeridos terminen.
7. Fusiona con la estrategia definida por el proyecto.

**No hagas clic en Merge solo porque el botón esté habilitado:** revisa conflictos, pruebas, comentarios y permisos.

## 4. Revisar una ejecución de Actions

![Esquema anotado de Actions](../assets/visual/actions-anotado.svg)

1. Abre la pestaña Actions.
2. Selecciona el workflow correcto.
3. Abre la ejecución asociada al commit o PR.
4. Identifica el job fallido.
5. Expande el paso con error.
6. Lee el primer error relevante, no solo el último mensaje.
7. Corrige y vuelve a ejecutar.

Nunca pegues en Issues o capturas públicas logs que contengan tokens, URLs privadas o datos personales.

## 5. Capturas oficiales de referencia

Las siguientes imágenes proceden de la documentación pública de GitHub y pueden cambiar con el tiempo:

- [Crear repositorio](https://docs.github.com/assets/cb-89988/images/help/repository/create-repository-name.png)
- [Navegación de repositorio](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)
- [Editar archivo](https://docs.github.com/assets/cb-47646/images/help/repository/edit-file-edit-button.png)
- [Comparar ramas para un PR](https://docs.github.com/assets/cb-34097/images/help/pull_requests/pull-request-compare-pull-request.png)
- [Pestaña Actions](https://docs.github.com/assets/cb-12958/images/help/repository/actions-tab-global-nav-update.png)
- [Interfaz de GitHub Desktop](https://docs.github.com/assets/cb-54160/images/help/desktop/explore-github-desktop.png)

Los diagramas SVG de este manual son elaboraciones didácticas propias. No son capturas oficiales ni una reproducción exacta de la interfaz.
