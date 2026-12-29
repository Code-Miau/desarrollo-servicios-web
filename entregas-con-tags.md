---
title: Entregas con tags
nav_order: 3
---

# Entregas con tags

En este curso cada entrega se marca con un **tag** de Git. Esta página explica el procedimiento completo; si nunca has creado un tag, empieza aquí.

## Qué es un tag y para qué sirve

Un tag es una etiqueta con nombre pegada a un commit concreto. No copia archivos ni ocupa espacio extra: es solo un nombre que apunta a ese commit.

Sirve para congelar el estado exacto de una entrega. Después de entregar puedes seguir trabajando en el mismo repositorio — corregir, mejorar, avanzar a la siguiente actividad — y la docente siempre podrá abrir el proyecto tal como quedó en el momento de la entrega, usando el tag.

Por eso el orden importa: el tag se crea **al final**, con el trabajo terminado y ya registrado en un commit. Si lo creas antes de terminar, etiquetará un estado incompleto.

## Procedimiento paso a paso

### Paso 1. Registra todo tu trabajo en un commit

En la terminal, dentro de la carpeta de tu repositorio:

```bash
git status
```

Verifica que no quede nada sin registrar. Si hay cambios pendientes, regístralos:

```bash
git add .
git commit -m "Entrega de la actividad"
```

### Paso 2. Sube el commit a GitHub

```bash
git push
```

### Paso 3. Crea el tag con el nombre indicado

Cada actividad indica el nombre exacto del tag en su sección de Entrega. Por ejemplo, para la diagnóstica:

```bash
git tag entrega-diagnostico
```

El tag queda pegado al commit más reciente, que es el que acabas de subir.

### Paso 4. Sube el tag a GitHub

El tag nace solo en tu computadora; hay que subirlo aparte:

```bash
git push origin entrega-diagnostico
```

> **Observación.** Este es el paso que más se olvida. Un `git push` normal **no** sube los tags. Si omites este paso, el tag existe en tu máquina pero la docente no lo ve en GitHub, y la entrega no cuenta como marcada.

### Paso 5. Verifica en GitHub

Abre la página de tu repositorio en GitHub y entra a la sección de etiquetas (tags). Debe aparecer el nombre de tu tag. También puedes verificar en la terminal:

```bash
git log --oneline --decorate
```

El commit más reciente debe aparecer decorado con el nombre del tag.

### Paso 6. Anota el hash corto del commit

Cuando la entrega pida ficha o documento en Classroom, incluye el tag y el hash corto del commit etiquetado. Se obtiene con:

```bash
git rev-parse --short HEAD
```

## Nombres de tag en este curso

| Entrega | Tag |
|---|---|
| Evaluación diagnóstica | `entrega-diagnostico` |
| Guía de nivelación N1 | `nivelacion-n1` |
| Guía de nivelación N2 | `nivelacion-n2` |
| Guía de nivelación N3 | `nivelacion-n3` |
| Guía de nivelación N4 | `nivelacion-n4` |
| Actividades AA | `entrega-aa` seguido del número, por ejemplo `entrega-aa14` para la AA 1.4 |

Usa el nombre exactamente como se indica, en minúsculas y sin espacios: Git distingue mayúsculas y un nombre distinto no se encuentra al revisar.

## Errores frecuentes

**Creé el tag pero no se ve en GitHub.** Falta el Paso 4: `git push origin <nombre-del-tag>`.

**Etiqueté el commit equivocado** (seguí trabajando y creé el tag después). Borra el tag y vuelve a crearlo sobre el commit correcto:

```bash
git tag -d entrega-diagnostico            # borra el tag en tu computadora
git push origin :refs/tags/entrega-diagnostico   # lo borra en GitHub, si ya lo habías subido
```

Después regresa al commit de la entrega, crea el tag ahí y súbelo de nuevo con el procedimiento completo. Si no estás seguro de cuál es el commit correcto, pregunta antes de borrar nada.

**Git dice que el tag ya existe.** Ya lo habías creado. Verifica con `git log --oneline --decorate` en qué commit quedó; si es el correcto, solo falta subirlo (Paso 4).

## Para profundizar

- Documentación oficial de Git sobre tags: [git-tag](https://git-scm.com/docs/git-tag)
- La guía [N4. Git y GitHub paso a paso](nivelacion/n4-git-y-github.md) practica este procedimiento con un tag de práctica.
