
# 03-GIT
En la presentación llamada `03-Git.pdf` se ve el siguiente contenido
## Preséntate ante Git

GIT firma cada versión (commit) con tu nombre y correo electrónico. Este proceso se configura una sola vez en tu computadora.

## Configuración inicial

Ejecuta los siguientes comandos en tu terminal para registrar tu identidad:

```bash
# Configurar tu nombre de usuario
git config --global user.name "Ana Pérez"
# Configurar tu correo electrónico
git config --global user.email "ana@correo.com"
```

--- 
## 1. `git init` — Crear el repositorio

Convierte una carpeta común en un repositorio de Git. Este comando se ejecuta **una sola vez por proyecto**.

```bash
# Crear la carpeta del proyecto y entrar en ella
mkdir mi-proyecto
cd mi-proyecto

# Inicializar el repositorio
git init
```
## 2. `git status` — Ver el estado 

```bash
# Crear un archivo de prueba
echo 'Hola' > notas.txt

# Revisar el estado del repositorio
git status
```
## 3. Conectar con un repositorio remoto y subir cambios (`git remote` y `git push`)

Para respaldar tu proyecto en la nube (como [[GitHub]]) y compartirlo, debes vincular tu repositorio local con uno remoto y luego subir tus commits.

### Paso 1: Vincular el repositorio remoto

Usa `git remote add <nombre-remoto> <url>` para registrar la dirección del repositorio en la nube (por convención se suele llamar `origin`, aunque puede tener el nombre de tu proyecto):

```bash
git remote add resumen-dataengineer [https://github.com/lafavorita-jh/resumen-dataengineer](https://github.com/lafavorita-jh/resumen-dataengineer)
```

## 4. `git commit -am` — Guardar cambios modificados con mensaje

Guarda en el historial del repositorio una nueva versión (*commit*) incluyendo automáticamente los cambios en archivos ya rastreados y adjuntando un mensaje descriptivo.

```bash
# Subir cambios cuando la rama ya tiene upstream configurado
git push

# Primera subida vinculando rama local y remota
git push -u <nombre-remoto> <rama>
```bash
git commit -am "Descripción clara del cambio"
```
 Archivos nuevos (_Untracked_) La bandera `-a` **no** agrega archivos nuevos que nunca se han rastreado. Si creaste un archivo nuevo, primero debes ejecutar `git add nombre-archivo` (o `git add .`).

## 5. `git push` — Subir los cambios locales a la nube

---

## Adicionales de `03-Git.pdf`

### `git log` — Ver la historia

Muestra la cronología de *commits* del proyecto, indicando quién hizo cada cambio, cuándo, con qué mensaje y con qué identificador único.

```bash
git log
````

### `git diff` — ¿Qué cambió exactamente?

Muestra línea por línea las diferencias entre versiones o estados de los archivos (habitualmente resaltando en verde lo que se agregó y en rojo lo que se quitó).

Bash
```
git diff
```
### `.gitignore` — Lo que Git debe ignorar

Es un archivo especial dentro del repositorio donde listas los archivos o carpetas que **no quieres versionar** (por ejemplo, contraseñas, archivos temporales o variables sensibles como `secretos.env`).
Plaintext

```
# Ejemplo de contenido en .gitignore
secretos.env
*.tmp
```
### Deshacer cambios según la zona en la que estén

El comando adecuado depende de en qué etapa o zona de trabajo se encuentre el cambio que deseas revertir:

|**Escenario**|**Situación del cambio**|**Comando**|
|---|---|---|
|**1. Edité y me arrepentí**|El cambio está sin preparar, en el directorio de trabajo.|`git restore archivo`|
|**2. Hice `add` de más**|El cambio ya está preparado en el área de _staging_ y quieres sacarlo de ahí.|`git restore --staged archivo`|
|**3. El último _commit_ quedó mal**|El cambio ya se guardó en el historial y quieres rehacerlo o deshacerlo.|`git reset`|

- **`git restore` — Descartar cambios:** Sirve para borrar cambios sin guardar en el directorio de trabajo o para sacar archivos del área de preparación (_staging_).
    
- **`git reset` — Deshacer _commits_:** Mueve el historial hacia atrás; la clave al usarlo es definir qué ocurre con tus cambios en el directorio/área de trabajo.
    
### Ramas (_branches_) y `merge`
Permiten probar ideas o desarrollar funcionalidades en paralelo sin romper lo que ya funciona en la rama principal. Es una de las principales fortalezas de [[Git]].

¡Buen avance! Aquí tienes estructurados en Markdown estos comandos con `uv` para configurar tu entorno de trabajo de **Data Engineering / Pandas**, listos para copiar y pegar en **Obsidian**:


---

# Configurar entorno de trabajo con `uv`

Para inicializar un proyecto y gestionar sus dependencias y entorno virtual de forma rápida, puedes usar `uv`:

```bash
# 1. Crear el proyecto sin empaquetarlo como librería usando Python 3.14
uv init --no-package fundamentos-pandas --python 3.14

# 2. Entrar a la carpeta del proyecto
cd fundamentos-pandas/

# 3. Instalar ipykernel (para notebooks/kernels) y pandas en el entorno del proyecto
uv add ipykernel pandas

```

### ¿Qué hace cada comando?

* **`uv init --no-package fundamentos-pandas --python 3.14`**: Crea la estructura inicial del proyecto en la carpeta `fundamentos-pandas` configurando **Python 3.14**, sin tratar el proyecto como un paquete instalable (`--no-package`), ideal para scripts, análisis o cuadernos de trabajo.
* **`cd fundamentos-pandas/`**: Cambia tu directorio actual dentro de la terminal hacia la nueva carpeta del proyecto.
* **`uv add ipykernel pandas`**: Instala `ipykernel` y `pandas` en el entorno del proyecto y registra las dependencias en la configuración de `uv`.

> [!TIP] Uso con notebooks
> Instalar `ipykernel` permite que el entorno de este proyecto pueda seleccionarse como *kernel* al trabajar con notebooks interactivos.


---
> [!NOTE] Ejercicios resueltos
> Puedes revisar ejercicios resueltos en los siguientes repositorios de [[GitHub]]:
> * https://github.com/marcell-llerena/dataengineer-g1
> * https://github.com/lafavorita-jh/dataengineer-g1


