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

