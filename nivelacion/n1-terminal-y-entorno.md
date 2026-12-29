---
title: N1. Terminal y entorno
parent: Diagnóstica y nivelación
nav_order: 1
---

# Guías de nivelación — Desarrollo de servicios web

**Ingeniería en Sistemas Computacionales · ITSFCP · TecNM**
Docente: MTI. Paloma Góngora Sabido

## Qué son estas guías y cómo se asignan

La evaluación diagnóstica práctica del curso tiene cinco partes: entorno y terminal, JavaScript esencial, asincronía y JSON, Git y GitHub, y conceptos web. Cada parte se revisó como **Logrado / En proceso / No logrado**. Si una parte quedó **En proceso** o **No logrado**, se te asigna la guía de nivelación que le corresponde:

| Parte de la diagnóstica | Guía de nivelación |
|---|---|
| Parte 1. Entorno y terminal | **N1. Terminal y entorno** |
| Parte 2. JavaScript esencial | **N2. JavaScript esencial** |
| Parte 3. Asincronía y JSON | **N3. Asincronía sin miedo** |
| Parte 4. Git y GitHub | **N4. Git y GitHub paso a paso** |
| Parte 5. Conceptos web | No tiene guía: se construye dentro de la Unidad 1 del manual |

Estas guías son de **autoestudio con verificación propia**: avanzas a tu ritmo, y cada parte cierra con una **Puerta de control** para que compruebes por ti mismo que lo lograste antes de seguir. **No tienen valor en la calificación**; su función es cerrar los huecos de cursos anteriores para que las actividades del Tema 1 no se te hagan cuesta arriba.

Trabajas sobre el **mismo repositorio de la diagnóstica**. Al terminar cada guía, creas el tag indicado en su sección de Entrega y avisas en Classroom.

### Convenciones de las guías

- **Terminal** — ventana donde escribes comandos de texto para darle órdenes a la computadora, sin usar el mouse. En Windows se trabaja con la terminal integrada de VS Code o con Git Bash; en macOS y Linux, con la aplicación Terminal.
- **Ruta (path)** — la dirección de una carpeta o archivo dentro de la computadora, como el domicilio de una casa: dice exactamente dónde está. Una ruta **absoluta** parte desde la raíz del disco (`C:\Users\...` o `/Users/...`); una ruta **relativa** parte desde la carpeta donde estás parado en ese momento.
- Los bloques de código llevan comentarios que explican cada línea, y se muestra la salida esperada cuando la hay.
- No avances si una casilla de la Puerta de control no se cumple: ahí se detectan los errores, no al final.

---

# Guía de nivelación N1. Terminal y entorno

**Objetivo:** Al terminar esta guía podrás moverte entre carpetas desde la terminal, crear carpetas y archivos sin usar el explorador, verificar tus versiones de Node.js y npm, crear un proyecto con `npm init` y ejecutar un archivo `.ts`, usando variables de entorno sin exponerlas nunca.

**Trabajas esta guía si en la evaluación diagnóstica la Parte 1 (Entorno y terminal) quedó En proceso o No logrado.**
**Tiempo aproximado:** 1 hora y media.

---

### Parte 1. Moverse en la terminal

La terminal es como caminar por tu computadora a pie, dando pasos con comandos en lugar de clics. Siempre estás parado en una carpeta; a esa carpeta se le llama **carpeta de trabajo**. Antes de dar un paso, conviene saber dónde estás parado.

**Paso 1. Pregunta dónde estás y qué hay ahí**
- Abre la terminal y escribe el comando según tu sistema:

```bash
pwd        # macOS y Linux: muestra la ruta de la carpeta donde estás
cd         # Windows (CMD): sin argumentos, muestra la carpeta actual
ls         # macOS y Linux: lista lo que hay en la carpeta actual
dir        # Windows: lista lo que hay en la carpeta actual
```

- Verifica: la pantalla muestra primero una ruta (tu carpeta actual) y después la lista de archivos y carpetas que hay en ella.

**Paso 2. Entra y sal de carpetas con `cd`**
- Entra a una de las carpetas listadas y regresa un nivel:

