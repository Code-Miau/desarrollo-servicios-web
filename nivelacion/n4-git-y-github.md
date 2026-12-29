---
title: N4. Git y GitHub paso a paso
parent: Diagnóstica y nivelación
nav_order: 4
---

# Guía de nivelación N4. Git y GitHub paso a paso

**Objetivo:** Al terminar esta guía podrás inicializar un repositorio, registrar tu trabajo en commits con mensajes claros, conectarlo con GitHub y subirlo, clonar el repositorio de un compañero, proteger tu proyecto con un `.gitignore` correcto y crear un tag de entrega, revisando el historial con `git log`.

**Trabajas esta guía si en la evaluación diagnóstica la Parte 4 (Git y GitHub) quedó En proceso o No logrado.**
**Tiempo aproximado:** 2 horas.

---

### Parte 1. El repositorio y tu primer commit

Un **repositorio** es la carpeta de tu proyecto con memoria: además de tus archivos, guarda el historial completo de cambios. Un **commit** es una foto fechada de tu trabajo en un momento dado, con un mensaje que dice qué hiciste; la cadena de commits es la historia de cómo se construyó el proyecto. Git es el programa que maneja todo eso en tu computadora; GitHub es el sitio donde se guarda una copia en la nube para compartirla y respaldarla. Piensa en Git como el álbum de fotos y en GitHub como la copia del álbum guardada en casa de un familiar.

En este curso esto no es un trámite: **el historial de commits ES la evidencia de trabajo**. Cuando la docente revisa una entrega, revisa qué commits hiciste, cuándo y con qué mensajes; un solo commit al final con todo el trabajo dice que el proceso no se puede verificar.

**Paso 1. Inicializa el repositorio de práctica**
- Desde la terminal, entra a la carpeta de tu repositorio de diagnóstica (o crea una carpeta `practica-n4` si trabajas aparte) y ejecuta:

```bash
git init        # convierte la carpeta en repositorio (si ya lo es, no pasa nada)
git status      # muestra el estado: qué archivos cambiaron y en qué etapa están
```

- Verifica: `git status` responde con el estado del repositorio. Los archivos nuevos aparecen como «sin seguimiento» (untracked): Git los ve, pero aún no forman parte de ningún commit.

**Paso 2. Prepara y registra tu primer commit**
- El flujo de cada commit tiene dos pasos: `git add` elige qué cambios entran en la foto (los pone en el área de preparación) y `git commit` toma la foto con su mensaje:

```bash
git add .                                  # prepara todos los cambios actuales
git status                                 # ahora deben aparecer en verde, listos para el commit
git commit -m "Primer commit de la guía N4"  # toma la foto con su mensaje
```

- Verifica: la terminal confirma el commit con un código corto (por ejemplo `a1b2c3d`) y el resumen de archivos incluidos.

> **Observación.** Un buen mensaje de commit dice **qué hiciste**, en presente y concreto: «Agrega endpoint de lecturas» sirve; «cambios» o «asdf» no sirven, porque en tres semanas ni tú recordarás qué había en esa foto.

**Paso 3. Haz un segundo commit con un cambio real**
- Modifica cualquier archivo (por ejemplo, agrega una línea a tu archivo de respuestas) y repite el flujo:

```bash
git add .
git commit -m "Actualiza las respuestas de la práctica"
git log --oneline    # muestra el historial: una línea por commit
```

- Verifica: `git log --oneline` muestra **dos** commits, el más reciente arriba.

**Puerta de control — Parte 1**
- [ ] `git status` responde sin errores en mi repositorio.
- [ ] `git log --oneline` muestra al menos 2 commits con mensajes que dicen qué hice.

**Desafío — Parte 1.** Haz un cambio, ejecuta `git status` **antes** de `git add` y anota en un comentario qué reporta Git de ese archivo y en qué cambia el reporte después del `add`. *Ayuda:* documentación oficial de Git, capítulo de fundamentos: https://git-scm.com/book/es/v2

---

### Parte 2. Conectar con GitHub, subir y clonar

Subir el repositorio a GitHub se hace con `git push`: envía tus commits a la copia remota. **Clonar** es lo contrario: descargar un repositorio completo, con todo su historial, a tu computadora. Una **rama** es una línea de trabajo dentro del repositorio; por ahora trabajarás solo en la rama principal, llamada `main`, pero el nombre aparecerá en tu terminal y conviene que lo reconozcas.

**Paso 1. Conecta tu repositorio con GitHub**
- En GitHub, crea un repositorio vacío con el nombre de tu práctica (sin README ni `.gitignore`, para no duplicar lo que ya tienes) y copia su dirección.
- En la terminal, enlaza y sube:

```bash
git remote add origin https://github.com/TU-USUARIO/TU-REPOSITORIO.git
git branch -M main        # asegura que la rama principal se llame main
git push -u origin main   # sube los commits y deja la conexión recordada
```

- Verifica: entra a la página del repositorio en GitHub y comprueba que tus archivos y tus commits están ahí.

