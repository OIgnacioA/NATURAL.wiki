```natural
DEFINE DATA
  LOCAL
    1 V-CONTRATO VIEW OF NCCRUISE
      2 CRUISE-ID (N8)
      2 DESTINATION-HARBOR (A20)
END-DEFINE

READ (5) V-CONTRATO LOGICAL BY V-CONTRATO.CRUISE-ID

  PERFORM MOSTRAR-PUERTO

  SKIP 1

END-READ

END

DEFINE SUBROUTINE MOSTRAR-PUERTO
  WRITE 'PUERTO DESTINO: ' V-CONTRATO.DESTINATION-HARBOR
END-SUBROUTINE



```
## 🧠 Conceptos usados en este programa

### 1. `DEFINE DATA LOCAL`

* Sección donde se **declaran variables locales** que el programa va a usar.
* En este caso se usa una **`VIEW`** (vista) para acceder a una tabla (o DDM) llamada `NCCRUISE`.

```natural
1 V-CONTRATO VIEW OF NCCRUISE
  2 CRUISE-ID (N8)
  2 DESTINATION-HARBOR (A20)
```

Esto significa que vamos a leer datos de la tabla `NCCRUISE`, en particular:

* `CRUISE-ID`: un número de 8 dígitos.
* `DESTINATION-HARBOR`: un texto de hasta 20 caracteres (el puerto destino del crucero).

---

### 2. `READ (5) ... LOGICAL BY ...`

* Este es un **bucle de lectura** que recorre 5 registros (filas) de la tabla.
* Se usa `LOGICAL BY CRUISE-ID` para leerlos **ordenados por ese campo**.

```natural
READ (5) V-CONTRATO LOGICAL BY V-CONTRATO.CRUISE-ID
```

---

### 3. `PERFORM MOSTRAR-PUERTO`

* `PERFORM` ejecuta una **subrutina interna**, que se define más abajo.
* Esto es útil para **evitar repetir c\u00f3digo** y tenerlo más ordenado.

---

### 4. `SKIP 1`

* Es una orden de **salto de l\u00ednea** en la salida por pantalla.
* Separa cada resultado con una l\u00ednea en blanco.

---

### 5. `DEFINE SUBROUTINE` ... `END-SUBROUTINE`

* Ac\u00e1 definimos la **subrutina interna** llamada `MOSTRAR-PUERTO`.

```natural
DEFINE SUBROUTINE MOSTRAR-PUERTO
  WRITE 'PUERTO DESTINO: ' V-CONTRATO.DESTINATION-HARBOR
END-SUBROUTINE
```

* Esta subrutina **imprime el nombre del puerto destino** que se est\u00e1 leyendo en ese momento.
* Al llamarla con `PERFORM`, accede directamente al valor del registro actual del `READ`.

---

## 🧾 ¿Qu\u00e9 hace este programa?

1. Lee 5 cruceros ordenados por su `CRUISE-ID`.
2. Por cada uno, **llama a la subrutina** para imprimir el `DESTINATION-HARBOR`.
3. Deja una l\u00ednea en blanco entre cada salida.

---

## 📌 Resultado esperado (ejemplo ficticio)

```
PUERTO DESTINO: Barcelona

PUERTO DESTINO: Miami

PUERTO DESTINO: Lisboa

PUERTO DESTINO: Sydney

PUERTO DESTINO: Buenos Aires
```

---

### ✅ Ventajas de usar `PERFORM` y subrutinas internas

* Te permite **organizar mejor tu c\u00f3digo**.
* Evita repetir bloques de `WRITE`, validaciones, etc.
* Es m\u00e1s **legible y mantenible**.

