# Manual técnico de GitHub

**Guía de referencia en español · Principiante, intermedio y experto**  
Edición 2.0 · Diciembre de 2026.

Manual práctico para aprender GitHub desde cero, colaborar en proyectos y administrar repositorios profesionales. Incluye procedimientos reproducibles, comandos, ejemplos completos, diagramas anotados, automatización, seguridad y administración de equipos.

## Índice general

### Fundamentos y uso diario
1. [Manual técnico completo: 18 capítulos](docs/MANUAL-TECNICO.md)
2. [Procedimientos paso a paso](docs/PROCEDIMIENTOS.md)
3. [Git y terminal](docs/GIT-Y-TERMINAL.md)
4. [Colaboración: Issues, Projects y Pull Requests](docs/COLABORACION.md)
5. [GitHub Actions y CI/CD](docs/AUTOMATIZACION.md)
6. [Seguridad y administración](docs/SEGURIDAD-ADMINISTRACION.md)
7. [Proyectos Unity y Python](docs/UNITY-Y-PYTHON.md)
8. [Resolución de problemas](docs/RESOLUCION-PROBLEMAS.md)
9. [Ejercicios](docs/EJERCICIOS.md)

### Ampliaciones de la edición 2.0
10. [Proyecto práctico completo, desde cero hasta Release](docs/PROYECTO-PRACTICO.md)
11. [GitHub Copilot y agentes de programación](docs/COPILOT-Y-AGENTES.md)
12. [Administración de repositorios grandes y equipos](docs/ADMINISTRACION-ESCALA.md)
13. [Capturas, diagramas y procedimientos visuales anotados](docs/CAPTURAS-ANOTADAS.md)
14. [Glosario y fuentes](docs/GLOSARIO-Y-FUENTES.md)

## Manual en PDF

El repositorio incorpora un workflow que genera automáticamente un PDF A4 con índice y numeración de secciones cada vez que se actualiza la documentación.

Para descargarlo:
1. Abre la pestaña **Actions** del repositorio.
2. Selecciona **Generar PDF del manual**.
3. Abre la ejecución más reciente que haya terminado correctamente.
4. En **Artifacts**, descarga `manual-tecnico-github-es`.
5. Descomprime el ZIP para obtener `Manual-tecnico-GitHub-es.pdf`.

Los artefactos se conservan durante 90 días. El archivo Markdown es la fuente editable y permanente; el PDF se reconstruye desde ella.

## Itinerarios recomendados

| Nivel | Lectura recomendada |
|---|---|
| Principiante | Manual técnico, procedimientos y proyecto práctico. |
| Intermedio | Git y terminal, colaboración, ejercicios y Actions. |
| Avanzado | Seguridad, Copilot, agentes y administración a escala. |
| Administrador | Administración de equipos, reglas, CI, auditoría y continuidad. |

## Capturas y diagramas

Las capturas de interfaz se enlazan desde la documentación oficial de GitHub y pueden cambiar. Los diagramas SVG anotados del repositorio son esquemas didácticos propios, en español, no capturas literales de una cuenta real. La interfaz puede variar por idioma, plan y permisos.

## Seguridad

Practica en un repositorio de pruebas. No experimentes con `reset --hard`, `push --force`, borrado de ramas ni reescritura del historial en producción sin copia de seguridad. Nunca publiques tokens, contraseñas, claves privadas ni archivos `.env`. Revisa siempre los cambios propuestos por herramientas de IA antes de fusionarlos.

## Licencia y atribución

Texto y diagramas originales del manual: CC BY 4.0, salvo indicación distinta. Las capturas enlazadas pertenecen a GitHub Docs; consulta sus condiciones para reutilización.  
Repositorio: https://github.com/Virman83/GitHub-manual
