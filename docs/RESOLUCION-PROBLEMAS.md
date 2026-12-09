# Resolución de problemas frecuentes

## 1. Permission denied

**Causa posible:** cuenta incorrecta, permisos insuficientes o clave SSH no registrada.

Diagnóstico:

~~~bash
git remote -v
ssh -T git@github.com
gh auth status
~~~

Solución: confirma la cuenta autenticada, revisa los permisos del repositorio y configura SSH o HTTPS correctamente. No compartas la clave privada.

## 2. Authentication failed

GitHub no admite la contraseña normal de la cuenta como sustituto de un token para operaciones Git HTTPS.

Solución:
1. Actualiza Git Credential Manager.
2. Ejecuta gh auth login o vuelve a autenticarte en el navegador.
3. Comprueba que el token tenga acceso al repositorio y permisos mínimos.
4. No pegues el token en la URL remota ni en scripts.

## 3. Failed to push some refs

El remoto puede contener commits que tu copia local no tiene.

~~~bash
git fetch origin
git status
git pull --rebase
# Resolver conflictos si aparecen
git push
~~~

No ejecutes pull automáticamente si tienes cambios locales sin guardar. Comprueba primero git status y realiza commit o stash.

## 4. Merge conflict

1. Ejecuta git status.
2. Abre los archivos marcados.
3. Busca los marcadores de conflicto.
4. Decide qué contenido conservar.
5. Elimina los marcadores.
6. Ejecuta las pruebas.
7. git add archivo.
8. Finaliza el merge o rebase.

Para cancelar: git merge --abort o git rebase --abort, según la operación activa.

## 5. He eliminado un archivo por error

Si solo has eliminado/modificado localmente y no quieres conservar ese cambio:

~~~bash
git restore ruta/archivo
~~~

Si estaba preparado:

~~~bash
git restore --staged ruta/archivo
git restore ruta/archivo
~~~

Estos comandos pueden descartar trabajo. Si el archivo ya fue eliminado en un commit, recupera su contenido desde un commit anterior o revierte la eliminación.

## 6. He subido un archivo que no debía

Si contiene un secreto, revoca primero la credencial. Después revisa el historial y coordina la limpieza. Borrar el archivo en un commit posterior no elimina el secreto de commits anteriores, clones o forks.

## 7. Repositorio demasiado grande

![Menú Code de GitHub](https://docs.github.com/assets/cb-13128/images/help/repository/code-button.png)

Revisa archivos binarios grandes, carpetas temporales, recursos duplicados, dependencias descargables y uso de LFS. GitHub advierte sobre archivos grandes y bloquea los superiores al límite documentado. Consulta siempre los límites vigentes:

https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github

No reescribas el historial para reducir el tamaño sin copia de seguridad y coordinación con todos los colaboradores.

## 8. Unity pierde referencias

Comprueba:
- Que los archivos .meta están en Git.
- Que no se han regenerado GUID.
- Que los cambios de escena y prefab se han fusionado correctamente.
- Que los paquetes de Packages/manifest.json y ProjectSettings coinciden.
- Que el proyecto abre con la versión de Unity documentada.

No copies únicamente Assets sin los .meta correspondientes.

## 9. Workflow Actions falla

1. Abre la pestaña Actions.
2. Selecciona la ejecución fallida.
3. Abre el job.
4. Expande el paso rojo.
5. Lee el primer error real, no solo el resumen final.
6. Comprueba versiones, variables, permisos y rutas.
7. Reproduce el comando localmente cuando sea posible.

Nunca publiques logs con secretos. Aunque GitHub enmascare algunos valores, no dependas de ello.

## 10. Informe mínimo para solicitar soporte

Incluye:
- Sistema operativo y versión.
- Versión de Git / GitHub Desktop / Unity / Python.
- Repositorio y rama (si son públicos o tienes permiso para compartirlos).
- Comando exacto ejecutado.
- Mensaje de error completo.
- Pasos para reproducir.
- Resultado esperado y actual.
- Cambios recientes relevantes.

Elimina tokens, contraseñas, claves privadas, rutas personales y datos sensibles antes de compartir logs.
