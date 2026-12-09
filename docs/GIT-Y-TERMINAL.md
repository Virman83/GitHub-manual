# Git y terminal: referencia técnica

## 1. Instalación y configuración

Descarga Git desde [git-scm.com](https://git-scm.com/downloads). Comprueba:

~~~bash
git --version
~~~

Configura identidad de autor (no es una contraseña):

~~~bash
git config --global user.name "Nombre Apellido"
git config --global user.email "correo-verificado@example.com"
git config --global init.defaultBranch main
~~~

Consulta la configuración:

~~~bash
git config --list --show-origin
~~~

## 2. Ciclo básico

~~~bash
git clone https://github.com/USUARIO/REPO.git
cd REPO
git status
# editar archivos
git diff
git add archivo.txt
git diff --cached
git commit -m "docs: actualizar instrucciones"
git push
~~~

Antes de empezar otra tarea:

~~~bash
git switch main
git pull --ff-only
~~~

## 3. Comandos y significado

| Comando | Función / precaución |
|---|---|
| git init | Inicializa un repositorio local. |
| git clone URL | Copia repositorio e historial. |
| git status | Muestra rama y cambios. |
| git add archivo | Prepara cambios concretos. |
| git add -p | Prepara fragmentos interactivos. |
| git diff | Cambios no preparados. |
| git diff --cached | Cambios preparados para commit. |
| git commit | Crea una instantánea. |
| git log --oneline --graph --all | Visualiza el historial. |
| git fetch --all --prune | Actualiza referencias remotas y limpia referencias obsoletas. |
| git pull --ff-only | Integra solo si puede avanzar sin merge. |
| git push | Envía commits. |
| git switch -c nombre | Crea y cambia de rama. |
| git switch main | Cambia de rama. |
| git merge rama | Integra otra rama. |
| git rebase main | Reaplica commits sobre main. Evitar en historial compartido. |
| git stash push -m "mensaje" | Guarda cambios temporalmente. |
| git stash pop | Recupera y elimina el stash aplicado. |
| git restore archivo | Descarta cambios locales no preparados de ese archivo. ¡Puede perder trabajo! |
| git restore --staged archivo | Quita el archivo del staging sin borrar su contenido. |
| git revert HASH | Crea un commit que invierte otro. Adecuado para historia compartida. |
| git reset --hard HASH | Mueve HEAD y descarta cambios. Operación destructiva. |
| git tag -a v1.0.0 -m "..." | Crea etiqueta anotada. |
| git remote -v | Muestra remotos. |

## 4. Ramas con un flujo completo

~~~bash
git switch main
git pull --ff-only
git switch -c feature/login
# realizar cambios
git add src/
git commit -m "feat: añadir autenticación"
git push -u origin feature/login
~~~

Abre el PR en GitHub. Tras fusionarlo:

~~~bash
git switch main
git pull --ff-only
git branch -d feature/login
git fetch --prune
~~~

La eliminación local de la rama solo es segura después de comprobar que se ha fusionado.

## 5. Resolver conflictos

1. Ejecuta el merge o rebase que ha detectado el conflicto.
2. Consulta git status.
3. Abre cada archivo marcado como conflictivo.
4. Busca los marcadores <<<<<<<, ======= y >>>>>>>.
5. Decide qué contenido conservar; no aceptes automáticamente una versión sin entenderla.
6. Elimina los marcadores y guarda.
7. Ejecuta pruebas.
8. Marca como resuelto con git add archivo.
9. Completa la operación:
   - merge: git commit si Git no creó automáticamente el commit;
   - rebase: git rebase --continue.
10. Para cancelar: git merge --abort o git rebase --abort.

No todos los conflictos son textuales: escenas, imágenes y archivos binarios pueden necesitar una decisión manual.

## 6. Rebase frente a merge

- **Merge:** conserva la topología de ramas y puede crear un commit de merge.
- **Rebase:** vuelve a aplicar commits sobre una nueva base y cambia sus identificadores.
- No reescribas commits que otros ya han descargado sin coordinarlo.
- Para revertir cambios ya publicados, prefiere git revert.

## 7. Stash

~~~bash
git stash push -u -m "trabajo temporal"
git stash list
git stash show -p stash@{0}
git stash pop
~~~

La opción -u incluye archivos no rastreados. Stash no es una copia de seguridad permanente.

## 8. Remotos y upstream

~~~bash
git remote -v
git remote add upstream https://github.com/ORIGINAL/REPO.git
git fetch upstream
git switch main
git merge upstream/main
~~~

Se utiliza a menudo en flujos basados en fork. Comprueba que upstream apunta al repositorio original correcto.

## 9. SSH y HTTPS

### SSH

1. Genera una clave Ed25519: ssh-keygen -t ed25519 -C "correo@example.com".
2. Protege la clave privada con una frase de paso.
3. Añade el contenido de la clave pública .pub en GitHub → Settings → SSH and GPG keys.
4. Prueba: ssh -T git@github.com.
5. Cambia la URL remota si procede: git remote set-url origin git@github.com:USUARIO/REPO.git.

Nunca subas la clave privada. Solo se registra en GitHub la clave pública.

### HTTPS

Usa Git Credential Manager, GitHub CLI o un token fine-grained con permisos mínimos. No incrustes el token en la URL ni lo guardes en scripts.

## 10. Git LFS

~~~bash
git lfs install
git lfs track "*.psd"
git lfs track "*.fbx"
git add .gitattributes
git add recurso.fbx
git commit -m "assets: añadir modelo"
git push
~~~

Comprueba cuotas, límites, compatibilidad del equipo y política de almacenamiento antes de adoptarlo.

## 11. Diagnóstico

~~~bash
git status
git remote -v
git branch -vv
git log --oneline --graph --decorate --all -20
git diff
git diff --cached
git fsck --full
~~~

No ejecutes comandos destructivos para “probar” una solución. Primero crea una copia o una rama de respaldo.
