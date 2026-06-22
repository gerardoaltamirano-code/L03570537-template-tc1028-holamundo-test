# HOLA MUNDO!

## Descripción

En esta actividad aprenderás a utilizar **GitHub Codespaces** como entorno de desarrollo en la nube. Además, ejecutarás tu primer programa en Python para familiarizarte con el flujo básico de trabajo: abrir un repositorio, editar archivos y ejecutar código desde la terminal.

---

## Objetivo

Al finalizar esta actividad, el estudiante será capaz de:

* Acceder a un entorno de desarrollo mediante GitHub Codespaces.
* Identificar los elementos principales de la interfaz.
* Ejecutar programas en Python utilizando la terminal integrada.
* Verificar correctamente la salida de un programa básico.

---

## Cómo abrir el Codespace

1. Ingresa al repositorio proporcionado por el profesor.
2. Haz clic en **Use this template** → **Create a new repository**.
2. Haz clic en el botón **Code**.
3. Selecciona la pestaña **Codespaces**.
4. Haz clic en **Create codespace on main**.
5. Espera a que el entorno termine de configurarse.

---

## Explorar el entorno

1. Identificar:
* Explorador de archivos.
* Editor de código.
* Terminal integrada.

2. Verificar versión de python

```bash
python --version
```

---

## Crear archivos

1. Localiza el archivo llamado:

```text
README.md
```

2. Agrega el siguiente contenido:

```markdown
# Mi primer proyecto en GitHub Codespaces

Hola, soy [Tu Nombre].

Este es mi primer repositorio utilizando GitHub Codespaces y Python.
```

3. Verifica que el archivo aparezca en el explorador de archivos.

* **EJERCICIO:** Crea un archivo "main.py" con el siguiente texto.

```text
print("¡Hola, Codespaces!")
```

---

## Cómo ejecutar tu programa

1. En la terminal de comandos, ejecuta el programa utilizando el siguiente comando:

```bash
python main.py
```

2. Verifica que aparezca una salida similar a:

```text
Hola Mundo
```

3. Modifica el programa para que muestre tu nombre.

Ejemplo:

```python
print("Hola, soy Juan Pérez")
```

4. Guarda los cambios y ejecuta nuevamente:

```bash
python main.py
```

5. Verifica que la salida corresponda al nuevo mensaje.

---

## Guardar cambios en GitHub

1. Abre el panel de **Source Control** (ícono de rama en la barra lateral izquierda).

2. Verifica que el archivo `main.py` aparezca en la lista de cambios.

3. En el cuadro de mensaje escribe:

```text
cambios
```

4. Haz clic en **Commit**.

5. Si GitHub solicita confirmación, acepta guardar los cambios en el repositorio.

6. Sincroniza los cambios con GitHub presionando **Sync Changes** o **Push**.

7. Verifica en GitHub que tu archivo actualizado aparece en el repositorio.

---

## Entregable

Sube a Canvas el link a tu repositorio y una captura de pantalla donde se observe:
* El archivo abierto en GitHub Codespaces.
* La terminal ejecutando el programa.
* La salida personalizada con tu nombre.

---

## Resultado esperado

Al finalizar la actividad deberás ser capaz de ejecutar correctamente un programa en Python dentro de GitHub Codespaces y comprender el flujo básico de desarrollo en un entorno basado en la nube.
