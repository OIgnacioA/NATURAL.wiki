Welcome to the NATURAL wiki!




📝 Tutorial: **Primer Programa en Natural con Subprogramas y Acumuladores**

Este primr ejemplo  basado en un ejemplo funcional que lee precios desde una vista, llama a un subprograma para acumularlos y luego muestra el total. Est\u00e1 dise\u00f1ado para principiantes en el lenguaje **Natural** y cubre muchos conceptos esenciales paso a paso.

---

# 🔧 1. Entorno de trabajo en NaturalONE

- Natural trabaja **siempre sobre un servidor**, local o remoto.
- **Siempre se debe guardar (`Save`) y luego ejecutar `STOW`** para que el objeto sea ejecutable.
- Todos los objetos deben estar en la **misma biblioteca (Library)** para que puedan interactuar entre sí

---

## 📁 2. Archivos involucrados

Dentro de la biblioteca `Principal`, se encuentran:

- `LEER-DAT.NSP` &rarr; programa principal
- `SUBPRACT.NSN` &rarr; subprograma
- `NCCRUISE.NSD` &rarr; vista (DDM usada en este ejemplo)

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

### Explicación paso a paso:

* `V-CONTRATO` es una vista de la tabla `NCCRUISE`, accediendo al campo `PRICE-2W`.
* `#PRECIO` y `#TOTAL` son variables locales.
* `READ (3)` realiza la lectura de tres registros de la vista, ordenados por `CRUISE-ID`.
* `CALLNAT` llama al subprograma pasando tres parámetros en orden:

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

### Explicación:

* `PARAMETER` define los datos que se reciben desde el programa principal.
* `#TOTAL-OUT` usa `BY VALUE RESULT`, lo que **permite devolver el valor modificado**.
* Si la opci\u00f3n es `'ADD '`, se suma el precio al total.
* Se imprime el valor recibido.

---

## ⚠️ 5. Comportamiento de Natural a tener en cuenta

* Las **variables locales** se reinician en cada llamada a un subprograma.
* Las **variables globales** (`GLOBAL USING`) requieren configuración especial para mantener estado y no siempre funcionan en NaturalONE.
* Los **parámetros deben coincidir en orden, tipo y longitud exactos**. Por ejemplo, si esper\u00e1s `A4`, deb\u00e9s pasar `'ADD '` y no `'ADD'`.
* **Nunca ejecutes el subprograma directamente**, siempre desde el programa principal.
* **Todos los objetos deben estar `STOW`eados** antes de ejecutar.
* **Todos deben vivir en la misma biblioteca**  para funcionar correctamente.

---

## ✅ 6. Resultado esperado

```text
VALORES:     1862.00
VALORES:     2052.00
VALORES:     2394.00
PRECIO TOTAL ACUMULADO:     6308.00
```

---

## 🎓 7. Conclusión

Este ejercicio muestra:

* Cómo usar `VIEW` para leer datos.
* Cómo llamar a un subprograma con `CALLNAT`.

```


