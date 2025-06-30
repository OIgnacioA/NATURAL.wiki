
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

```
Project . . . : INMO  
Group . . . . : JCL  
Type  . . . . : EMISION  
Member . . . : FTPDDONC  
```

3. Ver y editar el contenido JCL del job:

```jcl
//D752032F JOB NACHO,CLASS=K,MSGCLASS=T
//STEP20    EXEC PGM=FTP,REGION=4096K,
//          PARM='DONCIC.TEST.ARBA.GOV.AR (EXIT TIMEOUT 90'
//*         PARM='TYSON.ARBA.GOV.AR (EXIT TIMEOUT 120'
//* Comentá el servidor que no se usará (test o desarrollo)

//SYSMDUMP  DD SYSOUT=*
//SYSPRINT  DD SYSOUT=*
//OUTPUT    DD SYSOUT=*
//INPUT     DD *
operemi operemi
LOCSITE SBD=(IBM-1145,ISO8859-1)
SENDSITE
CD /operemi/PDF/AUT
BIN
PUT 'POOL.EMI.RU20252.CO' PDFAUT_20252.CO
QUIT
/*
```

4. Usar el comando `SUB` para enviar el job.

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

```
Dsname Level  . . . : SISTE.AUT.RECGEN.NOBUEN.TXT  
Volume serial . . . : PROTE2  
```

3. Acciones disponibles:
   - `D` → Delete
   - `B` → Browse (ver contenido)
   - `C` → Catalogar (si no está registrado)
   - Dentro de Browse, escribir `BOTTOM` para ir al final del archivo

4. Activar confirmación:
   - Marcar con `/` la opción `Confirm Data Set Delete`

---

## 📥 TAREA 3: Copiar datos desde cinta o dataset con ICETOOL

**Objetivo:** Usar un job que copia datos desde un archivo de entrada a uno de salida, modificando longitud de registros, ubicación y nombre.

### ▶️ Pasos

1. Ir a:
   - `P` → PDF
   - `2` → Edit
   - Member: `TAPEASIS`

2. Modificar el JCL:

```jcl
//D752657T JOB RSS,CLASS=K,MSGCLASS=L,REGION=4096K
// JCLLIB ORDER=(USER.PROCBTC)
//*
//PAS010 EXEC PGM=ICETOOL
//TOOLMSG DD SYSOUT=*
//DFSMSG  DD SYSOUT=*
//SYSUT1  DD DSN=TAPEASIS.ARCHIVO.ENTRADA,
//         DISP=OLD,UNIT=3390,VOL=SER=MANTOC
//*        DISP=OLD,UNIT=RTVTS
//SYSUT2  DD DSN=SISTE.SALIDA.TXT,
//         UNIT=3390,VOL=SER=PROTE2,
//         DCB=(LRECL=7566,RECFM=FB),
//         SPACE=(CYL,(950,1),RLSE),DISP=(,CATLG)
//SORTWK01 DD UNIT=3390,VOL=SER=PROTE3,SPACE=(CYL,900)
```

3. Modificar la sección de control:

```jcl
//CON1CNTL DD *
  OUTFIL FNAMES=SYSUT2,
  BUILD=(1:1,7566)
/*
```

---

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

---

## 🏁 Fin del documento

Autor: Sehent  
Fecha: 30/06/2025  
Uso interno - Capacitación en TSO/ISPF y JCL
