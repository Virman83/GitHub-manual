# Administración de repositorios grandes y equipos

## 1. Diseñar la estructura de repositorios

No existe una estructura universal. Elige entre monorepositorio y varios repositorios según dependencias, permisos, ciclo de publicación y propiedad del código.

### Monorepositorio

Conviene cuando varios componentes cambian juntos, comparten herramientas y necesitan pruebas integradas.

Ventajas: cambios coordinados, herramientas comunes y una sola revisión de compatibilidad. Riesgos: CI más compleja, permisos menos granulares y crecimiento del repositorio.

### Varios repositorios

Conviene cuando los componentes tienen equipos, permisos, ciclos de versión o despliegues independientes.

Ventajas: límites claros y automatizaciones específicas. Riesgos: coordinación entre versiones, duplicación de configuración y cambios transversales más complejos.

Antes de dividir un repositorio, define cómo se versionarán APIs, paquetes, documentación y dependencias.

## 2. Convenciones de ramas

Una estrategia sencilla para muchos proyectos:

- `main`: rama estable.
- `feature/...`: funcionalidad.
- `fix/...`: corrección.
- `hotfix/...`: corrección urgente.
- `release/...`: preparación de versión, si el producto lo necesita.

Evita mantener ramas de larga duración sin motivo. Sincroniza con frecuencia y elimina ramas fusionadas.

## 3. Proteger la rama principal

En **Settings → Rules → Rulesets** (la ruta puede variar):

1. Crea un ruleset dirigido a `main`.
2. Empieza en modo de evaluación si necesitas observar el impacto.
3. Exige Pull Request antes de integrar.
4. Exige las aprobaciones apropiadas.
5. Exige verificaciones de CI con nombres de job estables.
6. Exige resolver conversaciones de revisión.
7. Bloquea force push y borrado.
8. Configura excepciones de bypass mínimas y documentadas.
9. Comprueba el ruleset con un Pull Request de prueba.

Las rulesets pueden acumularse con otras reglas aplicables; la regla más restrictiva puede prevalecer. Consulta las funciones disponibles para tu plan.

Fuentes:
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches

## 4. CODEOWNERS

CODEOWNERS asigna responsables de revisión a rutas. Ubicación recomendada: `.github/CODEOWNERS`.

Ejemplo ficticio:

```text
# Equipo responsable de documentación
/docs/ @ejemplo/documentacion

# Equipo de compilación y despliegue
/.github/workflows/ @ejemplo/plataforma

# Código de autenticación
/src/auth/ @ejemplo/seguridad

# Revisar el propio archivo de propietarios
/.github/CODEOWNERS @ejemplo/administradores
```

Sustituye los equipos ficticios por equipos reales. Comprueba que existen y que tienen acceso. Activa la exigencia de revisión de Code Owners en el ruleset o protección correspondiente.

Fuente: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners

## 5. Permisos y equipos

Aplica mínimo privilegio:

- Read: consulta.
- Triage: gestión de Issues y PR sin escritura de código.
- Write: contribución.
- Maintain: mantenimiento sin todos los privilegios administrativos.
- Admin: configuración y control total.

Buenas prácticas:

1. Concede acceso mediante equipos cuando sea posible.
2. Evita permisos individuales difíciles de auditar.
3. Revisa miembros, equipos y aplicaciones periódicamente.
4. Retira acceso cuando deja de ser necesario.
5. Mantén al menos dos administradores responsables en proyectos críticos.
6. Documenta quién puede crear releases y modificar workflows.

## 6. Plantillas y estándares

Estructura sugerida:

```text
.github/
├── CODEOWNERS
├── copilot-instructions.md
├── ISSUE_TEMPLATE/
│   ├── bug_report.md
│   └── feature_request.md
├── PULL_REQUEST_TEMPLATE.md
└── workflows/
    ├── tests.yml
    └── security.yml
```

Una plantilla de Pull Request debe solicitar propósito, Issue asociado, pruebas, riesgos, capturas si aplica y lista de comprobación.

## 7. CI escalable

- Divide jobs por lenguaje o componente.
- Ejecuta pruebas rápidas en cada PR.
- Ejecuta pruebas integrales en cambios relevantes o según política.
- Usa caché solo cuando sea seguro y aporte beneficio.
- Cancela ejecuciones obsoletas de la misma rama cuando proceda.
- Define permisos mínimos por workflow y job.
- Separa CI de despliegue.
- Protege entornos de producción con aprobaciones y secretos específicos.
- Evita depender de nombres de checks duplicados.

Ejemplo de concurrencia:

```yaml
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

No uses cancelación automática en workflows de publicación o despliegue si puede interrumpir una operación crítica.

## 8. Dependencias y cadena de suministro

- Activa Dependabot alerts y actualizaciones cuando estén disponibles.
- Revisa los cambios de versión antes de fusionar.
- Fija versiones de acciones de terceros según la política de seguridad.
- Revisa permisos de GITHUB_TOKEN.
- Usa escaneo de secretos y análisis de código cuando el plan y lenguaje lo permitan.
- Genera SBOM cuando el proceso de distribución lo requiera.
- No ejecutes dependencias no confiables con credenciales privilegiadas.

## 9. Repositorios grandes y binarios

- Mantén fuera del repositorio archivos temporales, builds, cachés y dependencias descargables.
- Usa Git LFS para binarios versionables que lo justifiquen.
- No uses Git LFS como sustituto de un sistema de copias de seguridad.
- Evalúa separar activos grandes que cambian poco del código fuente.
- Documenta cómo obtener recursos externos.
- Vigila tamaño, tiempo de clonación y rendimiento de CI.
- Evita subir ejecutables generados si pueden reconstruirse de forma fiable.

En Unity, revisa `.gitignore`: normalmente se versionan Assets, Packages, ProjectSettings y los archivos de solución que el equipo necesite; se excluyen Library, Temp, Obj, Builds y cachés. Acordad cómo tratar archivos grandes y metadatos `.meta`.

## 10. Mantenimiento periódico

### Cada semana
- Revisar PR pendientes y ejecuciones fallidas.
- Resolver Issues prioritarios.
- Revisar dependencias urgentes.

### Cada mes
- Revisar colaboradores y aplicaciones.
- Revisar ramas antiguas y releases.
- Revisar alertas de seguridad.
- Verificar copias de seguridad.

### Cada trimestre
- Auditar permisos y reglas.
- Probar recuperación desde una copia.
- Revisar documentación y arquitectura.
- Evaluar tiempos de CI y tamaño del repositorio.

## 11. Respuesta a incidentes

Si se filtra una credencial:

1. Revoca la credencial en el sistema emisor.
2. Sustitúyela y revisa los accesos.
3. Investiga el alcance y la ventana de exposición.
4. Revisa logs y workflows.
5. Elimina el secreto del contenido visible y evalúa limpiar historial.
6. Informa a los responsables y documenta el incidente.

Borrar el texto en un commit posterior no invalida una credencial filtrada.

## 12. Lista de comprobación de administración

- [ ] Propietarios y responsables definidos.
- [ ] Permisos mínimos aplicados.
- [ ] Reglas de `main` activas y probadas.
- [ ] CODEOWNERS válido.
- [ ] Plantillas de Issues y PR.
- [ ] CI con checks claros.
- [ ] Dependencias y secretos supervisados.
- [ ] Releases reproducibles.
- [ ] Copias de seguridad independientes.
- [ ] Procedimiento de recuperación probado.
- [ ] Auditoría periódica programada.
