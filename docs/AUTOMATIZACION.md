# GitHub Actions y CI/CD

## 1. Conceptos

GitHub Actions automatiza pruebas, compilaciones, análisis y despliegues. Un workflow es un archivo YAML ubicado en .github/workflows/.

- **Evento:** push, pull_request, schedule, workflow_dispatch, release, entre otros.
- **Job:** conjunto de pasos ejecutados en un runner.
- **Runner:** máquina que ejecuta el job.
- **Step:** comando o acción reutilizable.
- **Artifact:** archivo generado y conservado como resultado de una ejecución.

![Pestaña Actions](https://docs.github.com/assets/cb-12958/images/help/repository/actions-tab-global-nav-update.png)

## 2. Primer workflow de Python

Crea .github/workflows/tests.yml:

~~~yaml
name: Pruebas de Python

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

Este ejemplo presupone que el proyecto tiene pruebas pytest en una ruta que pytest pueda descubrir. Ajusta versión y dependencias a tu proyecto. Revisa las versiones de las acciones antes de adoptarlas en producción.

### Activar y comprobar

1. Crea el archivo dentro de .github/workflows/.
2. Guarda el commit en una rama.
3. Abre un PR o realiza push a main.
4. Abre **Actions**.
5. Selecciona el workflow.
6. Abre la ejecución más reciente.
7. Expande el job y revisa los logs.

![Lista de workflows](https://docs.github.com/assets/cb-64036/images/help/repository/actions-quickstart-workflow-sidebar.png)

![Resumen de un job](https://docs.github.com/assets/cb-53820/images/help/repository/actions-quickstart-job.png)

## 3. Variables y secretos

Guarda secretos en Settings → Secrets and variables → Actions. Ejemplo de uso:

~~~yaml
env:
  TELEGRAM_TOKEN: ${{ secrets.TELEGRAM_TOKEN }}
~~~

No imprimas el valor, no lo escribas en archivos de artefactos y no lo incluyas en mensajes de error. Para el token automático del workflow, define permisos mínimos:

~~~yaml
permissions:
  contents: read
~~~

Añade permisos adicionales solo cuando el job realmente los necesite. No ejecutes código no confiable de Pull Requests con secretos privilegiados.

## 4. Ejemplo de validación de documentación

~~~yaml
name: Validar Markdown
on:
  pull_request:
    paths:
      - "**.md"
      - ".github/workflows/**"

permissions:
  contents: read

jobs:
  markdown:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Comprobar enlaces y Markdown
        run: |
          echo "Añade aquí el linter elegido y su configuración."
~~~

El paso es un marcador de ejemplo, no una validación real. Sustitúyelo por una herramienta concreta (por ejemplo markdownlint-cli2) y fija la versión.

## 5. Programar una ejecución

~~~yaml
on:
  schedule:
    - cron: "15 6 * * 1"
  workflow_dispatch:
~~~

Los horarios cron de Actions se interpretan en UTC. Los workflows programados pueden retrasarse y se ejecutan desde la rama predeterminada. No los uses como único mecanismo para operaciones críticas o transacciones.

## 6. Artefactos

Para conservar resultados de una compilación, utiliza una acción de subida de artefactos y define retención razonable. No subas secretos, datos personales o archivos de configuración privados.

## 7. Buenas prácticas de CI/CD

- Ejecuta checks en Pull Requests.
- Fija versiones de acciones y revisa actualizaciones.
- Usa permisos mínimos.
- Separa pruebas, compilación y despliegue.
- Protege entornos de producción con aprobaciones cuando corresponda.
- Conserva logs útiles, sin secretos.
- No confíes en un workflow no probado para borrar o publicar datos.

Fuentes: [Inicio rápido de Actions](https://docs.github.com/en/actions/get-started/quickstart) · [Referencia de sintaxis](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions).
