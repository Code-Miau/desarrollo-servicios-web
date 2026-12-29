---
title: N2. JavaScript esencial
parent: Diagnóstica y nivelación
nav_order: 2
---

# Guía de nivelación N2. JavaScript esencial

**Objetivo:** Al terminar esta guía podrás declarar variables con `const` y `let`, escribir funciones flecha, transformar arreglos con `map`, `filter` y `find`, extraer datos con desestructuración y organizar tu código en módulos con `import` y `export`, verificando cada resultado en la terminal.

**Trabajas esta guía si en la evaluación diagnóstica la Parte 2 (JavaScript esencial) quedó En proceso o No logrado.**
**Tiempo aproximado:** 2 horas.

---

### Parte 1. Variables, tipos y funciones flecha

Una **variable** es un nombre que guarda un dato para usarlo después, como una etiqueta pegada a una caja. En este curso se declara con `const` cuando el contenido de la caja no va a cambiar de identidad (la regla general) y con `let` solo cuando sí va a cambiar. Una **función flecha** es una forma corta de escribir una función: una máquina pequeña que recibe datos, hace algo y devuelve un resultado.

**Paso 1. Crea el archivo de práctica**
- En la carpeta de tu repositorio de diagnóstica, crea el archivo `nivelacion/n2-funciones.ts` con:

```ts
// Variables y tipos: el tipo se escribe después de los dos puntos
const nombre: string = 'Ana';
let visitas: number = 3;
visitas = visitas + 1; // let sí puede cambiar: ahora vale 4

// Función flecha: recibe dos números y devuelve su suma
const sumar = (a: number, b: number): number => {
  return a + b;
};

// Función flecha de una línea: el return va implícito
const duplicar = (n: number): number => n * 2;

console.log(`Nombre: ${nombre}, visitas: ${visitas}`);
console.log(`Suma: ${sumar(4, 5)}`);
console.log(`Duplicado: ${duplicar(7)}`);
```

**Paso 2. Ejecuta y compara la salida**

```bash
node nivelacion/n2-funciones.ts
# Salida esperada:
# Nombre: Ana, visitas: 4
# Suma: 9
# Duplicado: 14
```

