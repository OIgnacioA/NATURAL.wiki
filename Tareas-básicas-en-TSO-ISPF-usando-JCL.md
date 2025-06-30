<html>
<body>
<!--StartFragment--><html><head></head><body><p>¡Perfecto, Sehent! A continuación te dejo el contenido completo en <strong>formato Markdown (<code inline="">.md</code>)</strong> para que lo pegues directamente en tu wiki de GitHub. Incluye:</p>
<ol>
<li>
<p>Las <strong>3 tareas</strong> que aprendiste a realizar en TSO/ISPF usando JCL.</p>
</li>
<li>
<p>Un glosario básico.</p>
</li>
<li>
<p>Una sección de <strong>tips útiles</strong> de uso diario.</p>
</li>
<li>
<p>Formato visual claro y comentado.</p>
</li>
</ol>
<hr>
<pre><code class="language-markdown"># 🧠 Tareas básicas en TSO/ISPF usando JCL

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

</code></pre>
<p>Project . . . : INMO<br>
Group . . . . : JCL<br>
Type  . . . . : EMISION<br>
Member . . . : FTPDDONC</p>
<pre><code>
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
operemi operemi                  ← usuario y contraseña
LOCSITE SBD=(IBM-1145,ISO8859-1)
SENDSITE
CD /operemi/PDF/AUT
BIN                             ← activa modo binario (archivos no-texto)
PUT 'POOL.EMI.RU20252.CO' PDFAUT_20252.CO
QUIT
/*
</code></pre>
<ol start="4">
<li>
<p>Usar el comando <code inline="">SUB</code> para enviar el job.</p>
</li>
<li>
<p>Verificar el resultado:</p>
<ul>
<li>
<p>Desde el menú principal: <code inline="">SD.ST</code></p>
</li>
<li>
<p>Buscar <code inline="">D752032F</code></p>
</li>
<li>
<p><code inline="">S</code> → ver resumen</p>
</li>
<li>
<p><code inline="">SJ</code> → ver JCL</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>🧹 TAREA 2: Borrar un dataset fallido</h2>
<p><strong>Objetivo:</strong> Buscar un archivo generado por una corrida fallida y eliminarlo.</p>
<h3>▶️ Pasos</h3>
<ol>
<li>
<p>Desde ISPF, ingresar a:</p>
<ul>
<li>
<p><code inline="">P</code> → PDF</p>
</li>
<li>
<p><code inline="">3</code> → Utilities</p>
</li>
<li>
<p><code inline="">4</code> → Dslist (3.4)</p>
</li>
</ul>
</li>
<li>
<p>Completar:</p>
</li>
</ol>
<pre><code>Dsname Level  . . . : SISTE.AUT.RECGEN.NOBUEN.TXT  
Volume serial . . . : PROTE2  
</code></pre>
<ol start="3">
<li>
<p>Acciones disponibles:</p>
<ul>
<li>
<p><code inline="">D</code> → Delete</p>
</li>
<li>
<p><code inline="">B</code> → Browse (ver contenido)</p>
</li>
<li>
<p><code inline="">C</code> → Catalogar (si no está registrado)</p>
</li>
<li>
<p>Dentro de Browse, escribir <code inline="">BOTTOM</code> para ir al final del archivo</p>
</li>
</ul>
</li>
<li>
<p>Activar confirmación:</p>
<ul>
<li>
<p>Marcar con <code inline="">/</code> la opción <code inline="">Confirm Data Set Delete</code></p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>📥 TAREA 3: Copiar datos desde cinta o dataset con ICETOOL</h2>
<p><strong>Objetivo:</strong> Usar un job que copia datos desde un archivo de entrada a uno de salida, modificando longitud de registros, ubicación y nombre.</p>
<h3>▶️ Pasos</h3>
<ol>
<li>
<p>Ir a:</p>
<ul>
<li>
<p><code inline="">P</code> → PDF</p>
</li>
<li>
<p><code inline="">2</code> → Edit</p>
</li>
<li>
<p>Member: <code inline="">TAPEASIS</code></p>
</li>
</ul>
</li>
<li>
<p>Modificar el JCL:</p>
</li>
</ol>
<pre><code class="language-jcl">//D752657T JOB RSS,CLASS=K,MSGCLASS=L,REGION=4096K
// JCLLIB ORDER=(USER.PROCBTC)
//*
//PAS010 EXEC PGM=ICETOOL
//TOOLMSG DD SYSOUT=*
//DFSMSG  DD SYSOUT=*
//SYSUT1  DD DSN=TAPEASIS.ARCHIVO.ENTRADA,
//         DISP=OLD,UNIT=3390,VOL=SER=MANTOC
//*        DISP=OLD,UNIT=RTVTS                 ← descomentar si es cinta
//SYSUT2  DD DSN=SISTE.SALIDA.TXT,
//         UNIT=3390,VOL=SER=PROTE2,
//         DCB=(LRECL=7566,RECFM=FB),
//         SPACE=(CYL,(950,1),RLSE),DISP=(,CATLG)
//SORTWK01 DD UNIT=3390,VOL=SER=PROTE3,SPACE=(CYL,900)
</code></pre>
<ol start="3">
<li>
<p>Modificar la sección de control:</p>
</li>
</ol>
<pre><code class="language-jcl">//CON1CNTL DD *
  OUTFIL FNAMES=SYSUT2,
  BUILD=(1:1,7566)          ← reemplazar el 43 original
/*
</code></pre>
<blockquote>
<p><code inline="">LRECL=7566</code> define la longitud fija de cada línea (registro) en el archivo.</p>
</blockquote>
<hr>
<h2>📘 Glosario</h2>

Término | Significado
-- | --
TSO | Consola de acceso al sistema z/OS
ISPF | Interfaz de menús en TSO
JCL | Lenguaje para controlar ejecución de jobs en mainframe
Dataset | Archivo del sistema. Puede ser secuencial (PS) o particionado (PO)
Member | "Archivo interno" dentro de un dataset particionado
Volume | Identificador físico o lógico del dispositivo de almacenamiento
LRECL | Longitud lógica del registro (cuántos caracteres ocupa cada línea)
RECFM | Formato del registro (ej: FB = Fixed Block)
ICETOOL | Utilidad para ordenar, copiar y procesar archivos en JCL
FTP BIN | Permite transferencia binaria (no texto)


<hr>
<h2>💡 Tips útiles</h2>
<ul>
<li>
<p><code inline="">BIN</code>: activa modo binario en comandos FTP, esencial para archivos que no son texto plano.</p>
</li>
<li>
<p><code inline="">BOTTOM</code>: al escribirlo en modo Browse, te lleva al final del archivo.</p>
</li>
<li>
<p><code inline="">I 5</code>: inserta 5 líneas en un job para que puedas escribir.</p>
</li>
<li>
<p><code inline="">SUB</code>: ejecuta (envía) el job una vez editado.</p>
</li>
<li>
<p><code inline="">SJ</code>: ver el JCL original del job ya ejecutado desde el visor de jobs.</p>
</li>
<li>
<p><code inline="">3.4</code>: abre el <em>Data Set List Utility</em> para buscar datasets.</p>
</li>
<li>
<p><code inline="">D</code>: borra un dataset desde el listado.</p>
</li>
<li>
<p><code inline="">B</code>: visualiza un dataset (modo lectura).</p>
</li>
</ul>
<hr>
<h2>🏁 Fin del documento</h2>
<p>Autor: Sehent<br>
Fecha: Junio 2025<br>
Uso interno - Capacitación en TSO/ISPF y JCL</p>
<pre><code>
---

¿Querés que te lo entregue como archivo `.md` descargable también?
</code></pre></body></html><!--EndFragment-->
</body>
</html>
