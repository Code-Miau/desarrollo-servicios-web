---
title: Evaluación diagnóstica
parent: Diagnóstica y nivelación
nav_order: 1
---

# Evaluación diagnóstica práctica

**Objetivo:** identificar tu nivel de partida en entorno, JavaScript, asincronía, Git y conceptos web, para asignarte los materiales de apoyo que necesitas antes del Tema 1.

Esta práctica **no se califica** y no suma puntos a ningún tema. Sirve para saber desde dónde partes: haz cada parte hasta donde llegues, porque lo importante es el intento real, no terminar todo.

**Modalidad:** individual, en clase, en tu repositorio de diagnóstico, que creas en tu propia cuenta de GitHub desde la plantilla `dsw-diagnostico` de Code-Miau: abre [este enlace](https://github.com/new?template_name=dsw-diagnostico&template_owner=Code-Miau), nombra tu repositorio `dsw-diagnostico-<grupo>-<tu-apellido>` (por ejemplo `dsw-diagnostico-8a-pech`), déjalo público y créalo. Después clónalo en tu computadora.
**Duración:** una sesión de 2 horas.
**Entrega:** con el tag `entrega-diagnostico`, siguiendo el procedimiento de [Entregas con tags](../entregas-con-tags.md).

---

## Requisitos previos

Antes de iniciar la evaluación, verifica que cuentas con lo siguiente. Si te falta algo, avisa a la docente **antes** de la sesión: la diagnóstica mide tu nivel de partida, no tu acceso a herramientas.

- **Cuenta de GitHub** propia, con tu correo institucional o personal, y acceso confirmado (que puedas iniciar sesión).
- **Computadora** con conexión a internet, en el laboratorio o personal.
- **Node.js** en su versión LTS y **npm**, instalados. Se verifican con `node --version` y `npm --version`.
- **Git** instalado y configurado con tu nombre y correo (`git config --global user.name` y `git config --global user.email`).
- **Editor de código**, de preferencia Visual Studio Code.
- **Terminal** disponible: la de Visual Studio Code o la de tu sistema operativo.
- **Acceso a Google Classroom** del curso, donde se registra la entrega.

No necesitas saber programar servicios web todavía: eso es lo que el curso enseña. Los requisitos son solo de herramientas y cuentas.

---

## Parte 1. Entorno y terminal

Antes de programar, el entorno tiene que responder. En esta parte solo se comprueba que puedes moverte en la terminal y que tus herramientas están listas.

1. **Clona tu repositorio** de diagnóstico (el que creaste desde la plantilla) y entra a su carpeta desde la terminal.
2. **Verifica tus versiones** de Node.js y npm con `node --version` y `npm --version`, y anótalas en el archivo `respuestas.md` de tu repositorio. Ábrelo desde la terminal con `code respuestas.md`, escribe y guarda con `Ctrl + S`.

**Puerta de control 1**
- [ ] La terminal muestra las versiones de Node.js y npm sin errores.
- [ ] El repositorio quedó clonado y estás dentro de su carpeta.

## Parte 2. JavaScript esencial

Todo servicio web procesa datos: los recibe, los transforma y responde. Esta parte trabaja justo eso con datos de ejemplo, sin servidor todavía.

1. **Datos de partida.** En `datos.js` hay un arreglo de objetos con productos (nombre, precio, existencia, categoría). No lo modifiques.
2. **Crea tu archivo de trabajo.** Desde la terminal, abre el editor con `code parte2.js` e importa los datos en la primera línea: `const productos = require("./datos.js");`
3. **Filtra y transforma.** Escribe una función que reciba el arreglo y devuelva solo los productos con existencia, con su precio con IVA incluido (IVA del 16 %).
4. **Resume.** Escribe una segunda función que devuelva cuántos productos hay por categoría.
5. **Ejecuta y muestra.** Imprime ambos resultados con `console.log` y corre tu archivo desde la terminal: `node parte2.js`

**Puerta de control 2**
- [ ] Al ejecutar el archivo con Node, se imprimen los resultados sin errores.
- [ ] Las funciones reciben el arreglo como parámetro (no usan datos escritos dentro).

## Parte 3. Asincronía y JSON

Los servicios casi nunca responden al instante: piden datos a otros servicios y esperan. Esa espera es la programación asíncrona, y el formato en que viajan los datos es JSON.

1. **Crea tu archivo de trabajo.** Desde la terminal, abre el editor con `code parte3.js`.
2. **Lee un archivo JSON.** Con el módulo de sistema de ficheros (`fs/promises`) y `async/await`, lee `pedidos.json`, conviértelo a objetos con `JSON.parse` y muestra cuántos pedidos trae.
3. **Simula una espera.** Escribe una función asíncrona que espere 1 segundo (con una promesa) y después devuelva un mensaje; ejecútala e imprime el mensaje cuando llegue.
4. **Ejecuta.** Corre tu archivo desde la terminal: `node parte3.js`

**Puerta de control 3**
- [ ] El programa imprime primero el conteo de pedidos y después el mensaje, sin usar ciclos de espera forzada.
- [ ] El código usa `async/await`, no solo callbacks sueltos.

## Parte 4. Git y GitHub

El repositorio es tu libreta de trabajo del curso: cada avance queda registrado en commits.

1. **Haz al menos 3 commits**, uno por cada parte terminada, con mensajes que digan qué hiciste (por ejemplo: `Parte 2: filtro de productos con IVA`).
2. **Sube tus cambios** y crea el tag `entrega-diagnostico`. Si nunca has creado un tag, el procedimiento está paso a paso en [Entregas con tags](../entregas-con-tags.md).
3. **Registra tu entrega en Classroom:** en la tarea de la evaluación diagnóstica, pega el enlace de tu repositorio. Con ese registro la docente localiza tu trabajo.

**Puerta de control 4**
- [ ] El historial muestra 3 o más commits con mensajes claros.
- [ ] El tag `entrega-diagnostico` existe en el repositorio remoto.

## Parte 5. Lo que ya sabes de la web (respuestas breves)

En `respuestas.md`, con tus propias palabras y en máximo 3 líneas por pregunta:

1. Cuando escribes una dirección en el navegador y presionas Enter, ¿qué viaja entre tu computadora y el servidor?
2. ¿Qué diferencia hay entre una petición GET y una POST?
3. ¿Qué es una API? Explícalo con un ejemplo de tu vida diaria.

**Puerta de control 5**
- [ ] Las tres preguntas están respondidas en `respuestas.md`, con tus propias palabras.
- [ ] Cada respuesta tiene máximo 3 líneas.

---

## Qué sigue después

Cada parte se marca **Logrado**, **En proceso** o **No logrado** revisando sus puertas de control; no se promedia ni se convierte en calificación. Según el resultado, trabajas la guía de nivelación correspondiente, a tu ritmo y sobre este mismo repositorio:

| Parte | Guía de nivelación |
|---|---|
| 1. Entorno y terminal | [N1. Terminal y entorno](n1-terminal-y-entorno.md) |
| 2. JavaScript esencial | [N2. JavaScript esencial](n2-javascript-esencial.md) |
| 3. Asincronía y JSON | [N3. Asincronía sin miedo](n3-asincronia-sin-miedo.md) |
| 4. Git y GitHub | [N4. Git y GitHub paso a paso](n4-git-y-github.md) |
| 5. Conceptos web | Se atiende dentro de la Unidad 1 del manual |
