---
title: N3. Asincronía sin miedo
parent: Diagnóstica y nivelación
nav_order: 4
---

# Guía de nivelación N3. Asincronía sin miedo

**Objetivo:** Al terminar esta guía podrás explicar qué es el código asíncrono, crear y consumir promesas con `then`/`catch` y con `async`/`await` usando `try`/`catch`, leer datos en JSON desde una API pública con `fetch` y distinguir un error de red de una respuesta con error HTTP.

**Trabajas esta guía si en la evaluación diagnóstica la Parte 3 (Asincronía y JSON) quedó En proceso o No logrado.**
**Tiempo aproximado:** 2 horas.

---

### Parte 1. Qué significa asíncrono: el mesero que no se queda parado

El código normal se ejecuta línea por línea, en orden. El código **asíncrono** es el que inicia una tarea que tarda —pedir datos a otro servicio, leer un archivo— y **no se queda esperando**: sigue con lo demás y retoma esa tarea cuando el resultado llega. Es el mesero del restaurante: toma tu orden, la lleva a la cocina y atiende otras mesas; cuando el platillo está listo, lo recoge y te lo entrega. Un mesero que se quedara parado frente a la cocina bloquearía todo el restaurante; un programa que se queda esperando bloquearía todo el servidor.

La pieza central es la **promesa**: un objeto que representa un resultado que todavía no existe, como el ticket de la orden en la cocina. La promesa puede terminar **cumplida** (el platillo llegó) o **rechazada** (algo salió mal). Un **callback** es la función que se ejecuta cuando ese resultado llega: es el «avísame cuando esté listo».

**Paso 1. Observa el orden real de ejecución**
- Crea `nivelacion/n3-orden.ts`:

```ts
// setTimeout retrasa una función: es el temporizador de la cocina
console.log('1. El mesero toma la orden');

setTimeout(() => {
  console.log('3. El platillo está listo');
}, 1000); // 1000 milisegundos = 1 segundo

console.log('2. El mesero atiende otra mesa');
```

**Paso 2. Ejecuta y verifica el orden**

```bash
node nivelacion/n3-orden.ts
# Salida esperada (en este orden, aunque el setTimeout va en medio del código):
# 1. El mesero toma la orden
# 2. El mesero atiende otra mesa
# 3. El platillo está listo
```

> **Observación.** El mensaje 2 sale antes que el 3 aunque su línea va después: eso no es un error, es exactamente la asincronía. El programa no espera el segundo; sigue trabajando y el temporizador avisa al final.

**Puerta de control — Parte 1**
- [ ] La salida muestra los mensajes en el orden 1, 2, 3, con el mensaje del temporizador al final.
- [ ] Puedo explicar, con el ejemplo del mesero, por qué el programa no se detuvo en el `setTimeout`.

**Desafío — Parte 1.** Programa dos temporizadores, uno de 1 segundo y otro de medio segundo, y predice en un comentario el orden de salida **antes** de ejecutar; después comprueba si acertaste. *Ayuda:* `setTimeout` en MDN: https://developer.mozilla.org/es/docs/Web/API/Window/setTimeout

---

### Parte 2. Promesas: then/catch y async/await

Hay dos formas de trabajar con una promesa. La clásica encadena `.then()` para el caso de éxito y `.catch()` para el error: «cuando esté listo haz esto; si falla, haz esto otro». La moderna usa `async`/`await`: marcas una función como `async` y dentro de ella escribes `await` delante de la promesa, que se lee como «espera aquí el resultado»; los errores se atrapan con `try`/`catch`. En este curso se usa `async`/`await` porque se lee casi como código normal, pero necesitas reconocer las dos.

**Paso 1. Crea una promesa propia**
- Crea `nivelacion/n3-promesas.ts`:

```ts
// Una promesa hecha a mano: simula pedir un dato que tarda en llegar
const pedirDato = (tarda: number): Promise<string> => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (tarda <= 2000) {
        resolve('El dato llegó'); // resolve: la promesa se cumple
      } else {
        reject(new Error('Tardó demasiado')); // reject: la promesa falla
      }
    }, tarda);
  });
};

// Forma clásica: then para el éxito, catch para el error
pedirDato(500)
  .then((mensaje) => console.log(`then/catch: ${mensaje}`))
  .catch((error) => console.log(`then/catch falló: ${error.message}`));
```

**Paso 2. Reescribe con async/await y try/catch**
- Agrega al mismo archivo:

```ts
// Forma moderna: await espera el resultado dentro de una función async
const main = async (): Promise<void> => {
  try {
    const mensaje = await pedirDato(500);
    console.log(`async/await: ${mensaje}`);

    const imposible = await pedirDato(3000); // esta promesa se rechaza
    console.log(imposible); // esta línea nunca se ejecuta
  } catch (error) {
    console.log(`async/await falló: ${(error as Error).message}`);
  }
};

main();
```

**Paso 3. Ejecuta y verifica**

```bash
node nivelacion/n3-promesas.ts
# Salida esperada (el orden entre las dos formas puede variar por los tiempos):
# then/catch: El dato llegó
# async/await: El dato llegó
# async/await falló: Tardó demasiado
```

