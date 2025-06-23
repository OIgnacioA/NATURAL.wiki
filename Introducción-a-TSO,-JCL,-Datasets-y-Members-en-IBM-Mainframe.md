
Este documento resume los conceptos clave aprendidos sobre el entorno IBM Mainframe, orientado a nuevos usuarios que comienzan a usar TSO, ISPF y JCL para tareas como transferencia de archivos y ejecución de jobs.

---

## ¿Qué estoy aprendiendo?

Estás aprendiendo a manejar un entorno **IBM Mainframe**, utilizando:

- **TSO (Time Sharing Option)**: consola interactiva para usuarios.
- **ISPF (Interactive System Productivity Facility)**: interfaz con menús para editar archivos, ejecutar trabajos, etc.
- **JCL (Job Control Language)**: lenguaje que le indica al sistema qué hacer (ejecutar programas, transferir archivos, etc.).
- **Datasets**: archivos o bibliotecas de archivos.
- **Members**: archivos individuales dentro de datasets particionados.

---

## 1. ¿Qué es TSO?

**TSO (Time Sharing Option)** permite que distintos usuarios trabajen en el mainframe al mismo tiempo, interactuando con el sistema para ejecutar comandos, enviar trabajos (jobs), editar archivos, etc.

---

## 2. ¿Qué es ISPF?

**ISPF** es una interfaz de menús que se usa dentro de TSO. Permite:

- Editar datasets y members.
- Visualizar resultados.
- Enviar trabajos.
- Navegar datasets con herramientas visuales (aunque con estética de terminal).

---

## 3. ¿Qué es JCL?

**JCL (Job Control Language)** es un lenguaje declarativo usado en mainframe para:

- Ejecutar programas o scripts.
- Transferir archivos (FTP).
- Definir qué datasets usar.
- Indicar a qué dispositivos o volúmenes acceder.

Ejemplo de uso: enviar un archivo por FTP a un servidor de la empresa.

---

## 4. ¿Qué es un Dataset?

En mainframe, un **dataset** es un archivo. Puede ser de dos tipos principales:

| Tipo  | Significado                              | Analogía moderna        |
|-------|-------------------------------------------|--------------------------|
| PS    | Secuencial (texto plano)                  | Un archivo `.txt`        |
| PO    | Particionado (con miembros internos)      | Una carpeta con archivos |

Los datasets pueden contener configuraciones, datos, código fuente, logs, etc.

---

## 5. ¿Qué es un Member?

Un **member** es un archivo individual contenido dentro de un dataset **particionado** (`PO` o `PDSE`). Cada uno puede tener código, configuraciones o instrucciones específicas.

Ejemplo:

- Dataset: `D752032.ISPF.ISPPROF`
  - Member: `ISPPROF`
  - Member: `PDFEDIT`
  - etc.

---

## 6. ¿Qué es un Job?

Un **job** es un trabajo definido con JCL. Tiene:

- Un nombre (como `D752032F`).
- Uno o más *steps* que indican qué hacer.
- Puede realizar tareas como FTP, ejecuciones de programas, etc.

Los jobs se crean con miembros de datasets que contienen instrucciones en JCL.

---

## 7. Navegación ISPF: Menús Comunes

- `3` - **Utilities**: acceder a herramientas como lista de datasets.
- `3.4` - **Dslist**: listar datasets con patrones (`D752032.*`).
- `2` - **Edit**: editar datasets o members.
- `1` - **View**: ver contenido sin editar.
- `4` - **Foreground**: ejecutar programas de forma interactiva.

---

## 8. Cómo entender la jerarquía

Usando términos modernos:

| Concepto mainframe | Equivalente moderno         | Ejemplo                                 |
|--------------------|-----------------------------|-----------------------------------------|
| Dataset (PO)       | Carpeta                     | `D752032.ISPF.ISPPROF`                  |
| Member             | Archivo dentro de carpeta   | `ISPPROF`, `PDFEDIT`, etc.              |
| Dataset (PS)       | Archivo simple              | `D752032.SPFLOG1.LIST`                  |
| Job                | Script ejecutable           | FTP definido con JCL en `ftpddonc`      |
| TSO                | Consola o terminal           | Shell o intérprete de comandos          |

---

## 9. Ejemplo práctico (real)

- Tu compañera creó un **member** llamado `ftpddonc` dentro de un dataset `INMO.JCL.EMISION`, que contiene un job para hacer FTP.
- Te dio los datos del **Project, Group, Type y Member** para que lo edites desde ISPF.
- Ejecutaste ese job y enviaste un archivo por FTP desde el mainframe a un servidor.
- Ese job ya venía con un nombre (`D752032F`) que ella eligió al crearlo.

---

## Glosario básico

| Término       | Definición simple                                                 |
|---------------|--------------------------------------------------------------------|
| **TSO**       | Consola interactiva del mainframe                                 |
| **ISPF**      | Interfaz de menús dentro de TSO                                   |
| **JCL**       | Lenguaje para definir trabajos (jobs)                             |
| **Dataset**   | Archivo o carpeta (puede ser PS o PO)                             |
| **PS**        | Dataset secuencial (archivo plano)                                |
| **PO**        | Dataset particionado (carpeta con members)                        |
| **Member**    | Archivo individual dentro de un dataset PO                        |
| **Job**       | Conjunto de instrucciones en JCL para ejecutar tareas             |
| **3.4**       | Opción de ISPF para ver datasets (Dslist)                         |
| **Project / Group / Type** | Campos usados en ISPF para ubicar datasets organizadamente |

---

## Roadmap de aprendizaje hecho hasta ahora

1. Entender qué es TSO y cómo ingresar.
2. Usar ISPF para navegar menús, editar y ver archivos.
3. Aprender qué es un dataset (y distinguir PS de PO).
4. Aprender qué es un member y cómo editarlo.
5. Ver cómo se compone un job en JCL.
6. Ejecutar un job real (FTP) y analizar sus partes.
7. Entender cómo otros crean jobs y los comparten (como el caso de tu compañera).
8. Navegar `3.4` para listar datasets y ver sus tipos (`PO`, `PS`) con F11.
9. Diferenciar entre ver, editar, ejecutar datasets y members según el menú de ISPF.

---

## Próximos pasos sugeridos

- Practicar creando tu propio dataset particionado (`PO`).
- Crear un nuevo member dentro y escribir un pequeño JCL (aunque no lo ejecutes).
- Ver cómo explorar el contenido de un member con `View` o `Edit`.
- Explorar la opción `Submit` para correr un job desde ISPF.
- Documentar tus propios ejemplos para el wiki.

---


