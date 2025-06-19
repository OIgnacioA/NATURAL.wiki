
## 🧩 ¿Qué es un FILE en Natural?

Un FILE en Natural representa una estructura de datos almacenada en la base de datos Adabas. Es similar a una "tabla" en bases de datos relacionales, pero con su propia lógica.

Cada FILE tiene asociado un **DDM (Data Definition Module)**, que actúa como un puente entre el archivo físico y los programas Natural. Los programadores trabajan con los DDMs, no modifican los FILEs directamente.

---

## 📤 ¿Qué pasa cuando un programa necesita más datos?

A veces, un programa necesita acceder a campos nuevos o repetibles (por ejemplo, cuotas adicionales, pagos, etc.) que no están definidos aún en el FILE. En ese caso, el programador:

1. **Solicita al equipo DBA una modificación del FILE.**
2. Proporciona una estructura con los nuevos campos requeridos.
3. Espera la validación y creación de la estructura por parte de DBA.
4. Una vez actualizada, utiliza el DDM correspondiente para acceder a esos datos.

---

## 🔁 ¿Qué es un PERIÓDICO?

Un **periódico** en Natural es una estructura de campos repetibles, similar a un **array de objetos** en otros lenguajes como Java.

### Ejemplo de definición periódica (solicitud a DBA):

```plain
P PERIOD-CUOTAS-EMI-AD (50)
  2 N-ANIO-EMI-AD              N 4,0
  2 N-CUOTA-EMI-AD             N 2,0
  2 N-EMI-IMPORTE-ADICIONAL    N 12,2
  2 N-USO-EMI-DBA1             A 1
  2 N-USO-EMI-DBA2             N 1
````

* `P`: indica que es un grupo periódico.
* `(50)`: la cantidad máxima de repeticiones sugeridas. Esta cifra es solo **documentativa**.
* Los campos `N-USO-EMI-DBA#` son "campos sin uso", espacios reservados para futuras ampliaciones.

---

## ⚠️ Importante: el control lo hace el programa

Aunque se declare `(50)` como cantidad máxima de repeticiones, **es el programa Natural el que debe respetar ese límite**. La base de datos no lo impide automáticamente.

---

## 📥 ¿Qué hace DBA con la solicitud?

Cuando DBA recibe la estructura:

1. Evalúa si la modificación es válida.
2. Modifica el FILE real en Adabas.
3. Genera o actualiza el **DDM** correspondiente.
4. Informa al equipo que la estructura está lista para usarse.

---

## 🔎 ¿Cómo ve el programador el nuevo DDM?

Desde NaturalONE:

1. Se mapea al entorno del servidor.
2. Busca el DDM en la vista `Natural Resources`.
3. Lo usa en el programa mediante `DEFINE DATA`:

```natural
DEFINE DATA LOCAL
  1 CUOTAS VIEW OF PERIOD-CUOTAS-EMI-AD
    2 N-ANIO-EMI-AD
    2 N-CUOTA-EMI-AD
END-DEFINE
```

---

## 🛠️ Buenas prácticas al solicitar cambios

* Incluir campos "sin uso" de distintos tipos (alfanuméricos y numéricos).
* Documentar brevemente la descripción de cada campo.
* Validar que los nombres cumplan el estándar.
* Evitar romper la compresión del registro superando la cantidad máxima de repeticiones.

---

## ✅ En resumen

Cuando un programa necesita campos nuevos:

1. Se analiza qué estructura adicional se necesita.
2. Se redacta la solicitud para DBA en formato técnico.
3. Se espera confirmación y creación de la estructura.
4. Se actualiza el DDM y se programa con los nuevos datos.

---

Este procedimiento garantiza un trabajo coordinado entre desarrollo y DBA, manteniendo la integridad de la base de datos y asegurando que los programas accedan correctamente a la información.

```
