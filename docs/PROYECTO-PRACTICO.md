# Proyecto práctico: gestionar tareas con GitHub

Este proyecto simula el ciclo de vida de una pequeña aplicación Python. El objetivo no es aprender Python en profundidad, sino practicar el flujo completo de trabajo en GitHub: planificación, ramas, commits, revisión, pruebas, automatización y publicación.

## 1. Resultado esperado

Construiremos una aplicación de consola que permite añadir, listar y completar tareas. El proyecto tendrá esta estructura:

```text
curso-github/
├── .github/
│   └── workflows/
│       └── pruebas.yml
├── src/
│   └── tareas.py
├── tests/
│   └── test_tareas.py
├── .gitignore
├── README.md
└── requirements-dev.txt
```

## 2. Crear el repositorio

1. En GitHub, crea un repositorio llamado `curso-github`.
2. Déjalo público o privado según el objetivo del ejercicio.
3. Añade un README y un .gitignore para Python.
4. Clónalo en el ordenador:

```bash
git clone https://github.com/USUARIO/curso-github.git
cd curso-github
```

Comprueba que estás dentro del repositorio:

```bash
git status
git remote -v
```

## 3. Crear la aplicación

Crea `src/tareas.py`:

```python
"""Gestor sencillo de tareas en memoria."""

def crear_tarea(descripcion: str) -> dict:
    """Crea una tarea pendiente."""
    descripcion = descripcion.strip()
    if not descripcion:
        raise ValueError("La descripción no puede estar vacía")
    return {"descripcion": descripcion, "completada": False}


def completar_tarea(tarea: dict) -> dict:
    """Marca una tarea como completada y devuelve una copia."""
    return {**tarea, "completada": True}


def listar_tareas(tareas: list[dict]) -> str:
    """Devuelve las tareas numeradas para mostrarlas."""
    if not tareas:
        return "No hay tareas."
    lineas = []
    for numero, tarea in enumerate(tareas, start=1):
        marca = "X" if tarea["completada"] else " "
        lineas.append(f"{numero}. [{marca}] {tarea['descripcion']}")
    return "\n".join(lineas)


if __name__ == "__main__":
    tareas = [crear_tarea("Aprender commits"), crear_tarea("Abrir un Pull Request")]
    print(listar_tareas(tareas))
```

Ejecuta:

```bash
python src/tareas.py
```

## 4. Añadir pruebas

Crea `requirements-dev.txt`:

```text
pytest
```

Crea `tests/test_tareas.py`:

```python
import pytest
from src.tareas import crear_tarea, completar_tarea, listar_tareas


def test_crear_tarea():
    tarea = crear_tarea("  Estudiar Git  ")
    assert tarea == {"descripcion": "Estudiar Git", "completada": False}


def test_no_acepta_descripcion_vacia():
    with pytest.raises(ValueError):
        crear_tarea("   ")


def test_completar_no_modifica_original():
    original = crear_tarea("Probar")
    resultado = completar_tarea(original)
    assert resultado["completada"] is True
    assert original["completada"] is False


def test_listar_tareas_vacias():
    assert listar_tareas([]) == "No hay tareas."
```

Añade un archivo vacío `src/__init__.py` para facilitar las importaciones y ejecuta:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -v
```

## 5. Registrar la primera versión

```bash
git add README.md .gitignore src tests requirements-dev.txt
git commit -m "feat: crear gestor básico de tareas"
git push
```

Comprueba en GitHub que los archivos y el commit aparecen en la rama principal.

## 6. Trabajar con una rama y un Issue

1. Abre **Issues → New issue**.
2. Título: `Añadir opción para borrar una tarea`.
3. Describe el comportamiento esperado y los criterios de aceptación.
4. Crea la rama:

```bash
git switch -c feature/eliminar-tarea
```

5. Implementa la función y su prueba.
6. Ejecuta las pruebas.
7. Registra los cambios:

```bash
git add src tests
git commit -m "feat: permitir eliminar tareas"
git push -u origin feature/eliminar-tarea
```

## 7. Abrir un Pull Request

1. En GitHub, abre **Pull requests → New pull request**.
2. Base: `main`; compare: `feature/eliminar-tarea`.
3. Explica qué problema resuelve, qué archivos modifica y qué pruebas has ejecutado.
4. Vincula el Issue escribiendo `Closes #NUMERO`.
5. Revisa el diff línea por línea.
6. Fusiona cuando las comprobaciones estén correctas.
7. Elimina la rama si ya no se necesita.

## 8. Automatizar las pruebas

Crea `.github/workflows/pruebas.yml`:

```yaml
name: Pruebas Python

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  pytest:
    runs-on: ubuntu-latest
    steps:
      - name: Obtener código
        uses: actions/checkout@v6
      - name: Preparar Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Instalar dependencias
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements-dev.txt
      - name: Ejecutar pruebas
        run: python -m pytest -v
```

Sube el workflow y abre la pestaña **Actions**. Comprueba que la ejecución termina correctamente. En proyectos reales, revisa las versiones de las acciones y fija referencias seguras según la política del equipo.

## 9. Publicar una versión

Cuando la rama principal esté estable:

```bash
git switch main
git pull --ff-only
git tag -a v1.0.0 -m "Primera versión estable"
git push origin v1.0.0
```

En GitHub, abre **Releases → Draft a new release**, selecciona `v1.0.0`, escribe las notas y publica.

## 10. Criterios de finalización

- [ ] Repositorio creado con README y .gitignore.
- [ ] Aplicación ejecutable.
- [ ] Pruebas automatizadas.
- [ ] Issue con criterios de aceptación.
- [ ] Rama de funcionalidad.
- [ ] Pull Request revisado y fusionado.
- [ ] Workflow verde en Actions.
- [ ] Etiqueta y Release publicadas.
- [ ] README actualizado con instalación y uso.

## 11. Retos opcionales

- Guardar tareas en JSON.
- Añadir prioridades y fechas.
- Crear una interfaz web.
- Añadir análisis estático con Ruff.
- Generar cobertura de pruebas.
- Publicar un paquete.
- Pedir a Copilot que proponga una mejora y revisar sus cambios como los de cualquier colaborador.

**Regla de oro:** no consideres terminado un cambio porque el agente o el compilador diga que ha terminado. Ejecuta las pruebas, inspecciona el diff y verifica el resultado real.
