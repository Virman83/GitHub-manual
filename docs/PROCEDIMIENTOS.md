# Procedimientos prácticos paso a paso

Realiza los primeros ejercicios en un repositorio de pruebas.

## P1. Crear un repositorio

1. Inicia sesión en GitHub.
2. Pulsa **+ → New repository**.
3. Escribe curso-github-practico.
4. Añade una descripción.
5. Selecciona Public o Private.
6. Marca **Add a README file**.
7. Pulsa **Create repository**.
8. Comprueba que aparece README.md.

**Resultado esperado:** una página de repositorio con README y un primer commit.

![Formulario de creación: nombre del repositorio](https://docs.github.com/assets/cb-89988/images/help/repository/create-repository-name.png)

## P2. Editar README y registrar el cambio

1. Abre README.md.
2. Pulsa el lápiz.
3. Añade una sección Objetivo.
4. Pulsa **Preview** y revisa el resultado.
5. Pulsa **Commit changes**.
6. Escribe docs: ampliar objetivo del curso.
7. Para un ejercicio individual puedes guardar en main; en un flujo colaborativo crea una rama.
8. Confirma y abre el historial para verificar el commit.

![Abrir README](https://docs.github.com/assets/cb-21025/images/help/repository/create-commit-open-readme.png)

## P3. Clonar un repositorio en Windows

Requisitos: Git instalado y acceso al repositorio.

1. Abre la página del repositorio.
2. Pulsa **Code**.
3. En **HTTPS**, copia la URL.
4. Abre PowerShell o Git Bash.
5. Sitúate en la carpeta donde guardarás el proyecto.
6. Ejecuta:

~~~bash
git clone https://github.com/USUARIO/curso-github-practico.git
cd curso-github-practico
git status
~~~

7. Comprueba que el estado indica que el árbol de trabajo está limpio.

![Menú Code con la URL HTTPS para clonar](https://docs.github.com/assets/cb-60499/images/help/repository/https-url-clone-cli.png)

## P4. Hacer un cambio local y subirlo

~~~bash
echo "Mi primer cambio desde Git local" > notas.txt
git status
git add notas.txt
git diff --cached
git commit -m "docs: añadir notas de aprendizaje"
git push
~~~

Si Git solicita autenticación, usa Git Credential Manager, GitHub CLI o SSH. No pegues una contraseña de cuenta como si fuera un token.

**Resultado esperado:** notas.txt aparece en el repositorio y el historial muestra el commit.

## P5. Crear una rama de funcionalidad

~~~bash
git switch main
git pull --ff-only
git switch -c feature/primer-ejercicio
echo "Contenido del ejercicio" > ejercicio.txt
git add ejercicio.txt
git commit -m "feat: añadir primer ejercicio"
git push -u origin feature/primer-ejercicio
~~~

La opción -c crea y cambia a la rama; -u establece la rama remota de seguimiento para futuros push/pull.

![Selector de ramas](https://docs.github.com/assets/cb-29825/images/help/pull_requests/branch-dropdown.png)

## P6. Crear y revisar un Pull Request

1. Después del push, abre el repositorio.
2. Pulsa **Compare & pull request** si aparece; si no, abre **Pull requests → New pull request**.
3. En **base**, selecciona main.
4. En **compare**, selecciona feature/primer-ejercicio.
5. Comprueba que el diff solo contiene los cambios esperados.
6. Escribe un título y una descripción con objetivo, cambios y pruebas.
7. Si aún no está listo, crea un PR como borrador.
8. Solicita revisión cuando corresponda.
9. Tras aprobar y pasar las comprobaciones, pulsa **Merge pull request**.
10. Confirma la fusión y elimina la rama si ya no se necesita.

![Aviso Compare & pull request](https://docs.github.com/assets/cb-34097/images/help/pull_requests/pull-request-compare-pull-request.png)

### Plantilla de descripción de PR

~~~markdown
## Objetivo
¿Qué problema resuelve?

## Cambios
- Cambio A
- Cambio B

## Pruebas
- [ ] Prueba manual
- [ ] Pruebas automatizadas

## Riesgos / compatibilidad
Indicar efectos y migraciones necesarias.
~~~

## P7. Crear un Issue útil

1. Abre **Issues → New issue**.
2. Selecciona una plantilla o una incidencia en blanco.
3. Escribe un título concreto: [BUG] El menú no se cierra al pulsar Escape.
4. Describe los pasos para reproducir.
5. Indica el resultado actual y el esperado.
6. Añade capturas, logs o versión afectada, sin incluir secretos.
7. Asigna etiqueta y responsable si procede.
8. Pulsa **Submit new issue**.

![Pestaña Issues](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

### Plantilla de bug

~~~markdown
## Entorno
Sistema operativo, versión y configuración.

## Pasos para reproducir
1.
2.
3.

## Resultado actual

## Resultado esperado

## Evidencias
Logs o capturas sin información sensible.

## Frecuencia
Siempre / A veces / Una vez.
~~~

## P8. Descargar un ZIP y entender sus límites

1. Abre **Code**.
2. Selecciona **Download ZIP**.
3. Descomprime el archivo.

El ZIP contiene el estado de los archivos de una revisión, pero no el historial Git ni la configuración de remotos. Para desarrollar y sincronizar, clona el repositorio.

## P9. Crear un Release

1. Asegúrate de que la rama de publicación está probada.
2. Crea una etiqueta anotada, por ejemplo v1.0.0.
3. Sube la etiqueta:

~~~bash
git tag -a v1.0.0 -m "Primera versión estable"
git push origin v1.0.0
~~~

4. Abre **Releases → Draft a new release**.
5. Selecciona la etiqueta.
6. Escribe título y notas.
7. Adjunta binarios solo si son necesarios y seguros.
8. Marca prerelease si no es estable.
9. Publica.

![Enlace Releases](https://docs.github.com/assets/cb-90524/images/help/releases/release-link.png)

## P10. Diagnóstico antes de pedir ayuda

~~~bash
git --version
git status --short --branch
git remote -v
git branch -vv
git log -5 --oneline --decorate
~~~

Incluye el mensaje de error exacto, el comando ejecutado, el sistema operativo y qué esperabas que ocurriera. No compartas tokens, claves privadas ni archivos .env.
