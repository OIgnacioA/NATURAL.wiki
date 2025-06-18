Welcome to the NATURAL wiki!


¡Claro! A continuación te dejo el mismo contenido convertido a formato **Markdown**, listo para que lo copies y pegues en una wiki de GitHub. Usa encabezados, código formateado, listas y secciones bien estructuradas:

````markdown
# 📝 Tutorial: Primer Programa en Natural con Subprogramas y Acumuladores

Este tutorial est\u00e1 basado en un ejemplo funcional que lee precios desde una vista, llama a un subprograma para acumularlos y luego muestra el total. Est\u00e1 dise\u00f1ado para principiantes en el lenguaje **Natural** y cubre muchos conceptos esenciales paso a paso.

---

## 🔧 1. Entorno de trabajo en NaturalONE

- Natural trabaja **siempre sobre un servidor**, local o remoto.
- **Siempre se debe guardar (`Save`) y luego ejecutar `STOW`** para que el objeto sea ejecutable.
- Todos los objetos deben estar en la **misma biblioteca (Library)** para que puedan interactuar entre s\u00ed.

---

## 📁 2. Archivos involucrados

Dentro de la biblioteca `CRUISE16`, se encuentran:

- `LEER-DAT.NSP` &rarr; programa principal
- `SUBPRACT.NSN` &rarr; subprograma
- `NCCRUISE.NSD` &rarr; vista (DDM)

---

## 🧠 3. Programa principal (`LEER-DAT`)

```natural
DEFINE DATA

LOCAL
  1 V-CONTRATO VIEW OF NCCRUISE
    2 PRICE-2W (P10.3)

  1 #PRECIO (N7.2)
  1 #TOTAL (N9.2)

END-DEFINE

MOVE 0 TO #TOTAL

READ (3) V-CONTRATO LOGICAL BY CRUISE-ID
  MOVE PRICE-2W TO #PRECIO
  CALLNAT 'SUBPRACT' 'ADD ' #PRECIO #TOTAL
END-READ

WRITE 'PRECIO TOTAL ACUMULADO:' #TOTAL
END
````

### Explicaci\u00f3n paso a paso:

* `V-CONTRATO` es una vista de la tabla `NCCRUISE`, accediendo al campo `PRICE-2W`.
* `#PRECIO` y `#TOTAL` son variables locales.
* `READ (3)` realiza la lectura de tres registros de la vista, ordenados por `CRUISE-ID`.
* `CALLNAT` llama al subprograma pasando tres par\u00e1metros en orden:

  1. La opci\u00f3n `'ADD '` (rellenada a A4).
  2. El precio.
  3. El acumulador.
* Al final, se imprime el total acumulado.

---

## 🧩 4. Subprograma (`SUBPRACT`)

```natural
DEFINE DATA

PARAMETER
  1 #OPCION (A4)
  1 #PRECIO-IN (N7.2)
  1 #TOTAL-OUT (N9.2) BY VALUE RESULT

END-DEFINE

IF #OPCION = 'ADD'
  WRITE 'VALORES: ' #PRECIO-IN
  ADD #PRECIO-IN TO #TOTAL-OUT
END-IF

END
```

### Explicaci\u00f3n:

* `PARAMETER` define los datos que se reciben desde el programa principal.
* `#TOTAL-OUT` usa `BY VALUE RESULT`, lo que **permite devolver el valor modificado**.
* Si la opci\u00f3n es `'ADD '`, se suma el precio al total.
* Se imprime el valor recibido.

---

## ⚠️ 5. Comportamiento de Natural a tener en cuenta

* Las **variables locales** se reinician en cada llamada a un subprograma.
* Las **variables globales** (`GLOBAL USING`) requieren configuraci\u00f3n especial para mantener estado y no siempre funcionan en NaturalONE.
* Los **par\u00e1metros deben coincidir en orden, tipo y longitud exactos**. Por ejemplo, si esper\u00e1s `A4`, deb\u00e9s pasar `'ADD '` y no `'ADD'`.
* **Nunca ejecutes el subprograma directamente**, siempre desde el programa principal.
* **Todos los objetos deben estar `STOW`eados** antes de ejecutar.
* **Todos deben vivir en la misma biblioteca** (ej: `CRUISE16`) para funcionar correctamente.

---

## ✅ 6. Resultado esperado

```text
VALORES:     1862.00
VALORES:     2052.00
VALORES:     2394.00
PRECIO TOTAL ACUMULADO:     6308.00
```

---

## 🎓 7. Conclusi\u00f3n

Este ejercicio muestra:

* C\u00f3mo usar `VIEW` para leer datos.
* C\u00f3mo llamar a un subprograma con `CALLNAT`.
* C\u00f3mo acumular valores con `BY VALUE RESULT`.
* C\u00f3mo estructurar correctamente un proyecto NaturalONE.

Este ejemplo sirve como una excelente base para programas m\u00e1s complejos con submen\u00fas, validaciones y reglas de negocio.

---

```

¿Querés que lo convierta también a un archivo `.md` descargable o lo suba como PR o issue a un repositorio si me das el enlace?
```

