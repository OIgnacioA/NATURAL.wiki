
# 🧠 Tareas básicas en TSO/ISPF usando JCL

Este documento resume tres tareas que se pueden realizar en el entorno de z/OS utilizando TSO/ISPF y el lenguaje JCL. Las tareas incluyen:

1. Realizar una transferencia FTP desde el host a un servidor.
2. Borrar datasets que resultaron de ejecuciones fallidas.
3. Copiar archivos utilizando ICETOOL, incluyendo tratamiento de datos tipo TAPE.

---

## 📌 TAREA 1: Enviar archivo vía FTP desde el mainframe

**Objetivo:** Usar un member ya preparado para realizar una transferencia FTP desde el mainframe a un servidor externo.

### ▶️ Pasos

1. Desde el menú principal, ingresar a:
   - `P` → PDF (Program Development Facility)
   - `2` → Edit

2. Completar en el panel de edición:

![image](https://github.com/user-attachments/assets/ac375fcd-7955-48fb-9f7e-323ea77f9869)

3. Ver y editar el contenido JCL del job: se comenta "/*"  el servidor que no se va a utilizar. y se tiene en cuenta su susario y contraseña. (Linea 12)

![image](https://github.com/user-attachments/assets/3079814e-33be-4e9f-a66d-7430e586cd97)

4. Usar el comando `SUB` para enviar el job.

En la linea 15 la direccion de entrega, debajo el nombre del archivo entre comillas simples, y luego a un espacio el nombre que se le quiere dar.

![image](https://github.com/user-attachments/assets/fbb516aa-1a7d-4765-9750-5b7996ca77d3)

5. Verificar el resultado:
   - Desde el menú principal: `SD.ST`
   - Buscar `D752032F`
   - `S` → ver resumen
   - `SJ` → ver JCL

---

## 🧹 TAREA 2: Borrar un dataset fallido

**Objetivo:** Buscar un archivo generado por una corrida fallida y eliminarlo.

### ▶️ Pasos

1. Desde ISPF, ingresar a:
   - `P` → PDF
   - `3` → Utilities
   - `4` → Dslist (3.4)

2. Completar:

Nombre del Archivo, y volumen donde está alojado.

![image](https://github.com/user-attachments/assets/6126ef7c-14c9-4c3b-9e5e-85b99d23034f)

3. Acciones disponibles:
   - `D` → Delete
   - `B` → Browse (ver contenido)
   - `C` → Catalogar (si no está registrado)
   - Dentro de Browse, escribir `BOTTOM` para ir al final del archivo

aqui se aplica la D para borrarlo: 

![image](https://github.com/user-attachments/assets/5eadd87c-87f9-44e5-9648-b1feba84db36)

---

## 📥 TAREA 3: Copiar datos desde cinta o dataset con ICETOOL

**Objetivo:** Usar un job que copia datos desde un archivo de entrada a uno de salida, modificando longitud de registros, ubicación y nombre.

### ▶️ Pasos

1. Ir a:
   - `P` → PDF
   - `2` → Edit
   - Member: `TAPEASIS`

2. Modificar el JCL:

![image](https://github.com/user-attachments/assets/9fbc7716-22a1-4904-b6ae-449ae4618c20)

3. Modificar la sección de control:

![image](https://github.com/user-attachments/assets/d58c348b-d99c-4220-b565-53cf89481e0a)

### En naranja, la primer linea se comenta y descomenta la segunda.

Un archivo puede estar guardado en un disco (rápido, de acceso aleatorio) o en una cinta (lento, de acceso secuencial, usado para backups o archivos muy grandes).
La Solución en JCL: Se usa el parámetro UNIT para decirle al sistema qué tipo de dispositivo usar.
UNIT=3390: Indica que el archivo está en un disco (DASD - Direct Access Storage Device).
UNIT=RTVTS: Indica que el archivo está en una cinta (en este caso, un Sistema de Cintas Virtuales).
La Acción (Comentar/Descomentar): El JCL de la imagen está preparado para ambos casos. Al comentar una línea y descomentar la otra, simplemente estás seleccionando la fuente del archivo de entrada (SYSUT1): ¿lo leemos del disco o de la cinta?
La idea principal: Tienes que decirle al sistema operativo si debe buscar un "disco duro" (UNIT=3390) o una "unidad de cinta" (UNIT=RTVTS) para encontrar tu fichero.

### # Para leer un archivo que sabes que está en un disco (ej. MANTOC):
Dejas el JCL tal y como está en la imagen. La línea con UNIT=3390 está activa y la de UNIT=RTVTS está comentada.
### # Para leer el mismo archivo si te lo han pasado a una cinta (Tape):
Comentas las dos líneas que definen el SYSUT1 de disco.

### En rosa, despues de DSN el nuevo nombre que se le quiera poner

![image](https://github.com/user-attachments/assets/59c393b2-9278-4fb5-a9a0-37499028cbea)

### Ahi en SYSUT2, en rojo se especifica el volumen logico  (del almacenamiento) donde se quiere dejar el archivo, ponele PROTE2

## 📘 Glosario

| Término        | Significado                                                                 |
|----------------|------------------------------------------------------------------------------|
| **TSO**        | Consola de acceso al sistema z/OS                                            |
| **ISPF**       | Interfaz de menús en TSO                                                     |
| **JCL**        | Lenguaje para controlar ejecución de jobs en mainframe                      |
| **Dataset**    | Archivo del sistema. Puede ser secuencial (PS) o particionado (PO)          |
| **Member**     | "Archivo interno" dentro de un dataset particionado                         |
| **Volume**     | Identificador físico o lógico del dispositivo de almacenamiento              |
| **LRECL**      | Longitud lógica del registro (cuántos caracteres ocupa cada línea)           |
| **RECFM**      | Formato del registro (ej: FB = Fixed Block)                                 |
| **ICETOOL**    | Utilidad para ordenar, copiar y procesar archivos en JCL                    |
| **FTP BIN**    | Permite transferencia binaria (no texto)                                    |

---

## 💡 Tips útiles

- `BIN`: activa modo binario en comandos FTP, esencial para archivos que no son texto plano.
- `BOTTOM`: al escribirlo en modo Browse, te lleva al final del archivo.
- `I n`: inserta `n` líneas nuevas al editar un JCL (`I 5` inserta 5 líneas).
- `SUB`: ejecuta (envía) el job una vez editado.
- `SJ`: ver el JCL original del job ya ejecutado desde el visor de jobs.
- `3.4`: abre el *Data Set List Utility* para buscar datasets.
- `D`: borra un dataset desde el listado.
- `B`: visualiza un dataset (modo lectura).
- `C`: cataloga un dataset.
- `/ Confirm Data Set Delete`: activa confirmación antes de borrar.