```bash
cd Documentos     # entra a la carpeta Documentos (ruta relativa: parte de donde estás)
cd ..             # sube un nivel: regresa a la carpeta anterior
cd /              # macOS/Linux: va a la raíz del disco (ruta absoluta)
cd \              # Windows: va a la raíz del disco (ruta absoluta)
```

- Verifica con `pwd` (o `cd` en Windows) después de cada movimiento: la ruta mostrada debe cambiar según el paso que diste.

> **Observación.** `cd ..` es el paso que más usarás en el curso: casi todos los errores de «archivo no encontrado» se deben a estar parado en la carpeta equivocada, no a que el archivo no exista.

**Paso 3. Crea carpetas y archivos desde la terminal**
- Sin salir de tu carpeta de documentos personales, crea la estructura de práctica:

```bash
mkdir practica-n1            # crea la carpeta practica-n1
cd practica-n1               # entra a ella
mkdir src                    # crea la carpeta src dentro
```

- Crea un archivo vacío dentro de `src`:

```bash
ni src/notas.txt        # Windows PowerShell: crea el archivo notas.txt
touch src/notas.txt     # macOS y Linux: crea el archivo notas.txt
```

- Verifica con `ls src` (o `dir src` en Windows): debe aparecer `notas.txt`.

**Puerta de control — Parte 1**
- [ ] Puedo decir en qué carpeta estoy parado usando solo la terminal.
- [ ] Entré y salí de carpetas con rutas relativas (`cd carpeta`, `cd ..`) y llegué a la raíz con una ruta absoluta.
- [ ] La carpeta `practica-n1/src` existe y contiene `notas.txt`, todo creado desde la terminal.

**Desafío — Parte 1.** Desde la raíz del disco, llega a `practica-n1/src` usando solo rutas relativas cuando sea posible, y escribe en `notas.txt` la ruta absoluta final. *Ayuda:* documentación oficial de Node.js no cubre la terminal; consulta la referencia de comandos de tu sistema (en Windows, `help cd`; en macOS/Linux, `man cd`).

---

### Parte 2. Node.js y npm: verificar que el motor está listo

**Node.js** es el programa que permite ejecutar JavaScript (y TypeScript) fuera del navegador, directamente en la computadora: es el motor que hará funcionar los servidores de este curso. **npm** es su gestor de paquetes: la herramienta que instala librerías —piezas de código hechas por otros— y administra el proyecto. Piensa en Node como la cocina equipada y en npm como el encargado de compras que trae los ingredientes.

**Paso 1. Verifica las versiones**
- En la terminal escribe:

```bash
node --version    # debe mostrar algo como v22.x o superior
npm --version     # debe mostrar la versión del gestor de paquetes
```

- Verifica: ambos comandos responden con un número de versión, sin mensajes de error. Si alguno dice que el comando no se reconoce, Node no está instalado o no es la versión LTS reciente: se instala con NVM, como indica la Unidad 1 del manual, Parte 1.

**Paso 2. Ejecuta tu primer archivo**
- Dentro de `practica-n1`, abre el editor desde la terminal con este comando, que crea el archivo `src/saludo.ts` si no existe y lo abre en Visual Studio Code:

```bash
code src/saludo.ts
```

- Si el comando `code` no se reconoce, abre la carpeta `practica-n1` en Visual Studio Code desde el menú *Archivo → Abrir carpeta* y crea ahí el archivo `src/saludo.ts`.
- Escribe en el archivo este contenido y guárdalo con `Ctrl + S` (en macOS, `Cmd + S`):

```ts
// Primer programa de la nivelación: confirma que Node ejecuta TypeScript
const nombre: string = 'estudiante de ISC';
console.log(`Hola, ${nombre}. Node está listo.`);
```

- Regresa a la terminal, ejecútalo y verifica la salida:

```bash
node src/saludo.ts
# Salida esperada: Hola, estudiante de ISC. Node está listo.
```

> **Observación.** En este curso Node ejecuta el TypeScript directamente, sin compilador. Si aparece un error al cargar el archivo `.ts`, casi seguro la versión de Node no es la reciente: vuelve al Paso 1 antes de tocar el código.

