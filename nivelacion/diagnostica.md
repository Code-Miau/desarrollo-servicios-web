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

## Parte 1. Entorno y terminal

Antes de programar, el entorno tiene que responder. En esta parte solo se comprueba que puedes moverte en la terminal y que tus herramientas están listas.

1. **Crea tu carpeta de trabajo** desde la terminal y entra a ella.
2. **Verifica tus versiones** de Node.js y npm y anótalas en el archivo `respuestas.md` de tu repositorio.
3. **Clona tu repositorio** de diagnóstico y entra a su carpeta desde la terminal.

**Puerta de control 1**
- [ ] La terminal muestra las versiones de Node.js y npm sin errores.
- [ ] El repositorio quedó clonado y estás dentro de su carpeta.

## Parte 2. JavaScript esencial

Todo servicio web procesa datos: los recibe, los transforma y responde. Esta parte trabaja justo eso con datos de ejemplo, sin servidor todavía.

1. **Datos de partida.** En `datos.js` hay un arreglo de objetos con productos (nombre, precio, existencia). No lo modifiques.
2. **Filtra y transforma.** Escribe una función que reciba el arreglo y devuelva solo los productos con existencia, con su precio con IVA incluido.
3. **Resume.** Escribe una segunda función que devuelva cuántos productos hay por categoría.

**Puerta de control 2**
- [ ] Al ejecutar el archivo con Node, se imprimen los resultados sin errores.
- [ ] Las funciones reciben el arreglo como parámetro (no usan datos escritos dentro).

## Parte 3. Asincronía y JSON

Los servicios casi nunca responden al instante: piden datos a otros servicios y esperan. Esa espera es la programación asíncrona, y el formato en que viajan los datos es JSON.

1. **Lee un archivo JSON.** Con el módulo de sistema de ficheros y `async/await`, lee `pedidos.json`, conviértelo a objetos y muestra cuántos pedidos trae.
2. **Simula una espera.** Escribe una función asíncrona que espere 1 segundo (con una promesa) y después devuelva un mensaje; ejecútala e imprime el mensaje cuando llegue.

**Puerta de control 3**
- [ ] El programa imprime primero el conteo de pedidos y después el mensaje, sin usar ciclos de espera forzada.
- [ ] El código usa `async/await`, no solo callbacks sueltos.

## Parte 4. Git y GitHub

El repositorio es tu libreta de trabajo del curso: cada avance queda registrado en commits.

1. **Haz al menos 3 commits**, uno por cada parte terminada, con mensajes que digan qué hiciste (por ejemplo: `Parte 2: filtro de productos con IVA`).
2. **Sube tus cambios** y crea el tag `entrega-diagnostico`. Si nunca has creado un tag, el procedimiento está paso a paso en [Entregas con tags](../entregas-con-tags.md).

**Puerta de control 4**
- [ ] El historial muestra 3 o más commits con mensajes claros.
- [ ] El tag `entrega-diagnostico` existe en el repositorio remoto.

## Parte 5. Lo que ya sabes de la web (respuestas breves)

En `respuestas.md`, con tus propias palabras y en máximo 3 líneas por pregunta:

1. Cuando escribes una dirección en el navegador y presionas Enter, ¿qué viaja entre tu computadora y el servidor?
2. ¿Qué diferencia hay entre una petición GET y una POST?
3. ¿Qué es una API? Explícalo con un ejemplo de tu vida diaria.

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