> **Observación.** Las comillas invertidas (`` ` ``) forman un **template literal**: un texto donde puedes insertar valores con `${...}` sin andar pegando pedazos con `+`. Es la forma en que armarás mensajes y respuestas en todo el curso.

**Puerta de control — Parte 1**
- [ ] El archivo se ejecuta sin errores y la salida coincide con la esperada.
- [ ] Puedo explicar por qué `visitas` se declaró con `let` y `nombre` con `const`.

**Desafío — Parte 1.** Escribe una función flecha `precioConIva` que reciba un precio y devuelva el precio con el 16 % incluido, y muéstrala con un template literal. *Ayuda:* documentación de funciones flecha en MDN: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Arrow_functions

---

### Parte 2. Arreglos y objetos: map, filter y find

Un **arreglo** es una lista ordenada de datos, y un **objeto** es una ficha con propiedades nombradas: casi todos los datos de un servicio web viajan como arreglos de objetos. Los métodos `map`, `filter` y `find` son las tres herramientas que usarás a diario: piensa en una lista de alumnos — `filter` se queda con algunos (los que cumplen una condición), `map` transforma a todos (de nombre a nombre en mayúsculas) y `find` busca al primero que cumple algo. Ninguno modifica el arreglo original: todos devuelven uno nuevo o el elemento encontrado.

**Paso 1. Trabaja con los datos del curso**
- Crea `nivelacion/n2-arreglos.ts`:

```ts
// Arreglo de objetos: el tipo de dato más común en un servicio web
interface Producto {
  nombre: string;
  precio: number;
  existencia: number;
  categoria: string;
}

const productos: Producto[] = [
  { nombre: 'Café en grano', precio: 180, existencia: 12, categoria: 'alimentos' },
  { nombre: 'Miel', precio: 95, existencia: 0, categoria: 'alimentos' },
  { nombre: 'Hamaca', precio: 650, existencia: 4, categoria: 'artesanias' },
  { nombre: 'Bordado', precio: 320, existencia: 7, categoria: 'artesanias' },
];

// filter: se queda solo con los productos con existencia
const disponibles = productos.filter((p) => p.existencia > 0);

// map: transforma cada producto disponible en un texto para mostrar
const letreros = disponibles.map((p) => `${p.nombre}: $${p.precio}`);

// find: busca el primer producto de la categoría artesanías
const primeraArtesania = productos.find((p) => p.categoria === 'artesanias');

console.log(letreros);
console.log(`Primera artesanía: ${primeraArtesania?.nombre}`);
```

**Paso 2. Ejecuta y verifica**

```bash
node nivelacion/n2-arreglos.ts
# Salida esperada:
# [ 'Café en grano: $180', 'Hamaca: $650', 'Bordado: $320' ]
# Primera artesanía: Hamaca
```

> **Observación.** En `primeraArtesania?.nombre` el signo `?.` significa «si encontró algo»: `find` puede no encontrar nada y devolver `undefined`, y ese signo evita que el programa se caiga al intentar leer una propiedad de algo que no existe.

**Puerta de control — Parte 2**
- [ ] La salida muestra solo los 3 productos con existencia, ya transformados en textos.
- [ ] Puedo decir, con el ejemplo, qué hace cada método: `filter` selecciona, `map` transforma, `find` busca uno.

**Desafío — Parte 2.** Con el mismo arreglo, calcula con `map` y `filter` combinados la lista de nombres de productos de alimentos que sí tienen existencia. *Ayuda:* encadenar métodos de arreglos en MDN: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/map

---

### Parte 3. Desestructuración y módulos

La **desestructuración** es desempaquetar: sacar valores de un objeto o arreglo directamente a variables con nombre, sin escribir `objeto.propiedad` cada vez. Un **módulo** es un archivo que exporta sus piezas para que otros archivos las importen; así el código del curso se reparte en archivos pequeños con una responsabilidad cada uno, en lugar de un solo archivo gigante.

**Paso 1. Desempaqueta un objeto**
- Crea `nivelacion/n2-modulos.ts`:

```ts
// Un objeto como los que responderá tu API
const estacion = {
  nombre: 'Chunhuhub 1',
  municipio: 'José María Morelos',
  activa: true,
};

// Desestructuración: cada propiedad queda en una variable con su nombre
const { nombre, activa } = estacion;

console.log(`Estación ${nombre} — activa: ${activa}`);
```

**Paso 2. Separa el código en módulos**
- Crea `nivelacion/operaciones.ts` con una función exportada:

```ts
// export: esta función queda disponible para otros archivos
export const aplicarIva = (precio: number): number => precio * 1.16;
```

- Agrega al final de `nivelacion/n2-modulos.ts` la importación y su uso:

```ts
import { aplicarIva } from './operaciones.ts';

console.log(`Precio con IVA: ${aplicarIva(100)}`);
```

**Paso 3. Ejecuta y verifica**

```bash
node nivelacion/n2-modulos.ts
# Salida esperada:
# Estación Chunhuhub 1 — activa: true
# Precio con IVA: 116
```

> **Observación.** Para que `import` funcione así, el `package.json` del proyecto debe tener `"type": "module"` (eso se dejó listo en la guía N1). Si Node se queja de la importación, revisa primero ese archivo antes que el código.

**Puerta de control — Parte 3**
- [ ] La salida muestra la estación desempaquetada y el precio con IVA calculado por el módulo importado.
- [ ] Puedo explicar qué significa que un archivo sea un módulo y para qué sirve `export`.

**Desafío — Parte 3.** Mueve el arreglo `productos` de la Parte 2 a un archivo `nivelacion/datos.ts` que lo exporte, e impórtalo desde `n2-arreglos.ts` sin cambiar su salida. *Ayuda:* módulos de JavaScript en MDN: https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Modules

---

### Reflexión

Responde dentro del archivo `nivelacion/n2-funciones.ts`, como comentario multilínea al final (`/* ... */`), con tus propias palabras:

1. ¿Por qué conviene que `filter` y `map` no modifiquen el arreglo original?
2. ¿Cómo decides si un dato se declara con `const` o con `let` en un programa tuyo?
3. ¿Qué problemas aparecen cuando todo el código vive en un solo archivo, y cómo los resuelven los módulos?

### Autoevaluación

Marca cómo quedó cada parte al terminar la guía:

| Parte | Logrado | En proceso | No logrado |
|---|---|---|---|
| 1. Variables, tipos y funciones flecha | | | |
| 2. Arreglos y objetos: map, filter y find | | | |
| 3. Desestructuración y módulos | | | |

### Entrega

En el repositorio de la diagnóstica, crea el tag **`nivelacion-n2`** y avisa en Classroom en la actividad de la diagnóstica que terminaste la guía N2. Si no recuerdas el procedimiento, está paso a paso en [Entregas con tags](../entregas-con-tags.md).

---

