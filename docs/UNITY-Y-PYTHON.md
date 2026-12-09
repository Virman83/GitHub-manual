# GitHub aplicado a proyectos Unity y Python

## 1. Unity: preparación del proyecto

Antes de conectar Unity con Git:

1. Abre el proyecto en Unity.
2. En **Edit → Project Settings → Editor**, configura **Version Control Mode: Visible Meta Files**.
3. Configura **Asset Serialization: Force Text** cuando la versión del editor lo permita.
4. Cierra Unity antes de operaciones grandes de reorganización o cambios de rama.
5. Crea un .gitignore adaptado a la versión de Unity.
6. Conserva los archivos .meta junto con sus recursos.

Los GUID de los archivos .meta permiten a Unity mantener referencias entre escenas, prefabs, materiales, texturas, scripts y otros recursos. No borres ni recrees esos archivos a la ligera.

## 2. Unity: .gitignore de referencia

~~~gitignore
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
[Mm]emoryCaptures/

.vs/
.idea/
.gradle/
.vscode/

*.csproj
*.sln
*.user
*.pidb
*.booproj
~~~

Adapta la lista al proyecto y a las herramientas. No ignores Assets, Packages, ProjectSettings ni los archivos .meta necesarios. Revisa el .gitignore oficial de GitHub para Unity antes de adoptarlo.

## 3. Unity: escenas y archivos binarios

![Menú Code de GitHub](https://docs.github.com/assets/cb-13128/images/help/repository/code-button.png)

Recomendaciones:
- Activa serialización en texto para facilitar diffs de escenas y prefabs.
- Evita que dos personas editen simultáneamente la misma escena.
- Divide escenas grandes y utiliza prefabs cuando tenga sentido.
- Comprueba cambios de GUID y referencias tras fusionar.
- Para assets grandes o binarios, evalúa Git LFS.
- Haz copias de seguridad antes de resolver conflictos manualmente.

### Flujo sugerido

1. Una persona crea la rama feature/escena-menu.
2. Modifica escena y prefabs asociados.
3. Guarda los cambios y comprueba la escena en Unity.
4. Commit de escena, prefabs y .meta relacionados.
5. Push y Pull Request.
6. Revisión del diff y apertura del proyecto en una copia limpia.
7. Merge después de verificar que la escena y sus referencias funcionan.

## 4. Python: estructura de proyecto

~~~text
mi-aplicacion/
├── src/
│   └── app/
│       ├── __init__.py
│       └── main.py
├── tests/
│   └── test_main.py
├── docs/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── pyproject.toml
├── README.md
└── LICENSE
~~~

## 5. Python: .gitignore

~~~gitignore
__pycache__/
*.py[cod]
.venv/
venv/
.env
.env.*
!.env.example
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
dist/
build/
*.egg-info/
*.log
~~~

## 6. Dependencias y entornos

Usa un archivo de dependencias o un gestor de paquetes con versiones reproducibles. No subas el entorno virtual. Documenta versión de Python, sistema operativo, instalación, variables de entorno y comandos de ejecución.

Ejemplo de instalación en un entorno virtual:

~~~bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate
python -m pip install -r requirements.txt
~~~

No incluyas credenciales reales en requirements, pyproject, notebooks ni logs.

## 7. Raspberry Pi

Para un programa que se ejecuta en Raspberry Pi documenta:
- Modelo de placa y arquitectura.
- Sistema operativo y versión.
- Versión de Python.
- Dependencias nativas.
- Configuración de servicios y permisos.
- Variables de entorno requeridas.
- Procedimiento de instalación y actualización.
- Cómo consultar logs y reiniciar el servicio.
- Cómo recuperar una versión anterior.

No des por hecho que un paquete compilado para x86 funcionará en ARM. Prueba en el hardware y sistema operativo de destino.

## 8. Releases y entregables

Para Unity, publica builds en Releases o en almacenamiento adecuado, no necesariamente dentro del historial Git. Para Python, puedes publicar paquetes o adjuntar distribuciones verificadas. Añade notas de versión, requisitos, hashes de artefactos y pasos de instalación.