> **Observación.** Cuando la promesa de `pedirDato(3000)` se rechaza, el programa **salta** directamente al `catch` y la línea siguiente al `await` no se ejecuta. Ese salto es el comportamiento que debes esperar siempre que un `await` falle.

**Puerta de control — Parte 2**
- [ ] La salida muestra los dos mensajes de éxito y el mensaje de error atrapado, sin que el programa se caiga.
- [ ] Puedo señalar en el código dónde se cumple la promesa, dónde se rechaza y dónde se atrapa el error.

**Desafío — Parte 2.** Crea una promesa que se rechace cuando un número sea negativo y se cumpla devolviendo su raíz cuadrada; consúmela con `async`/`await` probando un número positivo y uno negativo. *Ayuda:* promesas en MDN: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise

---

### Parte 3. Leer JSON de una API real con fetch

**JSON** es el formato de texto en que viajan los datos entre servicios: se parece a un objeto de JavaScript escrito entre comillas, y es el «platillo» que el mesero HTTP lleva y trae. La función `fetch` pide una dirección web y devuelve una **promesa** con la respuesta. Aquí importa una distinción que confunde a todos al principio: un **error de red** significa que la respuesta ni siquiera llegó (no hay internet, la dirección no existe) y `fetch` lo reporta como promesa rechazada; una **respuesta con error HTTP** significa que el servidor sí respondió, pero con un código como 404 o 500, y eso `fetch` **no** lo trata como error: hay que revisar `respuesta.ok` a mano.

**Paso 1. Pide datos a una API pública**
- Crea `nivelacion/n3-fetch.ts`:

```ts
// Open-Meteo es gratuita y no pide llave: devuelve el clima en formato JSON
const url = 'https://api.open-meteo.com/v1/forecast?latitude=19.58&longitude=-88.05&current=temperature_2m,relative_humidity_2m';

const consultarClima = async (): Promise<void> => {
  try {
    const respuesta = await fetch(url);

    // El servidor respondió, pero ¿respondió bien?
    if (!respuesta.ok) {
      console.log(`El servidor respondió con error HTTP: ${respuesta.status}`);
      return;
    }

    const datos = await respuesta.json(); // convierte el texto JSON en objeto
    console.log(`Temperatura actual: ${datos.current.temperature_2m} °C`);
    console.log(`Humedad actual: ${datos.current.relative_humidity_2m} %`);
  } catch (error) {
    // Aquí solo se llega si la respuesta ni siquiera pudo llegar
    console.log(`Error de red: ${(error as Error).message}`);
  }
};

consultarClima();
```

**Paso 2. Ejecuta y verifica**

```bash
node nivelacion/n3-fetch.ts
# Salida esperada (los valores cambian con el clima real):
# Temperatura actual: 29.4 °C
# Humedad actual: 78 %
```

**Paso 3. Provoca una respuesta con error HTTP**
- Cambia la dirección por `https://jsonplaceholder.typicode.com/posts/99999` (un recurso que no existe) y ejecuta de nuevo.
- Verifica: el programa entra por la rama de `respuesta.ok` en falso y muestra el código **404**; **no** cae en el `catch`.

> **Observación.** Si desconectas el internet y ejecutas el Paso 1, ahora sí cae en el `catch`: misma función, dos tipos de falla distintos. Saber cuál de los dos ocurrió es la mitad del diagnóstico cuando un servicio «no responde».

**Puerta de control — Parte 3**
- [ ] El programa muestra la temperatura y la humedad reales que devolvió Open-Meteo.
- [ ] Con la dirección del recurso inexistente, el programa muestra el error HTTP 404 desde la rama de `respuesta.ok`, sin caerse.
- [ ] Puedo explicar la diferencia entre un error de red y una respuesta con error HTTP.

**Desafío — Parte 3.** Consulta en JSONPlaceholder el recurso `https://jsonplaceholder.typicode.com/users/1` y muestra solo el nombre y el correo usando desestructuración (lo que practicaste en la guía N2). *Ayuda:* guía de `fetch` en MDN: https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch

---

### Reflexión

Responde dentro del archivo `nivelacion/n3-promesas.ts`, como comentario multilínea al final (`/* ... */`), con tus propias palabras:

1. ¿Por qué un servidor que atendiera a un solo cliente a la vez, esperando cada respuesta, sería un problema en la práctica?
2. ¿Cómo decides entre `then`/`catch` y `async`/`await` al escribir código nuevo, si ambos resuelven lo mismo?
3. ¿Por qué revisar `respuesta.ok` es responsabilidad de tu código y no de `fetch`?

### Autoevaluación

Marca cómo quedó cada parte al terminar la guía:

| Parte | Logrado | En proceso | No logrado |
|---|---|---|---|
| 1. Qué significa asíncrono | | | |
| 2. Promesas: then/catch y async/await | | | |
| 3. Leer JSON de una API real con fetch | | | |

### Entrega

En el repositorio de la diagnóstica, crea el tag **`nivelacion-n3`** y avisa en Classroom en la actividad de la diagnóstica que terminaste la guía N3. Si no recuerdas el procedimiento, está paso a paso en [Entregas con tags](../entregas-con-tags.md).

---

