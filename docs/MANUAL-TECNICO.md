# Manual técnico de GitHub

> Manual de consulta. Los nombres de menús pueden variar ligeramente por idioma, plan, permisos y cambios de interfaz. Cuando haya diferencias, prevalece la documentación oficial enlazada.

## Cómo utilizarlo

- **Principiante:** capítulos 1–8.
- **Intermedio:** Git local, ramas, Pull Requests y colaboración.
- **Avanzado:** Actions, seguridad, API, políticas y diagnóstico.
- **Administrador:** permisos, reglas de ramas, secretos, auditoría y continuidad.

En los ejemplos se utiliza un repositorio ficticio llamado curso-github. Sustituye USUARIO por tu cuenta. Nunca copies credenciales reales en comandos o archivos.

---

# Capítulo 1. Git, GitHub y control de versiones

![Vista de navegación de un repositorio GitHub](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

![Logotipo de GitHub](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

**Git** es un sistema distribuido de control de versiones. Mantiene un historial local de instantáneas (commits), permite comparar cambios y trabajar con ramas. **GitHub** aloja repositorios Git y añade colaboración, revisión, automatización, gestión de trabajo y seguridad.

### Modelo mental

1. Editas archivos en tu carpeta de trabajo.
2. Preparas los cambios que quieres registrar (staging area).
3. Creas un commit local.
4. Envías los commits a GitHub (push).
5. Recibes cambios remotos mediante fetch y los integras mediante merge o rebase.

~~~text
Carpeta de trabajo -> Staging -> Commit local -> Push -> GitHub
        ^                                             |
        +---------------- Pull / Fetch ---------------+
~~~

| Término | Definición |
|---|---|
| Repositorio | Proyecto más metadatos e historial Git. |
| Commit | Instantánea identificada por un hash. |
| Rama | Referencia móvil a una línea de desarrollo. |
| Remoto | Alias de otro repositorio, normalmente origin. |
| Clone | Copia local del repositorio y su historial. |
| Fork | Copia alojada bajo otra cuenta u organización. |
| Pull Request | Propuesta de integrar cambios y revisarlos. |
| Release | Publicación identificable de una versión. |

**Ejemplo:** si una actualización del sistema de combate introduce un fallo, el historial permite localizar el commit, revisar el diff y crear un commit de reversión. GitHub no sustituye las copias de seguridad.

Fuentes: [¿Qué es Git?](https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones) · [Documentación de GitHub](https://docs.github.com/es).

# Capítulo 2. Cuenta, perfil y seguridad inicial

![Menú de GitHub](https://docs.github.com/assets/cb-29762/images/help/repository/repo-create-global-nav-update.png)

### Crear la cuenta

1. Abre [github.com](https://github.com/).
2. Selecciona **Sign up**.
3. Introduce un correo al que tengas acceso.
4. Elige un nombre de usuario estable y una contraseña única.
5. Completa la verificación y confirma el correo.
6. Inicia sesión y abre tu perfil.

### Completar el perfil

1. Abre el menú de avatar.
2. Entra en **Your profile**.
3. Selecciona **Edit profile**.
4. Añade solo los datos que quieras hacer públicos.
5. Guarda los cambios.

### Activar autenticación multifactor (2FA)

1. Abre **Settings** desde el menú de avatar.
2. Entra en **Password and authentication** (la ruta puede cambiar).
3. Busca la sección de autenticación en dos pasos.
4. Configura una aplicación TOTP, passkey o llave de seguridad admitida.
5. Guarda los códigos de recuperación fuera del ordenador principal.
6. Comprueba que puedes iniciar sesión con el segundo factor antes de cerrar la sesión actual.

Configura al menos un método alternativo de recuperación. Perder el segundo factor y los métodos de recuperación puede dejarte sin acceso.

### Métodos de autenticación para Git

- HTTPS con Git Credential Manager o un token de acceso personal.
- SSH con un par de claves pública/privada.
- GitHub CLI, que facilita el inicio de sesión.

Nunca compartas el token, la clave privada SSH ni los códigos de recuperación. Usa el alcance mínimo y una caducidad razonable.

Fuente: [Autenticación en GitHub](https://docs.github.com/es/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).

# Capítulo 3. Interfaz de un repositorio

![Pestañas de navegación de un repositorio](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

- **Code:** archivos, carpetas, ramas, etiquetas y commits.
- **Issues:** errores, propuestas y tareas.
- **Pull requests:** propuestas de integración.
- **Actions:** automatizaciones.
- **Projects:** planificación y seguimiento.
- **Security:** avisos y herramientas de seguridad.
- **Insights:** actividad y estadísticas.
- **Settings:** configuración y permisos.

No todas las pestañas aparecen siempre: dependen de las funciones habilitadas, los permisos y el tipo de repositorio.

### Inspección inicial

1. Abre la URL del repositorio.
2. Lee el nombre y la descripción.
3. Comprueba si es público o privado.
4. Identifica la rama predeterminada.
5. Lee README.md.
6. Revisa el último commit.
7. Consulta **Branches**.
8. Revisa **Releases**.
9. Comprueba **Issues** y **Pull requests**.

Antes de ejecutar un proyecto revisa la licencia, dependencias, actividad, issues, vulnerabilidades, scripts de instalación y procedencia. No ejecutes código desconocido con permisos de administrador sin revisarlo.

# Capítulo 4. Crear un repositorio desde la web

![Menú para crear repositorio](https://docs.github.com/assets/cb-29762/images/help/repository/repo-create-global-nav-update.png)

![Campo de nombre al crear un repositorio](https://docs.github.com/assets/cb-89988/images/help/repository/create-repository-name.png)

### Procedimiento

1. Inicia sesión.
2. Pulsa **+ → New repository**.
3. En **Owner**, elige tu cuenta u organización.
4. Escribe un nombre corto, por ejemplo curso-github.
5. Añade una descripción.
6. Elige **Public** o **Private**.
7. Marca **Add a README file**.
8. Añade un .gitignore adecuado si conoces el lenguaje.
9. Selecciona una licencia si quieres definir condiciones de reutilización.
10. Pulsa **Create repository**.

**Público:** cualquiera puede ver el contenido, pero no escribir sin permisos.  
**Privado:** solo las cuentas autorizadas acceden. Antes de cambiar a público, revisa archivos e historial.

### README mínimo

~~~markdown
# Curso GitHub

Descripción breve del proyecto.

## Requisitos
- Git instalado

## Instalación
Instrucciones para obtener y preparar el proyecto.

## Uso
Ejemplos de ejecución.

## Documentación
Enlace a docs/.

## Licencia
Indicar la licencia aplicable.
~~~

**Verificación:** la página muestra el nombre, la rama predeterminada y el README renderizado.

Fuente: [Inicio rápido de repositorios](https://docs.github.com/es/repositories/creating-and-managing-repositories/quickstart-for-repositories).

# Capítulo 5. Archivos, carpetas, README y Markdown

![README en la lista de archivos](https://docs.github.com/assets/cb-21025/images/help/repository/create-commit-open-readme.png)

### Crear un archivo

1. Abre **Code**.
2. Pulsa **Add file → Create new file**.
3. Escribe una ruta como docs/instalacion.md. La barra / crea carpetas.
4. Escribe el contenido.
5. Revisa **Preview**.
6. Pulsa **Commit changes**.
7. Escribe un mensaje descriptivo.
8. Elige la rama y confirma.

![Botón de edición de un archivo](https://docs.github.com/assets/cb-47646/images/help/repository/edit-file-edit-button.png)

### Subir archivos existentes

1. Pulsa **Add file → Upload files**.
2. Arrastra los archivos o selecciónalos.
3. Comprueba la lista.
4. Añade un mensaje de commit.
5. Confirma en la rama adecuada.

Para muchos archivos, binarios grandes o proyectos Unity, utiliza Git/GitHub Desktop.

### Markdown esencial

~~~markdown
# Título
## Sección
**Negrita** · *cursiva* · código

- Elemento
- Otro elemento

1. Primer paso
2. Segundo paso

[Documentación](https://docs.github.com)

![Texto alternativo](ruta/imagen.png)

> Nota importante

| Campo | Valor |
|---|---|
| Rama | main |
| Estado | Activo |
~~~

Usa README como portada breve, documentación extensa en docs/, texto alternativo en imágenes y enlaces relativos dentro del repositorio. No incluyas tokens ni datos privados.

Fuente: [Sintaxis de escritura y formato](https://docs.github.com/es/get-started/writing-on-github).

# Capítulo 6. Commits e historial

![Editor de archivos y controles para registrar cambios](https://docs.github.com/assets/cb-47646/images/help/repository/edit-file-edit-button.png)

Un commit registra una instantánea del contenido preparado. Un buen commit es pequeño, coherente y descriptivo.

Ejemplos recomendados:

- feat: añadir inventario
- fix: corregir validación de maná
- docs: ampliar guía de instalación
- refactor: separar el gestor de partidas

Evita mensajes vagos como “cambios”, “prueba” o “actualización”.

### Consultar el historial

~~~bash
git log --oneline --graph --decorate --all
git show HASH
git diff HASH1 HASH2
~~~

### Revertir un cambio compartido

~~~bash
git revert HASH
git push
~~~

Revert crea un nuevo commit que invierte los efectos del commit elegido. Es normalmente más seguro que reescribir una historia ya compartida.

# Capítulo 7. Ramas y estrategia de desarrollo

![Selector de ramas](https://docs.github.com/assets/cb-29825/images/help/pull_requests/branch-dropdown.png)

Una rama permite desarrollar una funcionalidad aislada. La rama principal suele llamarse main.

Convención de nombres:

| Prefijo | Uso |
|---|---|
| feature/ | Funcionalidad nueva |
| fix/ | Corrección normal |
| hotfix/ | Corrección urgente |
| refactor/ | Reestructuración |
| docs/ | Documentación |
| release/ | Preparación de versión |

### Flujo

~~~bash
git switch main
git pull --ff-only
git switch -c feature/inventario
# editar y probar
git add .
git commit -m "feat: añadir inventario"
git push -u origin feature/inventario
~~~

Después se crea un Pull Request hacia main. Mantén las ramas de funcionalidad breves y elimínalas cuando ya no se necesiten.

# Capítulo 8. Releases y versionado

![Enlace Releases](https://docs.github.com/assets/cb-90524/images/help/releases/release-link.png)

Usa versionado semántico MAJOR.MINOR.PATCH, por ejemplo 2.4.3:

- MAJOR: cambios incompatibles.
- MINOR: funcionalidades compatibles.
- PATCH: correcciones compatibles.

~~~bash
git tag -a v1.0.0 -m "Primera versión estable"
git push origin v1.0.0
~~~

En GitHub abre **Releases → Draft a new release**, selecciona la etiqueta, escribe notas, adjunta binarios si procede y publica. No etiquetes como estable una versión que no haya pasado sus pruebas.

Fuente: [Administrar releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).

# Capítulo 9. GitHub Desktop y CLI

![Interfaz de GitHub Desktop con repositorio, rama y acciones principales](https://docs.github.com/assets/cb-54160/images/help/desktop/explore-github-desktop.png)

**GitHub Desktop** ofrece una interfaz gráfica para clonar, cambiar de rama, revisar diferencias, crear commits y sincronizar. Descarga: https://desktop.github.com/

Flujo Desktop:
1. Instala y autentica.
2. Selecciona **Clone a repository**.
3. Elige repositorio y carpeta local.
4. Abre el proyecto en tu editor.
5. Revisa los cambios en Desktop.
6. Escribe resumen y descripción.
7. Pulsa **Commit to branch**.
8. Pulsa **Push origin**.
9. Crea un Pull Request desde la aplicación o navegador.

**GitHub CLI** es útil para terminal y automatización. Descarga: https://cli.github.com/

~~~bash
gh auth login
gh auth status
gh repo clone USUARIO/REPO
gh repo list
gh issue create
gh issue list
gh pr create
gh pr list
gh run list
gh release create v1.0.0
~~~

# Capítulo 10. Forks, colaboración y permisos

![Comparación de ramas y Pull Request](https://docs.github.com/assets/cb-34097/images/help/pull_requests/pull-request-compare-pull-request.png)

Un fork es una copia alojada bajo otra cuenta. Se utiliza para contribuir a proyectos donde no tenemos permiso de escritura o para mantener una variante independiente.

Flujo típico:
1. Pulsa **Fork** en el repositorio original.
2. Clona tu fork.
3. Añade el repositorio original como remoto upstream.
4. Crea una rama de trabajo.
5. Realiza commits y push a tu fork.
6. Abre un Pull Request hacia el repositorio original.

~~~bash
git remote add upstream https://github.com/ORIGINAL/REPO.git
git fetch upstream
git switch main
git merge upstream/main
~~~

Permisos habituales: Read, Triage, Write, Maintain y Admin. Concede el menor permiso necesario. Revisa los permisos heredados de equipos y organizaciones.

# Capítulo 11. Issues, Projects y planificación

![Pestañas del repositorio](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

Un Issue debe describir una tarea, error o propuesta concreta. Incluye contexto, pasos para reproducir, resultado esperado, evidencias y criterios de aceptación.

Plantilla:

~~~markdown
## Contexto

## Pasos para reproducir
1.
2.
3.

## Resultado actual

## Resultado esperado

## Criterios de aceptación
- [ ] ...
~~~

Labels ayudan a clasificar; milestones agrupan trabajo por objetivo o versión; Projects organiza Issues y Pull Requests en tablas, tableros o roadmaps.

![Pestaña Projects](https://docs.github.com/assets/cb-4169/images/help/projects-v2/tab-projects.png)

Procedimiento para un tablero:
1. Abre **Projects** desde tu perfil o una organización.
2. Pulsa **New project**.
3. Elige Board o Table.
4. Pon un nombre y crea el proyecto.
5. Añade Issues y Pull Requests.
6. Configura campos Status, Priority y Assignee.
7. Crea vistas para backlog y trabajo en curso.

Fuentes: [Crear Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue) · [Inicio rápido Projects](https://docs.github.com/es/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects).

# Capítulo 12. Pull Requests y revisión de código

![Aviso Compare & pull request](https://docs.github.com/assets/cb-34097/images/help/pull_requests/pull-request-compare-pull-request.png)

Un Pull Request (PR) propone integrar cambios entre dos ramas. Revisa siempre base, compare, archivos modificados, pruebas y conflictos.

Procedimiento:
1. Sube la rama de trabajo.
2. Abre **Pull requests → New pull request**.
3. Selecciona base y compare.
4. Describe objetivo, cambios, pruebas y riesgos.
5. Solicita revisión.
6. Atiende comentarios y actualiza la rama.
7. Comprueba las verificaciones automáticas.
8. Fusiona con la estrategia acordada.
9. Elimina la rama si ya no se necesita.

Estrategias:
- Merge commit: conserva la topología de ramas.
- Squash and merge: agrupa commits de la rama en uno.
- Rebase and merge: reproduce commits sobre la rama base.

No apruebes cambios solo porque compilen: revisa comportamiento, seguridad, compatibilidad, pruebas y documentación.

Fuente: [Crear un Pull Request](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request).

# Capítulo 13. GitHub Actions y automatización

![Pestaña Actions](https://docs.github.com/assets/cb-12958/images/help/repository/actions-tab-global-nav-update.png)

Actions ejecuta workflows definidos en YAML dentro de .github/workflows/. Puede probar, compilar, analizar o publicar proyectos.

~~~yaml
name: Validar proyecto Python

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - name: Descargar código
        uses: actions/checkout@v6
      - name: Preparar Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Instalar dependencias
        run: |
          python -m pip install --upgrade pip
          pip install pytest
      - name: Ejecutar pruebas
        run: pytest
~~~

Este ejemplo presupone que el proyecto tiene pruebas pytest. Ajusta la versión de Python, dependencias y comandos al proyecto real. Fija las versiones de las acciones y revisa sus cambios antes de actualizarlas.

![Lista de workflows](https://docs.github.com/assets/cb-64036/images/help/repository/actions-quickstart-workflow-sidebar.png)

![Resumen de una ejecución](https://docs.github.com/assets/cb-53820/images/help/repository/actions-quickstart-job.png)

Para diagnosticar: abre Actions, selecciona el workflow, abre la ejecución fallida y expande el paso con error. No imprimas secretos en logs.

Fuente: [Inicio rápido de Actions](https://docs.github.com/en/actions/get-started/quickstart).

# Capítulo 14. Seguridad de repositorios

![Accesos a Security y Settings en la navegación del repositorio](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

- Activa 2FA y métodos de recuperación.
- No guardes secretos en el repositorio.
- Utiliza .gitignore para excluir .env, claves y artefactos locales.
- Usa GitHub Secrets para credenciales de workflows.
- Aplica permisos mínimos al GITHUB_TOKEN.
- Revisa dependencias y alertas.
- Protege la rama principal.
- Revisa periódicamente colaboradores y aplicaciones autorizadas.

Si publicas un secreto:
1. Revócalo inmediatamente en el servicio que lo emitió.
2. Crea una credencial nueva.
3. Revisa accesos y actividad.
4. Elimina la exposición actual.
5. Evalúa limpiar el historial con un procedimiento coordinado.
6. Considera el secreto comprometido aunque borres el archivo en un commit posterior.

Fuente: [Seguridad de la cuenta](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure).

# Capítulo 15. Administración avanzada y mantenimiento

Para repositorios de producción:
- Protege main con reglas de rama o rulesets.
- Exige Pull Requests y revisiones apropiadas.
- Exige checks de CI.
- Deshabilita force push y borrado cuando proceda.
- Define CODEOWNERS para áreas sensibles.
- Mantén plantillas de Issues y PR.
- Usa etiquetas y milestones coherentes.
- Publica releases y notas de versión.
- Revisa dependencias, permisos, tokens y aplicaciones.
- Conserva copias de seguridad independientes.

![Diálogo de selección de rama base de PR](https://docs.github.com/assets/cb-68487/images/help/desktop/base-branch-selection.png)

Las opciones disponibles dependen del plan, del tipo de repositorio y de la política de la organización. No asumas que una regla está activa: comprueba su estado en Settings.

# Capítulo 16. API, Webhooks e integraciones

![Punto de entrada a las funciones de automatización del repositorio](https://docs.github.com/assets/cb-12958/images/help/repository/actions-tab-global-nav-update.png)

La REST API y GraphQL API permiten automatizar la consulta y gestión de repositorios, Issues, PR, releases y otros recursos.

- REST: https://docs.github.com/en/rest
- GraphQL: https://docs.github.com/en/graphql
- Webhooks: https://docs.github.com/en/webhooks

Para scripts personales, utiliza tokens fine-grained con permisos mínimos y almacenamiento seguro. Para integraciones organizativas, evalúa GitHub Apps. En Actions, prefiere GITHUB_TOKEN con permisos explícitos cuando sea suficiente.

No registres tokens en logs ni los incluyas en ejemplos ejecutables.

# Capítulo 17. Límites y decisiones de arquitectura

![Menú Code del repositorio para acceder a archivos, clonado y descarga](https://docs.github.com/assets/cb-13128/images/help/repository/code-button.png)

Git está optimizado para texto y cambios versionables. No es un sistema general de almacenamiento de grandes binarios ni una copia de seguridad integral.

- Usa Git LFS para ciertos archivos binarios grandes.
- Evita subir carpetas generadas, temporales o dependencias descargables.
- Divide repositorios cuando los proyectos tengan ciclos de vida independientes.
- Documenta las versiones de herramientas.
- Mantén un historial comprensible.
- Conserva copias externas del repositorio y de activos que no estén en Git.

Fuente: [Git LFS](https://git-lfs.com/).

# Capítulo 18. Lista de comprobación para una publicación

![Acceso a Releases en la página de un repositorio](https://docs.github.com/assets/cb-90524/images/help/releases/release-link.png)

Antes de publicar una versión:

- [ ] Rama de destino revisada.
- [ ] Pruebas automáticas satisfactorias.
- [ ] Pruebas manuales esenciales completadas.
- [ ] Dependencias y versiones documentadas.
- [ ] No hay secretos ni archivos locales.
- [ ] README y manual actualizados.
- [ ] Compatibilidad y cambios incompatibles descritos.
- [ ] Tag correcto.
- [ ] Release notes preparadas.
- [ ] Artefactos comprobados y escaneados.
- [ ] Copia de seguridad disponible.

---

## Fuentes oficiales principales

- [GitHub Docs](https://docs.github.com/es)
- [Git Book](https://git-scm.com/book/es/v2)
- [GitHub Skills](https://skills.github.com/)
- [GitHub Desktop](https://desktop.github.com/)
- [GitHub CLI](https://cli.github.com/)
- [GitHub Actions](https://docs.github.com/en/actions)
