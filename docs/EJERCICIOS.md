# Ejercicios prácticos y proyecto final

Realiza los ejercicios en un repositorio de pruebas. Cada ejercicio incluye un objetivo y un criterio de finalización.

## Nivel 1: principiante

### Ejercicio 1. Cuenta y perfil
- Crear una cuenta.
- Confirmar el correo.
- Activar 2FA y guardar recuperación.
- Completar una descripción de perfil no sensible.

**Terminado cuando:** puedes iniciar sesión y recuperar el acceso con el método alternativo.

### Ejercicio 2. Repositorio web
- Crear curso-github.
- Añadir README.
- Crear carpeta docs.
- Añadir manual.md.
- Editar el README y registrar el commit.

**Terminado cuando:** la página muestra los archivos y el historial contiene ambos commits.

### Ejercicio 3. Inspección
- Abrir un repositorio público conocido.
- Identificar rama predeterminada.
- Leer README y licencia.
- Consultar commits, Issues y Releases.

**Terminado cuando:** puedes explicar el propósito, la licencia y la actividad del repositorio.

## Nivel 2: intermedio

### Ejercicio 4. Git local
- Instalar Git.
- Clonar el repositorio de práctica.
- Crear archivo notas.txt.
- Preparar, revisar y confirmar cambios.
- Hacer push.

**Terminado cuando:** el archivo aparece en GitHub y puedes localizar el commit.

### Ejercicio 5. Rama y Pull Request
- Crear feature/ejercicio.
- Modificar README.
- Hacer push.
- Crear PR hacia main.
- Revisar diff y fusionar.

**Terminado cuando:** main contiene el cambio y el PR aparece como merged.

### Ejercicio 6. Issue y Project
- Crear Issue con pasos de reproducción.
- Añadir labels.
- Crear un Project de tipo Board.
- Añadir el Issue y moverlo por estados.

**Terminado cuando:** el tablero muestra el estado actualizado.

## Nivel 3: avanzado

### Ejercicio 7. Conflicto
- Crear dos ramas desde main.
- Cambiar las mismas líneas en cada rama.
- Fusionar una y después intentar fusionar la otra.
- Resolver el conflicto y ejecutar una comprobación.

**Terminado cuando:** el historial muestra la integración y el archivo no contiene marcadores.

### Ejercicio 8. Automatización
- Crear un workflow de pruebas.
- Ejecutarlo con push y pull_request.
- Introducir temporalmente una prueba fallida.
- Verificar que Actions marca el job como fallido.
- Corregirla y comprobar el estado verde.

**Terminado cuando:** el PR muestra checks y su resultado es reproducible.

### Ejercicio 9. Seguridad
- Crear .gitignore.
- Añadir .env.example con valores ficticios.
- Comprobar que .env real no aparece en git status.
- Revisar permisos del repositorio.
- Activar alertas disponibles.

**Terminado cuando:** no hay credenciales en el repositorio y los permisos están documentados.

### Ejercicio 10. Release
- Crear tag v1.0.0.
- Escribir notas de versión.
- Publicar un Release de prueba.
- Descargar el artefacto y verificarlo.

**Terminado cuando:** el Release identifica el tag y las instrucciones de instalación.

## Proyecto final: aplicación de ejemplo

Construye un pequeño proyecto Python o una aplicación de consola y gestiona su ciclo de vida:

1. Crear repositorio y README.
2. Definir estructura y .gitignore.
3. Crear Issue de funcionalidad.
4. Crear rama feature.
5. Implementar código y pruebas.
6. Crear Pull Request.
7. Ejecutar Actions.
8. Revisar y fusionar.
9. Crear tag y Release.
10. Documentar instalación y recuperación.

### Criterios de evaluación

| Área | Evidencia |
|---|---|
| Organización | README, carpetas y .gitignore adecuados. |
| Git | Commits pequeños y descriptivos. |
| Ramas | Trabajo aislado de main. |
| Colaboración | Issue y Pull Request claros. |
| Calidad | Pruebas automáticas satisfactorias. |
| Seguridad | Sin secretos ni permisos excesivos. |
| Entrega | Release y notas de versión. |
| Documentación | Instalación y uso reproducibles. |