**Paso 2. Clona el repositorio de un compañero**
- Pide a un compañero la dirección de su repositorio de la diagnóstica y descárgalo en una carpeta distinta:

```bash
cd ..                                                    # sal de tu carpeta
git clone https://github.com/USUARIO-COMPANERO/REPOSITORIO.git
cd REPOSITORIO                                           # entra a la copia clonada
git log --oneline                                        # revisa su historial
```

- Verifica: dentro de la copia clonada, `git log --oneline` muestra los commits de tu compañero, no los tuyos.

> **Observación.** Clonar no es «bajarse los archivos»: la copia trae el historial completo. Por eso la docente puede verificar el trabajo de todo el grupo sin pedir carpetas comprimidas: cada repositorio cuenta su propia historia.

**Puerta de control — Parte 2**
- [ ] Mi repositorio se ve en GitHub con mis archivos y mis commits.
- [ ] Cloné el repositorio de un compañero y pude ver su historial con `git log --oneline`.

**Desafío — Parte 2.** Haz un cambio pequeño en tu repositorio local, súbelo con `git push`, y pídele a tu compañero que lo baje a su copia clonada con `git pull`; anota qué mostró su terminal. *Ayuda:* guía oficial de GitHub sobre `push`: https://docs.github.com/es/get-started/using-git/pushing-commits-to-a-remote-repository

---

### Parte 3. .gitignore y el tag de entrega

Hay archivos que nunca deben entrar al historial: las dependencias instaladas (`node_modules`, que pesan muchísimo y se reinstalan con un comando) y el `.env` con tus datos de configuración. El archivo **`.gitignore`** es la lista de lo que Git debe ignorar siempre, aunque exista en tu carpeta. Un **tag** es una etiqueta con nombre pegada a un commit concreto: en este curso marca el estado exacto de una entrega, para que la docente abra el proyecto tal como quedó en ese momento, aunque después sigas trabajando.

**Paso 1. Crea el .gitignore correcto**
- En la raíz de tu repositorio, crea el archivo `.gitignore` con:

```bash
node_modules
.env
```

- Si tu repositorio ya tenía `node_modules` o `.env` registrados, sácalos del seguimiento sin borrarlos del disco:

```bash
git rm -r --cached node_modules   # solo si ya estaba registrada
git rm --cached .env              # solo si ya estaba registrado
git add .gitignore
git commit -m "Agrega .gitignore con node_modules y .env"
```

**Paso 2. Crea un tag de práctica**
- Con el trabajo de la guía terminado y registrado, crea el tag y súbelo:

```bash
git tag entrega-practica      # pega la etiqueta en el commit actual
git push origin entrega-practica   # sube la etiqueta a GitHub
```

- Verifica en GitHub: en la página del repositorio, la sección de etiquetas (tags) debe mostrar `entrega-practica`.

**Paso 3. Revisa el historial completo**
- Ejecuta y observa:

```bash
git log --oneline --decorate    # el --decorate muestra en qué commit va el tag
```

- Verifica: en la salida, el commit más reciente aparece decorado con el nombre del tag.

> **Observación.** El tag no copia archivos ni ocupa espacio extra: es solo un nombre apuntando a un commit. Por eso crear el tag **después** de seguir trabajando etiquetaría el estado equivocado; se crea en el momento de entregar, con el trabajo ya en un commit.

**Puerta de control — Parte 3**
- [ ] El `.gitignore` contiene `node_modules` y `.env`, y quedó registrado en un commit.
- [ ] El tag `entrega-practica` se ve en GitHub.
- [ ] `git log --oneline --decorate` muestra el tag junto a su commit.

**Desafío — Parte 3.** Provoca a propósito el error clásico: crea el `.env` **antes** del `.gitignore`, haz un commit, y después corrige la situación dejando el `.env` fuera del historial visible de GitHub; anota qué comandos usaste. *Ayuda:* documentación oficial de Git sobre `gitignore`: https://git-scm.com/docs/gitignore

---

### Reflexión

Responde dentro de un archivo nuevo llamado `nivelacion/n4-reflexion.ts`, como comentario multilínea (`/* ... */`), con tus propias palabras:

1. ¿Por qué el historial de commits funciona como evidencia del proceso de trabajo y no solo del resultado final?
2. ¿Cómo decides qué va en un mismo commit y qué merece un commit separado?
3. ¿Qué riesgos corre un proyecto cuando el `.env` llega a un repositorio público, y por qué borrar el archivo después no basta?

### Autoevaluación

Marca cómo quedó cada parte al terminar la guía:

| Parte | Logrado | En proceso | No logrado |
|---|---|---|---|
| 1. El repositorio y tu primer commit | | | |
| 2. Conectar con GitHub, subir y clonar | | | |
| 3. .gitignore y el tag de entrega | | | |

### Entrega

En el repositorio de la diagnóstica, crea el tag **`nivelacion-n4`** y avisa en Classroom en la actividad de la diagnóstica que terminaste la guía N4. Si no recuerdas el procedimiento, está paso a paso en [Entregas con tags](../entregas-con-tags.md).