**Puerta de control — Parte 2**
- [ ] `node --version` y `npm --version` responden con sus versiones, sin errores.
- [ ] `node src/saludo.ts` muestra el mensaje esperado en la terminal.

**Desafío — Parte 2.** Investiga qué hace el comando `node --watch` y ejecuta `saludo.ts` con él, cambiando el mensaje sin detener el proceso. *Ayuda:* documentación oficial de Node.js sobre el modo watch: https://nodejs.org/api/cli.html

---

### Parte 3. El proyecto npm y las variables de entorno

Todo proyecto de Node se describe en un archivo llamado `package.json`: es su acta de nacimiento, con el nombre, los scripts y la lista de librerías que usa. Las **variables de entorno** son datos de configuración que viven fuera del código —como el puerto o una contraseña— y se guardan en un archivo llamado `.env`. La regla de oro: **el archivo `.env` nunca se sube a ningún repositorio**, porque equivale a publicar tus llaves.

**Paso 1. Crea el proyecto con `npm init`**
- Dentro de `practica-n1`, ejecuta:

```bash
npm init -y    # crea el package.json con los valores por defecto
```

- Verifica con `ls` (o `dir`): el archivo `package.json` debe existir. Ábrelo y agrega la línea `"type": "module"` dentro del objeto principal, para trabajar con módulos (la Parte 2 de la guía N2 lo usa).

**Paso 2. Crea el archivo `.env` y léelo desde el código**
- Crea el archivo `.env` en la raíz de `practica-n1` con este contenido:

```bash
PUERTO=3000
MENSAJE_SECRETO=este valor no se comparte
```

- Crea `src/entorno.ts`:

```ts
// Lee variables de entorno con el cargador nativo de Node
const puerto = process.env.PUERTO ?? 'sin definir';
console.log(`El puerto configurado es: ${puerto}`);
```

- Ejecútalo cargando el archivo `.env`:

```bash
node --env-file=.env src/entorno.ts
# Salida esperada: El puerto configurado es: 3000
```

> **Observación.** Si la salida dice «sin definir», el programa no leyó el `.env`: revisa que el archivo se llame exactamente `.env` (sin extensión extra como `.env.txt`, un error frecuente en Windows) y que estés parado en la carpeta `practica-n1`.

**Paso 3. Protege el `.env`**
- Crea el archivo `.gitignore` en la raíz de `practica-n1` con estas dos líneas:

```bash
node_modules
.env
```

- Ese archivo le dice a Git qué debe ignorar siempre. Su uso completo se trabaja en la guía N4; aquí basta con que exista desde el primer día.

**Puerta de control — Parte 3**
- [ ] `package.json` existe y contiene `"type": "module"`.
- [ ] `node --env-file=.env src/entorno.ts` muestra el puerto 3000.
- [ ] El archivo `.gitignore` existe y contiene `.env`.

**Desafío — Parte 3.** Cambia el valor de `PUERTO` en el `.env`, vuelve a ejecutar y luego ejecuta sin `--env-file` para comprobar qué pasa en cada caso. *Ayuda:* documentación oficial de Node.js sobre variables de entorno: https://nodejs.org/api/environment.html

---

### Reflexión

Responde dentro del archivo `src/saludo.ts`, como comentario multilínea al final (`/* ... */`), con tus propias palabras:

1. ¿Por qué un error de «archivo no encontrado» suele ser un problema de la carpeta donde estás parado y no del archivo?
2. ¿Qué decisiones de configuración conviene sacar del código y poner en variables de entorno, y por qué?
3. ¿Cómo le explicarías a un compañero qué es npm sin usar la palabra «programa»?

### Autoevaluación

Marca cómo quedó cada parte al terminar la guía:

| Parte | Logrado | En proceso | No logrado |
|---|---|---|---|
| 1. Moverse en la terminal | | | |
| 2. Node.js y npm | | | |
| 3. El proyecto npm y las variables de entorno | | | |

### Entrega

En el repositorio de la diagnóstica, crea el tag **`nivelacion-n1`** y avisa en Classroom en la actividad de la diagnóstica que terminaste la guía N1. Si no recuerdas el procedimiento, está paso a paso en [Entregas con tags](../entregas-con-tags.md).

---

