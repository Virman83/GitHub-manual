# Seguridad y administración profesional

## 1. Modelo de seguridad

La seguridad de GitHub combina seguridad de la cuenta, permisos del repositorio, protección del historial, gestión de secretos, dependencias y automatizaciones. Ninguna función aislada garantiza que el proyecto sea seguro.

![Navegación del repositorio con Security y Settings](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

## 2. Revisar acceso y visibilidad

1. Abre el repositorio.
2. Entra en **Settings**.
3. Revisa **General** y la sección de acceso.
4. Comprueba si el repositorio es público o privado.
5. Revisa **Collaborators and teams** o la sección equivalente.
6. Retira accesos que ya no sean necesarios.
7. Comprueba los permisos heredados de equipos y organizaciones.

Otorga el menor permiso necesario. Read permite consultar; Write modificar; Maintain administrar parte del repositorio; Admin controla la configuración y el acceso.

## 3. Proteger la rama principal

1. Abre **Settings**.
2. Busca **Branches** o **Rules**.
3. Crea una regla o ruleset para main.
4. Exige Pull Requests para incorporar cambios.
5. Exige una o más aprobaciones según el riesgo.
6. Exige los checks de CI que deban pasar.
7. Impide force push y borrado si la política lo requiere.
8. Guarda y verifica la regla con un PR de prueba.

La disponibilidad exacta depende del plan, del tipo de repositorio y de las políticas de organización. No des por hecho que la protección está activa: revisa la configuración efectiva.

Fuente: [Administrar ramas protegidas](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches).

## 4. Evitar secretos en el repositorio

Ejemplo de .gitignore:

~~~gitignore
.env
.env.*
!.env.example
*.pem
*.key
secrets/
credentials.json
~~~

Archivo de ejemplo seguro:

~~~env
API_KEY=REEMPLAZAR_LOCALMENTE
TELEGRAM_TOKEN=REEMPLAZAR_LOCALMENTE
~~~

El archivo .env real debe permanecer fuera del control de versiones. El ejemplo no debe contener credenciales válidas.

## 5. Qué hacer ante una filtración

1. Revoca inmediatamente la credencial en el servicio que la emitió.
2. Genera una nueva y actualiza el sistema que la utiliza.
3. Revisa logs, accesos y operaciones desde la hora de exposición.
4. Elimina el secreto de la versión actual del repositorio.
5. Evalúa limpiar el historial con un procedimiento coordinado.
6. Notifica a responsables y colaboradores.
7. Considera comprometido el secreto aunque borres el archivo en un commit posterior.

La eliminación de una línea no la borra de commits anteriores, forks, clones, cachés ni copias de seguridad.

## 6. GitHub Secrets y GITHUB_TOKEN

- Guarda credenciales en Secrets, no en archivos del repositorio.
- Limita los permisos del GITHUB_TOKEN mediante la clave permissions.
- No imprimas secretos ni los copies a artefactos.
- No expongas secretos a workflows que ejecutan código no confiable.
- Para integraciones, utiliza credenciales específicas y rotación periódica.

## 7. Dependabot y análisis de seguridad

![Pestañas del repositorio](https://docs.github.com/assets/cb-51267/images/help/repository/repo-tabs-issues-global-nav-update.png)

Según disponibilidad:
- Dependency graph: identifica dependencias.
- Dependabot alerts: avisa de dependencias vulnerables.
- Dependabot security updates: propone actualizaciones mediante PR.
- Secret scanning: detecta posibles credenciales expuestas.
- Code scanning: busca patrones de vulnerabilidad en código.

Procedimiento:
1. Abre Settings → Security o Advanced Security.
2. Revisa las funciones disponibles para el repositorio.
3. Activa las que sean pertinentes y estén disponibles.
4. Configura responsables y notificaciones.
5. Revisa las alertas; no las cierres sin entender el riesgo.
6. Actualiza dependencias en ramas y valida con pruebas.

Fuente: [Inicio rápido de seguridad](https://docs.github.com/en/code-security/getting-started/quickstart-for-securing-your-repository).

## 8. CODEOWNERS

Un archivo CODEOWNERS puede solicitar revisiones de responsables para determinadas rutas. Ejemplo:

~~~text
# Equipo responsable de todo el repositorio
* @USUARIO

# Revisión obligatoria de configuración y automatizaciones
/.github/ @USUARIO
/config/ @USUARIO
~~~

Los nombres deben corresponder a usuarios o equipos reales con acceso. CODEOWNERS no sustituye las reglas de protección: configura ambos mecanismos.

## 9. Auditoría y revisión periódica

Lista mensual:
- [ ] Colaboradores y equipos vigentes.
- [ ] Tokens y claves SSH conocidos.
- [ ] Apps e integraciones autorizadas.
- [ ] Alertas Dependabot y Code Scanning.
- [ ] Reglas de rama y checks obligatorios.
- [ ] Secretos y variables de Actions.
- [ ] Workflows modificados recientemente.
- [ ] Releases y artefactos publicados.
- [ ] Copia de seguridad externa comprobada.

## 10. Copias de seguridad y continuidad

GitHub no debe ser la única copia. Mantén una copia independiente del repositorio y de los recursos que no estén en Git. Comprueba periódicamente que puedes restaurarla. Un ZIP no conserva historial; una copia espejo Git tampoco sustituye necesariamente copias de archivos LFS, artefactos externos, secretos ni configuraciones de servicios.
