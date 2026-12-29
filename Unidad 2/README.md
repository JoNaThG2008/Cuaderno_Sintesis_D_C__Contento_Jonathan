# 📘 Unidad 2 – Diseño de Circuitos
## Introducción

En esta unidad se estudian diferentes técnicas utilizadas en el diseño de circuitos digitales. Se comienza con los sistemas de selección y codificación de datos (multiplexores, demultiplexores, codificadores y decodificadores). Posteriormente, se aborda la lógica secuencial, que permite almacenar información y controlar el comportamiento de un circuito mediante señales de reloj y estados internos.

A lo largo de las semanas se desarrollan conceptos teóricos y ejercicios prácticos para comprender cómo funcionan estos circuitos, cómo se representan mediante tablas y diagramas, y cómo se aplican en el diseño de sistemas digitales.

> 🔎 **VERIFICAR:** Contrastar los temas, las prácticas y las evidencias de esta unidad con el sílabo oficial. Esta versión todavía no se ha comparado con él.

---

## 📚 Índice de contenidos
</details>
<a id="semana-5"></a>
<details>
<summary><strong>🔵 SEMANA 5: Selección y codificación de datos</strong></summary>
<br>

### 📌 Información general

| Campo | Detalle |
|:---|:---|
| **Tema** | Multiplexores, demultiplexores, codificadores, decodificadores y displays de siete segmentos. |
| **Práctica** | APE 005 – Codificación, decodificación y encaminamiento de datos. |
| **Objetivos** | **O1:** montar un circuito que codifique la tecla presionada (74LS148) y la muestre en un display (74LS47), verificando cada etapa. **O2:** simular el 74LS138 como demultiplexor y el 74LS153 para implementar una función y un selector de cuatro fuentes. |
| **Estado** | ✅ Desarrollada (montaje físico y simulación). |

> 🔎 **VERIFICAR:** El reporte de la APE 005 la ubica en la **Unidad 1**, aunque corresponde a la semana 5. Confirmar en el sílabo en qué unidad debe registrarse.

---

### 1. 📖 Síntesis teórica

#### 1.1. Multiplexores (MUX)

Un multiplexor es un circuito combinacional que selecciona una de varias entradas de datos y la transmite hacia una única salida. La selección se realiza mediante líneas de control llamadas selectores.

- Posee varias entradas de datos y una sola salida.
- Utiliza líneas selectoras para determinar qué entrada se transmite.
- La cantidad de entradas depende del número de selectores:

```text
N = 2^n

N = cantidad de entradas de datos
n = cantidad de selectores
```

**Ejemplo: multiplexor 4:1** (entradas I0 a I3, selectores S1 y S0, salida Y)

| S1 | S0 | Y |
|:---:|:---:|:---:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

```text
Y = (NOT S1 AND NOT S0 AND I0)
 OR (NOT S1 AND S0 AND I1)
 OR (S1 AND NOT S0 AND I2)
 OR (S1 AND S0 AND I3)
```

#### 1.2. Demultiplexores (DEMUX)

Un demultiplexor es un circuito combinacional que recibe una única entrada de datos y la dirige hacia una de varias salidas, según los selectores. Realiza la función inversa del multiplexor en cuanto a la distribución de datos.

**Ejemplo: demultiplexor 1:4** (con salidas activas en alto)

| S1 | S0 | Y0 | Y1 | Y2 | Y3 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | D | 0 | 0 | 0 |
| 0 | 1 | 0 | D | 0 | 0 |
| 1 | 0 | 0 | 0 | D | 0 |
| 1 | 1 | 0 | 0 | 0 | D |

```text
Y0 = D AND NOT S1 AND NOT S0
Y1 = D AND NOT S1 AND S0
Y2 = D AND S1 AND NOT S0
Y3 = D AND S1 AND S0
```

#### 1.3. Codificadores

Un codificador es un circuito combinacional que convierte una entrada activa en un código binario con menos líneas. Por ejemplo, convierte la pulsación de una tecla en el número binario que la identifica.

- Tiene varias entradas y un conjunto reducido de salidas.
- A cada entrada le corresponde un código binario específico.
- Un codificador básico supone que solo una entrada está activa a la vez.
- Un codificador con prioridad resuelve el caso de varias entradas activas.

**Ejemplo: codificador 4:2**

| D3 | D2 | D1 | D0 | Y1 | Y0 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

```text
Y1 = D2 OR D3
Y0 = D1 OR D3
```

> ⚠️ **REVISAR:** Estas ecuaciones solo valen con **exactamente una** entrada activa. "Ninguna entrada" y "D0 activa" dan la misma salida (00); para distinguirlas se usa una señal de validez:
>
> ```text
> V = D0 OR D1 OR D2 OR D3
> ```

#### 1.4. Decodificadores

Un decodificador es un circuito combinacional que recibe un código binario y activa la salida que corresponde a esa combinación.

- Tiene entradas binarias y varias salidas.
- En cada combinación válida se activa una sola salida (en los decodificadores de línea).
- Las salidas pueden ser activas en alto o en bajo, según el circuito.

**Ejemplo: decodificador 2:4** (salidas activas en alto)

| A | B | Y0 | Y1 | Y2 | Y3 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

```text
Y0 = NOT A AND NOT B
Y1 = NOT A AND B
Y2 = A AND NOT B
Y3 = A AND B
```

#### 1.5. Displays de siete segmentos

Es un dispositivo de visualización que representa números mediante siete segmentos luminosos, identificados con las letras `a`, `b`, `c`, `d`, `e`, `f` y `g`. Un decodificador BCD a siete segmentos convierte una entrada binaria de cuatro bits en las señales necesarias para mostrar los dígitos decimales del 0 al 9.

| Tipo de display | Terminal común | El segmento se enciende con |
|:---|:---|:---:|
| Cátodo común | Tierra (GND) | 1 lógico |
| Ánodo común | Alimentación (+5 V) | 0 lógico |

> Cada segmento necesita una resistencia limitadora de corriente.

**Tabla para cátodo común** (1 = segmento encendido)

| Número | a | b | c | d | e | f | g |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

#### 1.6. Implementación de funciones con multiplexores

Para implementar una función booleana, las variables se conectan a los selectores y en las entradas de datos se colocan los valores de la tabla de verdad. El ejemplo se desarrolla en la sección de ejercicios.

---

### 2. 🧪 Actividad práctica APE 005

**Título:** Codificación, decodificación y encaminamiento de datos.

Se aplicó la estrategia de **diseño verificado antes de implementado**: primero se simuló y después se montó por etapas, comprobando cada una antes de continuar. El montaje se alimentó con los 5 V de una placa Arduino UNO.

#### 2.1. Componentes del montaje físico

| Cant. | Componente | Función |
|:---:|:---|:---|
| 1 | 74LS148 | Codificador de prioridad 8 a 3 (activo en bajo). |
| 1 | 74LS04 | Inversores (se usaron dos). |
| 1 | 74LS47 | Decodificador BCD a siete segmentos. |
| 1 | Display de ánodo común | Visualización del dígito. |
| 4 | Pulsadores | Teclas T0 a T3. |
| 1 | LED | Indicador de tecla presionada. |
| 4 / 7 / 1 | Resistencias de 10 kΩ / 330 Ω / 470 Ω | Entradas, segmentos y LED indicador. |

```mermaid
flowchart LR
    T["Teclas T0 a T3"] --> E["74LS148<br>Codificador"]
    E --> I["74LS04<br>Inversores"]
    I --> D["74LS47<br>Decodificador"]
    D --> S["Display<br>ánodo común"]
    E -- "GS'" --> L["LED tecla"]
```

![Esquemático de la Hoja 1](imagenes/ape05-esquema-hoja1.png)

#### 2.2. Parte A: alimentación

| Integrado | Pin VCC | Pin GND | Tensión medida (V) |
|:---|:---:|:---:|:---:|
| 74LS148 | 16 | 8 | 5 |
| 74LS04 | 14 | 7 | 5 |
| 74LS47 | 16 | 8 | 5 |

#### 2.3. Parte B: decodificador 74LS47 y display

Las entradas C y D se conectaron a GND, y LT' y RBI' a +5 V. Con LT' en GND se probaron todos los segmentos.

| B (pin 1) | A (pin 7) | Dígito predicho | Dígito observado |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 2 | 2 |
| 1 | 1 | 3 | 3 |

#### 2.4. Parte C: codificador 74LS148

EI' se conectó a GND y las entradas sin usar (I4' a I7') a +5 V.

| Tecla | A1' A0' predicha | A1' A0' medida | LED "tecla" |
|:---|:---:|:---:|:---:|
| Ninguna | 11 | 11 | Apagado |
| T0 | 11 | 11 | Encendido |
| T1 | 10 | 10 | Encendido |
| T2 | 01 | 01 | Encendido |
| T3 | 00 | 00 | Encendido |
| T1 y T3 juntas | 00 | 00 | Encendido |

#### 2.5. Parte D: integración

| Tecla | A1 A0 tras 74LS04 | Dígito predicho | Dígito observado | LED "tecla" |
|:---|:---:|:---:|:---:|:---:|
| Ninguna | 00 | 0 | 0 | Apagado |
| T0 | 00 | 0 | 0 | Encendido |
| T1 | 01 | 1 | 1 | Encendido |
| T2 | 10 | 2 | 2 | Encendido |
| T3 | 11 | 3 | 3 | Encendido |
| T1 y T3 juntas | 11 | 3 | 3 | Encendido |
| T0 y T2 juntas | 10 | 2 | 2 | Encendido |

La salida `GS'` distingue "ninguna tecla" de "T0": ambas muestran 0, pero solo con T0 se enciende el LED.

**Fotografías del montaje con distintas teclas presionadas:**

| | |
|:---:|:---:|
| <img src="imagenes/ape05-montaje-1.jpg" alt="Montaje físico, prueba 1" width="320"> | <img src="imagenes/ape05-montaje-2.jpg" alt="Montaje físico, prueba 2" width="320"> |
| <img src="imagenes/ape05-montaje-3.jpg" alt="Montaje físico, prueba 3" width="320"> | <img src="imagenes/ape05-montaje-4.jpg" alt="Montaje físico, prueba 4" width="320"> |

#### 2.6. Parte E: demultiplexor con 74LS138 (simulación)

**Conexiones:** A0 al pin 1 y A1 al pin 2; C (pin 3) y G2B' (pin 5) a GND; `GS'` a G2A' (pin 4); reloj de 1 Hz a G1 (pin 6). Cada salida Y0' a Y3' lleva un LED con resistencia de 470 Ω hacia +5 V.

| Tecla | Salida seleccionada | LED observado |
|:---|:---:|:---|
| Ninguna | Ninguna (GS' = 1) | Ninguno |
| T0 | Y0' | L0 parpadea a 1 Hz |
| T1 | Y1' | L1 parpadea a 1 Hz |
| T2 | Y2' | L2 parpadea a 1 Hz |
| T3 | Y3' | L3 parpadea a 1 Hz |

La línea de datos fue **G1**: cuando G1 = 1 (con GS' = 0), la salida seleccionada baja a 0 y enciende su LED.

![Esquemático de la Hoja 2](imagenes/ape05-esquema-hoja2.png)

![Simulación en Multisim de las Hojas 1 y 2](imagenes/ape05-simulacion-hojas1-2.png)

#### 2.7. Parte F: multiplexor con 74LS153 (simulación)

```text
F(A,B,C) = Σm(1,2,6,7)

A -> pin 2 (selector B)      1C0 = C        1C2 = GND
B -> pin 14 (selector A)     1C1 = NOT C    1C3 = +5 V
1G' y 2G' a GND
```

| A | B | C | Entrada seleccionada | F predicha | F simulada |
|:---:|:---:|:---:|:---|:---:|:---:|
| 0 | 0 | 0 | 1C0 = C | 0 | 0 |
| 0 | 0 | 1 | 1C0 = C | 1 | 1 |
| 0 | 1 | 0 | 1C1 = NOT C | 1 | 1 |
| 0 | 1 | 1 | 1C1 = NOT C | 0 | 0 |
| 1 | 0 | 0 | 1C2 = GND | 0 | 0 |
| 1 | 0 | 1 | 1C2 = GND | 0 | 0 |
| 1 | 1 | 0 | 1C3 = +5 V | 1 | 1 |
| 1 | 1 | 1 | 1C3 = +5 V | 1 | 1 |

**Segunda mitad como selector de cuatro fuentes (salida S):**

| AB | Entrada | Fuente | Salida S observada |
|:---:|:---:|:---|:---|
| 00 | 2C0 | GND | Fija en 0 (apagada). |
| 01 | 2C1 | +5 V | Fija en 1 (encendida). |
| 10 | 2C2 | Reloj de 1 Hz | Oscila a 1 Hz. |
| 11 | 2C3 | Reloj de 4 Hz | Parpadea a 4 Hz. |

![Esquemático de la Hoja 3](imagenes/ape05-esquema-hoja3.png)

![Simulación en Multisim de la Hoja 3](imagenes/ape05-simulacion-hoja3.png)

#### 2.8. Parte G: diagnóstico de fallas

| N.º | Síntoma observado | Causa | Corrección |
|:---:|:---|:---|:---|
| 1 | La función F invertía las combinaciones AB = 01 y AB = 10. | Orden invertido de los selectores del 74LS153 (B es el bit más significativo). | A al pin 2 y B al pin 14. |
| 2 | En el 74LS138 todos los LED permanecían apagados. | `GS'` conectada a una entrada de habilitación activa en alto. | `GS'` al pin 4 (G2A') y pin 5 (G2B') a GND. |
| 3 | El segmento `f` no encendió en la prueba con LT'. | Resistencia de 330 Ω desplazada del pin 15 del 74LS47. | Se reubicó en el pin 15 y se comprobó el 8. |

#### 2.9. Preguntas de control

- **¿Para qué sirve el 74LS04?** El 74LS148 entrega el código invertido. Sin inversores, al presionar T1 el display mostraría 2.
- **¿Qué pasa al presionar T1 y T3?** Aparece 3, porque tiene prioridad la entrada de mayor índice.
- **¿Y si I7' queda conectada a GND?** El display mostraría siempre 3, ya que solo A0' y A1' llegan al decodificador.
- **¿Qué descarta la prueba LT'?** Segmentos dañados, resistencias abiertas, cables mal conectados o falta de alimentación en el común.

#### 2.10. Archivos de simulación

[📁 Carpeta de la simulación en Google Drive](https://drive.google.com/drive/folders/11Dp9RKVn0f9tPkYQzu9KxWHYVJGDYY74?usp=drive_link)

---

### 3. 💡 Ejercicios y circuitos resueltos

> **Tipo:** resueltos teóricamente.

#### Ejercicio 1. Función con un multiplexor 8:1

**Enunciado:** implementar `F(A,B,C) = Σm(1,2,5,7)` usando A, B y C como selectores (A es el bit más significativo).

| Mintérmino | A | B | C | F | Entrada del MUX |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | I0 = 0 |
| 1 | 0 | 0 | 1 | 1 | I1 = 1 |
| 2 | 0 | 1 | 0 | 1 | I2 = 1 |
| 3 | 0 | 1 | 1 | 0 | I3 = 0 |
| 4 | 1 | 0 | 0 | 0 | I4 = 0 |
| 5 | 1 | 0 | 1 | 1 | I5 = 1 |
| 6 | 1 | 1 | 0 | 0 | I6 = 0 |
| 7 | 1 | 1 | 1 | 1 | I7 = 1 |

**Resultado:** el multiplexor reproduce la función al seleccionar en cada combinación el valor cargado en la entrada correspondiente.

#### Ejercicio 2. La misma función con un multiplexor 4:1

Es la alternativa más económica: A y B son los selectores y C pasa a las entradas de datos.

| A | B | F cuando C = 0 | F cuando C = 1 | Entrada del MUX |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | I0 = C |
| 0 | 1 | 1 | 0 | I1 = NOT C |
| 1 | 0 | 0 | 1 | I2 = C |
| 1 | 1 | 0 | 1 | I3 = C |

> 📝 La práctica usa `Σm(1,2,6,7)`; la función `Σm(1,2,5,7)` de estos ejercicios es un ejemplo de estudio distinto.

#### Ejercicio 3. Otra función con multiplexor 4:1

**Enunciado:** implementar `G(A,B,C) = Σm(0,3,5,6)` con A y B como selectores.

| AB | Valor de G | Entrada del MUX |
|:---:|:---|:---:|
| 00 | 1 cuando C = 0 | 1C0 = NOT C |
| 01 | 1 cuando C = 1 | 1C1 = C |
| 10 | 1 cuando C = 1 | 1C2 = C |
| 11 | 1 cuando C = 0 | 1C3 = NOT C |

#### Ejercicio 4. Corriente de los LED

Con 2 V de caída en el LED y 0,4 V en la salida del integrado:

```text
I segmento = (5 - 2 - 0,4) / 330 = 7,88 mA
I LED tecla = (5 - 2 - 0,4) / 470 = 5,53 mA
```

---

### 4. 📷 Registro de evidencias

| Evidencia | Sección | Estado |
|:---|:---:|:---:|
| Fotografías del montaje físico | 2.5 | ✅ Insertadas |
| Simulación del demultiplexor | 2.6 | ✅ Insertada |
| Simulación del multiplexor | 2.7 | ✅ Insertada |
| Tablas de valores previstos y observados | 2.3 a 2.7 | ✅ Registradas |
| Diagnóstico de fallas | 2.8 | ✅ Registrado |
| Archivos de simulación | 2.10 | ✅ Enlazados |

---

### 5. ❓ Dudas pendientes

- ¿Cómo se implementa un codificador cuando hay varias entradas activas simultáneamente?
- ¿Cómo se construye la tabla de verdad completa de un decodificador BCD a siete segmentos?
- ¿Cómo se implementa el decodificador BCD a siete segmentos en Logisim-evolution?
- ¿Qué procedimiento permite simplificar una función antes de implementarla con un multiplexor?

---

### 6. 📝 Conclusión

El estudio de la selección y codificación de datos permitió comprender los circuitos combinacionales que administran información digital y las diferencias entre multiplexores, demultiplexores, codificadores y decodificadores.

En la práctica, acoplar el 74LS148 con el 74LS47 exigió compatibilizar su polaridad mediante inversores, y se confirmó que prevalece la tecla de mayor índice. Las simulaciones mostraron que el 74LS138 funciona como demultiplexor usando una habilitación como línea de datos, y que el 74LS153 permite implementar funciones de tres variables. Verificar por etapas facilitó localizar las fallas.

[⬆ Volver al índice](#-índice-de-contenidos) · [Semana 7 ➡](#semana-7)

</details>

---

<a id="semana-7"></a>

<details>
<summary><strong>🟢 SEMANA 7: Análisis de la lógica secuencial</strong></summary>

<br>

### 📌 Información general

| Campo | Detalle |
|:---|:---|
| **Tema** | Latches SR y D, señal de reloj, diagramas de tiempo y temporizador 555. |
| **Práctica** | APE 006 – Almacenamiento de un bit con latches. |
| **Objetivos** | **O1:** montar un latch S'R' con dos compuertas NAND (74LS00) y comprobar set, reset, memoria y estado prohibido. **O2:** ampliarlo a un latch D con habilitación, gobernarlo con un NE555 a 1 Hz y contrastar la frecuencia medida con la calculada. |
| **Estado** | ✅ Desarrollada (simulación y montaje en protoboard). |
| **Fechas** | Montaje: 1/12/2026 · Demostración: 2/12/2026. |

---

### 1. 📖 Síntesis teórica

En la lógica combinacional la salida depende solo de las entradas actuales. En la **lógica secuencial** depende además del estado anterior, lo que permite almacenar información.

#### 1.1. Latches y almacenamiento

Un latch es un circuito secuencial que almacena un bit (0 o 1) mediante **realimentación**: sus salidas se conectan de nuevo a las entradas de las compuertas. A diferencia de los flip-flops, los latches responden al **nivel** de sus entradas o de una señal de habilitación, no a un flanco de reloj.

#### 1.2. Latch SR con compuertas NOR

Tiene dos entradas activas en alto: **S** (*Set*) pone Q en 1 y **R** (*Reset*) pone Q en 0.

| S | R | Q siguiente | Estado |
|:---:|:---:|:---:|:---|
| 0 | 0 | Q anterior | Mantiene |
| 0 | 1 | 0 | Reinicio |
| 1 | 0 | 1 | Establecimiento |
| 1 | 1 | No permitido | Prohibido |

```text
Q(t+1) = S OR (NOT R AND Q(t))     con la condición S AND R = 0
```

Con S = R = 1, las dos salidas pasan a 0 y dejan de ser complementarias. Si luego ambas entradas vuelven a 0 al mismo tiempo, el estado final es impredecible.

#### 1.3. Latch SR con compuertas NAND

Sus entradas son **activas en bajo** y se representan como S̅ y R̅.

| S̅ | R̅ | Q siguiente | Estado |
|:---:|:---:|:---:|:---|
| 1 | 1 | Q anterior | Mantiene |
| 0 | 1 | 1 | Establecimiento |
| 1 | 0 | 0 | Reinicio |
| 0 | 0 | No permitido | Prohibido |

Con S̅ = R̅ = 0, las dos salidas pasan a 1.

#### 1.4. Latch D

Utiliza una entrada de datos **D** y una de habilitación **E**. Con E = 1, la salida sigue a D; con E = 0, conserva el último valor. Así se evita la combinación prohibida del latch SR.

| E | D | Q siguiente |
|:---:|:---:|:---:|
| 0 | X | Q anterior |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

`X` indica que el valor de D no influye.

```text
Q(t+1) = (E AND D) OR (NOT E AND Q(t))
```

#### 1.5. Señal de reloj y diagramas de tiempo

Una señal de reloj es una señal periódica que alterna entre 0 y 1 y sirve como referencia temporal.

- **Período (T):** duración de un ciclo.
- **Frecuencia (f):** número de ciclos por segundo.
- **Ciclo de trabajo:** porcentaje del período en que la señal está en alto.

```text
f = 1 / T
T = 1 / f
```

Los diagramas de tiempo muestran cómo cambian las señales y cómo responde un circuito. En ellos se consideran:

- **Tiempo de establecimiento (*setup*):** tiempo que la entrada debe permanecer estable **antes** del instante de referencia.
- **Tiempo de mantenimiento (*hold*):** tiempo que debe seguir estable **después** de ese instante.
- **Retardo de propagación:** tiempo que tarda un cambio de entrada en reflejarse en la salida.

#### 1.6. Temporizador 555 en modo astable

En modo astable, el 555 genera una señal periódica sin necesidad de un disparo externo: el condensador se carga y descarga continuamente y la salida alterna entre alto y bajo.

```text
f = 1.44 / ((RA + 2*RB) * C)

t_alto = 0.693 * (RA + RB) * C
t_bajo = 0.693 * RB * C

Ciclo de trabajo = (RA + RB) / (RA + 2*RB)
```

RA y RB son resistencias (en ohmios) y C es la capacitancia (en faradios). En la configuración básica, el ciclo de trabajo es mayor que 50 %.

---

### 2. 🧪 Actividad práctica APE 006

**Título:** Almacenamiento de un bit con latches.

**Convenciones:** pulsador suelto = 1 y presionado = 0. LED1 (Q) y LED2 (Q') se conectan en sumidero: **LED encendido = salida 0**. LED3 encendido = reloj en 1. Con el puente J1 colocado, EN = 0 (retiene); sin J1, EN = 1 (transparente).

#### 2.1. Simulación previa (Multisim)

> 🖼️ **PON AQUÍ LA IMAGEN DE: LA SIMULACIÓN EN MULTISIM DEL LATCH S'R' (FIGURA 1)**

#### 2.2. Parte A: latch S'R'

| Paso | Acción | S' | R' | Q,Q' predichos | LED1 / LED2 | Q,Q' observados |
|:---:|:---|:---:|:---:|:---:|:---|:---:|
| 1 | Energizar con SW1 y SW2 sueltos | 1 | 1 | 1,0 | Apagado / Encendido | 1,0 |
| 2 | Presionar SW1 | 0 | 1 | 1,0 | Apagado / Encendido | 1,0 |
| 3 | Soltar SW1 | 1 | 1 | 1,0 | Apagado / Encendido | 1,0 |
| 4 | Presionar SW2 | 1 | 0 | 0,1 | Encendido / Apagado | 0,1 |
| 5 | Soltar SW2 | 1 | 1 | 0,1 | Encendido / Apagado | 0,1 |
| 6 | Presionar SW1 y SW2 | 0 | 0 | 1,1 | Apagado / Apagado | 1,1 |
| 7 | Soltar solo SW1 | 1 | 0 | 0,1 | Encendido / Apagado | 0,1 |
| 8 | Soltar SW2 | 1 | 1 | 0,1 | Encendido / Apagado | 0,1 |

**Liberación simultánea de ambos pulsadores:**

| Intento | 1 | 2 | 3 | 4 | 5 |
|:---|:---:|:---:|:---:|:---:|:---:|
| Q,Q' final | 1,0 | 0,1 | 1,0 | 1,0 | 0,1 |

El resultado varió porque las dos señales nunca cambian exactamente a la vez: influyen el rebote de los contactos y los retardos de las compuertas.

[🎥 Evidencia de la Parte A](https://drive.google.com/file/d/1sbkXttkWbUpexgTf71RC5aA5kbsJMjj4/view?usp=sharing)

> 🖼️ **PON AQUÍ LA IMAGEN DE: EL MONTAJE EN PROTOBOARD DEL LATCH S'R'**

#### 2.3. Parte B: latch D con habilitación

| Paso | Acción | EN | D | Q,Q' predichos | LED1 / LED2 | Q,Q' observados |
|:---:|:---|:---:|:---:|:---:|:---|:---:|
| 1 | Sin J1, SW1 suelto | 1 | 1 | 1,0 | Apagado / Encendido | 1,0 |
| 2 | Presionar SW1 | 1 | 0 | 0,1 | Encendido / Apagado | 0,1 |
| 3 | Soltar SW1 | 1 | 1 | 1,0 | Apagado / Encendido | 1,0 |
| 4 | Colocar J1 | 0 | 1 | 1,0 | Apagado / Encendido | 1,0 |
| 5 | Con J1, presionar SW1 | 0 | 0 | 1,0 | Apagado / Encendido | 1,0 |
| 6 | Sin soltar SW1, retirar J1 | 1 | 0 | 0,1 | Encendido / Apagado | 0,1 |
| 7 | Sin soltar SW1, colocar J1 | 0 | 0 | 0,1 | Encendido / Apagado | 0,1 |
| 8 | Con J1, soltar SW1 | 0 | 1 | 0,1 | Encendido / Apagado | 0,1 |

> 🖼️ **PON AQUÍ LA IMAGEN DE: EL MONTAJE EN PROTOBOARD DEL LATCH D**

#### 2.4. Parte C: reloj NE555 + latch D

Componentes del reloj: R3 = 10 kΩ, R4 = 68 kΩ y C1 = 10 µF. La frecuencia se midió contando parpadeos en 30 s (29, 30 y 29; promedio 29,33).

| Magnitud | Calculado | Medido |
|:---|:---:|:---:|
| t_H | 0,541 s | 0,541 s |
| t_L | 0,471 s | 0,471 s |
| T | 1,012 s | 1,023 s |
| f | 0,988 Hz | 0,978 Hz |
| Ciclo de trabajo | 53,4 % | 53,4 % |
| Error de f | — | ≈ 1,0 % |

> ⚠️ **REVISAR:** El informe indica un error de 1,1 %, pero `|0,978 - 0,988| / 0,988 = 1,0 %`. Además, t_H, t_L y el ciclo de trabajo "medidos" son idénticos a los calculados y el conteo de parpadeos no permite medirlos por separado. Confirmar con el grupo cómo se obtuvieron o marcarlos como no medidos.

La diferencia de frecuencia se atribuye a las tolerancias de C1 (±20 %) y de las resistencias, y a la resolución del conteo manual.

**Comportamiento del latch D gobernado por el reloj:**

| Prueba | Observación (coincidió con la predicción) |
|:---|:---|
| SW1 suelto (D = 1) | Q permanece en 1. |
| Mantener SW1 presionado (D = 0) | LED1 se enciende cuando se enciende LED3, no antes. |
| Soltar SW1 con LED3 apagado | LED1 sigue encendido hasta el siguiente nivel alto. |
| Pulsar rápido con LED3 apagado | LED1 no cambia. |
| Pulsar con LED3 encendido | LED1 sigue a D. |

[🎥 Video de la práctica](https://drive.google.com/file/d/1S3EnSr_EX-ag6m26giSTRDkmFlpoTqrz/view?usp=sharing)

> 🖼️ **PON AQUÍ LA IMAGEN DE: EL MONTAJE DEL RELOJ NE555 CON EL LATCH D**

#### 2.5. Preguntas de control

- **¿Por qué con S' = R' = 1 conserva el estado?** Cada NAND entrega el complemento de la otra salida, así que (1,0) y (0,1) se sostienen solos.
- **¿Por qué los LED van en sumidero?** El SN74LS00 entrega solo 0,4 mA en alto, pero absorbe hasta 8 mA en bajo. Con 330 Ω circulan unos 5 mA.
- **¿Por qué el latch D no sirve para alternar una lámpara?** Es transparente mientras EN = 1; al realimentar D = Q' la salida oscilaría. Se necesita un flip-flop disparado por flanco.
- **¿Afecta el rebote de SW1 al latch S'R'?** No cambia el estado final: cada rebote repite la misma orden o deja al latch en memoria.

---

### 3. 💡 Ejercicios y circuitos resueltos

> **Tipo:** resueltos teóricamente.

#### 3.1. Latch SR con NOR

**Problema:** almacenar un bit con dos compuertas NOR.

```mermaid
flowchart LR
    R["R"] --> N1["NOR 1"]
    S["S"] --> N2["NOR 2"]
    N1 --> Q["Q"]
    N2 --> QN["NOT Q"]
    N1 -- realimentación --> N2
    N2 -- realimentación --> N1
```

```text
Q     = NOT (R OR NOT_Q)
NOT_Q = NOT (S OR Q)
```

**Resultado:** S = 1 guarda un 1, R = 1 guarda un 0 y con S = R = 0 el bit se conserva.

#### 3.2. Latch SR con NAND

**Problema:** almacenar un bit con dos compuertas NAND y entradas activas en bajo.

```text
Q     = NOT (S_n AND NOT_Q)
NOT_Q = NOT (R_n AND Q)

S_n y R_n representan S̅ y R̅
```

**Resultado:** cumple la misma función de almacenamiento que el latch NOR, pero las órdenes se dan con un 0.

#### 3.3. Latch D

**Opción A: a partir del latch SR con NOR**

```text
S = E AND D
R = E AND NOT D
```

**Opción B: solo con compuertas NAND**

```text
S_n   = NOT (D AND E)
R_n   = NOT (S_n AND E)
Q     = NOT (S_n AND NOT_Q)
NOT_Q = NOT (R_n AND Q)
```

**Resultado:** ambas almacenan un bit y evitan la combinación prohibida.

> 📝 En la práctica APE 006 se usó la **opción B** (compuertas NAND). El latch con NOR de la sección 3.1 se estudió solo de forma teórica.

#### 3.4. Reloj NE555 con R4 = 47 kΩ

```text
t_H = 0,693 * (10 000 + 47 000) * 0,00001 = 0,395 s
t_L = 0,693 * 47 000 * 0,00001            = 0,326 s
T   = 0,721 s
f   = 1 / T = 1,39 Hz
Ciclo de trabajo = 54,8 %
```

En esta configuración el ciclo de trabajo no puede ser exactamente 50 %, porque la carga pasa por R3 + R4 y la descarga solo por R4.

---

### 4. 📷 Registro de evidencias

| Evidencia | Sección | Estado |
|:---|:---:|:---:|
| Simulación en Multisim | 2.1 | ⏳ Falta insertar imagen |
| Montaje del latch S'R' | 2.2 | ✅ Enlace · ⏳ Falta imagen |
| Montaje del latch D | 2.3 | ⏳ Falta insertar imagen |
| Reloj NE555 + latch D | 2.4 | ✅ Video · ⏳ Falta imagen |
| Tablas de resultados y estado prohibido | 2.2 a 2.4 | ✅ Registradas |

---

### 5. ❓ Dudas pendientes

- ¿Por qué el latch SR presenta un estado prohibido cuando sus dos entradas se activan a la vez?
- ¿Qué ventajas tiene un latch D frente a un latch SR?
- ¿Cuál es la diferencia entre un circuito sensible al nivel y uno disparado por flanco?
- ¿Cómo afectan los tiempos de establecimiento y mantenimiento a un circuito secuencial?
- ¿Cómo se modifica la frecuencia de la señal generada con el 555?

---

### 6. 📝 Conclusión

La lógica secuencial permite que un circuito recuerde información gracias a la realimentación. En la práctica, el latch S'R' con NAND reprodujo los estados de set, reset y memoria; en el estado prohibido ambas salidas quedaron en 1 y, al liberarlas a la vez, el resultado fue impredecible. El latch D copió su entrada con EN = 1 y la retuvo con EN = 0. El reloj NE555 gobernó correctamente el latch, con una frecuencia medida muy cercana a la calculada.

[⬅ Semana 5](#semana-5) · [⬆ Volver al índice](#-índice-de-contenidos) · [Semana 8 ➡](#semana-8)

</details>

---

<a id="semana-8"></a>

<details>
<summary><strong>🟣 SEMANA 8: Flip-flops disparados por flanco</strong></summary>

<br>

### 📌 Información general

| Campo | Detalle |
|:---|:---|
| **Tema** | Flip-flops D, JK y T, entradas asíncronas, tablas características y de excitación. |
| **Práctica** | APE 007 – Flip-flops y disparo por flanco. |
| **Objetivo** | Comprender el funcionamiento de los flip-flops y su uso en circuitos secuenciales sincronizados con una señal de reloj. |
| **Estado** | 📚 Investigación teórica. La actividad APE 007 no se desarrolló. |

---

### 1. 📖 Síntesis teórica

#### 1.1. ¿Qué es un flip-flop?

Es un circuito secuencial que almacena un bit. En su funcionamiento síncrono, la salida solo cambia en un instante específico de la señal de reloj, llamado **flanco**.

- Almacena un bit de información.
- Posee dos salidas complementarias: Q y Q̅.
- Puede activarse por flanco de subida o de bajada.
- Se utiliza en registros, contadores y sistemas secuenciales.

#### 1.2. Tipos de flanco

| Flanco | Transición del reloj |
|:---|:---:|
| Subida (positivo) | De 0 a 1 |
| Bajada (negativo) | De 1 a 0 |

El tipo de flanco activo depende del diseño del flip-flop.

#### 1.3. Flip-flop D (*Data*)

Almacena el valor presente en D cuando ocurre el flanco activo.

| D | Q(t+1) |
|:---:|:---:|
| 0 | 0 |
| 1 | 1 |

```text
Q(t+1) = D
```

#### 1.4. Flip-flop JK

Es una evolución del flip-flop SR: permite mantener, establecer, reiniciar o invertir el estado, sin combinaciones prohibidas en J y K.

| J | K | Q(t+1) | Operación |
|:---:|:---:|:---:|:---|
| 0 | 0 | Q(t) | Mantener |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | NOT Q(t) | Conmutar |

```text
Q(t+1) = (J AND NOT Q(t)) OR (NOT K AND Q(t))
```

#### 1.5. Flip-flop T (*Toggle*)

Cambia de estado cuando T = 1 y lo conserva cuando T = 0. Es muy usado en contadores.

| T | Q(t+1) | Operación |
|:---:|:---:|:---|
| 0 | Q(t) | Mantener |
| 1 | NOT Q(t) | Conmutar |

```text
Q(t+1) = T XOR Q(t)
```

#### 1.6. Comparación de los flip-flops

| Tipo | Funcionamiento principal | Aplicación |
|:---:|:---|:---|
| D | Almacena el valor de su entrada. | Registros de datos. |
| JK | Mantiene, establece, reinicia o conmuta. | Contadores y circuitos de control. |
| T | Conmuta cuando T = 1. | Contadores binarios. |

#### 1.7. Entradas asíncronas: PRESET y CLEAR

Modifican el estado **sin esperar al reloj**: PRESET (PRE) pone Q en 1 y CLEAR (CLR) pone Q en 0.

**Modelo conceptual con entradas activas en alto**

| PRE | CLR | Q | Operación |
|:---:|:---:|:---:|:---|
| 0 | 0 | Según el reloj | Funcionamiento normal |
| 1 | 0 | 1 | Preset |
| 0 | 1 | 0 | Clear |
| 1 | 1 | No permitido | Estado no válido |

> 🔎 **VERIFICAR:** En muchos integrados reales, como el 74LS74 (D, flanco de subida), PRE y CLR son **activas en bajo**: 1,1 es el funcionamiento normal y 0,0 no está permitido. Confirmar en la hoja de datos del componente usado.

#### 1.8. Tablas de excitación

Indican qué valores deben tener las entradas para lograr una transición entre el estado actual y el siguiente.

| Q(t) | Q(t+1) | D | J | K | T |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | X | 0 |
| 0 | 1 | 1 | 1 | X | 1 |
| 1 | 0 | 0 | X | 1 | 1 |
| 1 | 1 | 1 | X | 0 | 0 |

`X` es una condición indiferente: puede valer 0 o 1 sin alterar la transición.

#### 1.9. Diferencia entre latch y flip-flop

| Característica | Latch | Flip-flop |
|:---|:---|:---|
| Activación | Por nivel. | Por flanco de reloj. |
| Cambio de estado | Mientras está habilitado. | En el flanco activo. |
| Aplicaciones | Almacenamiento básico. | Registros y contadores sincronizados. |

---

### 2. 🧪 Actividad práctica APE 007

> ℹ️ **No se desarrolló la actividad práctica.** En esta semana se realizó únicamente la investigación de los contenidos, presentada en la síntesis teórica y en los ejercicios.

---

### 3. 💡 Ejercicios y circuitos resueltos

> **Tipo:** resueltos teóricamente. En todos, Q = 0 al inicio y PRE y CLR están inactivas.

#### Ejercicio 1. Flip-flop D

**Entradas en D:** 1, 0, 1, 1.

| Flanco | D | Q(t) | Q(t+1) |
|:---:|:---:|:---:|:---:|
| 1 | 1 | 0 | 1 |
| 2 | 0 | 1 | 0 |
| 3 | 1 | 0 | 1 |
| 4 | 1 | 1 | 1 |

**Resultado:** Q toma el valor de D en cada flanco activo.

#### Ejercicio 2. Flip-flop JK

**Entradas (J,K):** (1,0), (0,0), (1,1), (0,1).

| Flanco | J | K | Q(t) | Q(t+1) | Operación |
|:---:|:---:|:---:|:---:|:---:|:---|
| 1 | 1 | 0 | 0 | 1 | Set |
| 2 | 0 | 0 | 1 | 1 | Mantener |
| 3 | 1 | 1 | 1 | 0 | Conmutar |
| 4 | 0 | 1 | 0 | 0 | Reset |

**Resultado:** se recorren las cuatro operaciones del flip-flop JK.

#### Ejercicio 3. Flip-flop T

**Entradas en T:** 1, 1, 0, 1, 0.

| Flanco | T | Q(t) | Q(t+1) |
|:---:|:---:|:---:|:---:|
| 1 | 1 | 0 | 1 |
| 2 | 1 | 1 | 0 |
| 3 | 0 | 0 | 0 |
| 4 | 1 | 0 | 1 |
| 5 | 0 | 1 | 1 |

**Resultado:** Q cambia cuando T = 1 y se mantiene cuando T = 0.

---

### 4. 📷 Registro de evidencias

No hay evidencias prácticas porque la actividad APE 007 no se desarrolló.

---

### 5. ❓ Dudas pendientes

- ¿Qué diferencias hay entre los flip-flops activados por flanco de subida y por flanco de bajada?
- ¿Cómo se reconoce el tipo de flanco en el símbolo lógico?
- ¿Qué consecuencias tiene activar a la vez PRESET y CLEAR?
- ¿Cómo se convierte un flip-flop de un tipo a otro con lógica combinacional?

---

### 6. 📝 Conclusión

Los flip-flops son elementos fundamentales de los circuitos secuenciales porque almacenan información y cambian de estado en sincronía con una señal de reloj. Se estudiaron los tipos D, JK y T, sus tablas características y de excitación, las entradas asíncronas y su diferencia con los latches. Estos conceptos son la base para diseñar circuitos secuenciales más complejos.

[⬅ Semana 7](#semana-7) · [⬆ Volver al índice](#-índice-de-contenidos) · [Semana 9 ➡](#semana-9)

</details>

---

<a id="semana-9"></a>

<details>
<summary><strong>🟠 SEMANA 9: Análisis y diseño de circuitos secuenciales sincrónicos</strong></summary>

<br>

### 📌 Información general

| Campo | Detalle |
|:---|:---|
| **Tema** | Análisis y diseño de circuitos secuenciales sincrónicos mediante máquinas de estados finitos. |
| **Práctica** | APE 008 – Diseño de una máquina de estados finitos. |
| **Objetivo** | Aplicar un procedimiento de diseño que transforme un problema de control en un circuito secuencial. |
| **Estado** | 📚 Investigación teórica. La actividad APE 008 no se desarrolló. |

---

### 1. 📖 Síntesis teórica

#### 1.1. Circuito secuencial sincrónico

Es un sistema digital que almacena su estado en flip-flops y lo actualiza según una señal de reloj común. Sus salidas dependen del estado almacenado y, según el diseño, también de las entradas actuales. Se utiliza en sistemas de control y detectores de secuencias.

#### 1.2. Máquinas de estados finitos (FSM)

Una máquina de estados finitos (*Finite State Machine*) representa el comportamiento de un circuito secuencial mediante un número limitado de estados. Según las entradas, permanece en el mismo estado o pasa a otro.

| Elemento | Descripción |
|:---|:---|
| Estados | Situaciones posibles del sistema. |
| Entradas | Señales que influyen en las transiciones. |
| Transiciones | Cambios de un estado a otro. |
| Salidas | Respuestas que genera el circuito. |
| Reloj | Sincroniza las transiciones. |

#### 1.3. Modelos Moore y Mealy

```text
MOORE
Estado siguiente = f(Estado actual, Entradas)
Salida           = f(Estado actual)

MEALY
Estado siguiente = f(Estado actual, Entradas)
Salida           = f(Estado actual, Entradas)
```

| Característica | Moore | Mealy |
|:---|:---|:---|
| La salida depende de | El estado actual. | El estado actual y las entradas. |
| La salida cambia | Al cambiar de estado. | Al cambiar el estado o las entradas. |
| En el diagrama | Dentro de los estados. | Sobre las transiciones. |
| Número de estados | Puede ser mayor. | Puede ser menor. |

#### 1.4. Diagrama y tabla de estados

En el **diagrama de estados**, los círculos representan estados y las flechas, transiciones etiquetadas con su condición de entrada. La **tabla de transición** relaciona el estado actual y las entradas con el estado siguiente y las salidas. Debe incluir todas las combinaciones de estados y entradas.

#### 1.5. Procedimiento de diseño

1. Analizar el problema e identificar entradas y salidas.
2. Definir los estados necesarios.
3. Construir el diagrama de estados.
4. Elaborar la tabla de estados.
5. Asignar códigos binarios a los estados.
6. Seleccionar el tipo de flip-flop.
7. Obtener las entradas de los flip-flops con sus tablas de excitación.
8. Simplificar las ecuaciones con mapas de Karnaugh.
9. Construir el circuito.
10. Verificar el funcionamiento.

---

### 2. 🧪 Actividad práctica APE 008

> ℹ️ **No se desarrolló la actividad práctica.** En esta semana se realizó únicamente la investigación de los contenidos, presentada en la síntesis teórica y en los ejercicios.

---

### 3. 💡 Ejercicios y circuitos resueltos

> **Tipo:** ejercicio de estudio resuelto teóricamente (no simulado ni implementado).

#### Detector de la secuencia 101

**Planteamiento:** detectar la secuencia `101` en una entrada serial X, con superposición. La salida Z se activa al recibir el último bit. Se usa una máquina **Mealy**.

#### 3.1. Estados

| Estado | Significado |
|:---:|:---|
| A | No hay progreso en la secuencia (estado inicial). |
| B | Se ha recibido `1`. |
| C | Se ha recibido `10`. |

#### 3.2. Diagrama de estados (formato X/Z)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> A
    A --> A: 0/0
    A --> B: 1/0
    B --> B: 1/0
    B --> C: 0/0
    C --> A: 0/0
    C --> B: 1/1
```

Desde C, al llegar un 1 se detecta `101` y se pasa a B, porque ese último 1 puede iniciar una nueva secuencia.

#### 3.3. Tabla de transición

| Estado actual | X | Estado siguiente | Z |
|:---:|:---:|:---:|:---:|
| A | 0 | A | 0 |
| A | 1 | B | 0 |
| B | 0 | C | 0 |
| B | 1 | B | 0 |
| C | 0 | A | 0 |
| C | 1 | B | 1 |

#### 3.4. Asignación de estados

| Estado | Q1 | Q0 |
|:---:|:---:|:---:|
| A | 0 | 0 |
| B | 0 | 1 |
| C | 1 | 0 |
| No utilizado | 1 | 1 |

#### 3.5. Tabla binaria

Con flip-flops D, `D1 = Q1 siguiente` y `D0 = Q0 siguiente`.

| Q1 | Q0 | X | D1 | D0 | Z |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | X | X | X |
| 1 | 1 | 1 | X | X | X |

#### 3.6. Mapas de Karnaugh

```text
D1        Q0 X
          00   01   11   10
Q1 = 0     0    0    0    1
Q1 = 1     0    0    X    X

D0        Q0 X
          00   01   11   10
Q1 = 0     0    1    1    0
Q1 = 1     0    1    X    X

Z         Q0 X
          00   01   11   10
Q1 = 0     0    0    0    0
Q1 = 1     0    1    X    X
```

#### 3.7. Ecuaciones simplificadas

```text
D1 = Q0 AND NOT X
D0 = X
Z  = Q1 AND X
```

> ⚠️ **REVISAR:** La versión anterior tenía `D1 = NOT Q1 AND Q0 AND NOT X` y `Z = Q1 AND NOT Q0 AND X`. Son circuitos válidos, pero no aprovechan las condiciones indiferentes que se declaraban. Las ecuaciones de arriba son las mínimas.

**Comportamiento en el estado no utilizado (11) con las ecuaciones mínimas:**

| X | Estado siguiente | Z |
|:---:|:---:|:---:|
| 0 | 10 (C) | 0 |
| 1 | 01 (B) | 1 |

El circuito sale del estado 11 en un pulso de reloj, pero con X = 1 generaría una detección falsa. Si eso no es aceptable, conviene usar `Z = Q1 AND NOT Q0 AND X`.

#### 3.8. Esquema lógico

```mermaid
flowchart LR
    X["X"] --> NX["NOT"]
    NX --> A1["AND"]
    A1 --> FF1["FF D1"]
    X --> FF0["FF D0"]
    FF0 -- Q0 --> A1
    FF1 -- Q1 --> A2["AND"]
    X --> A2
    A2 --> Z["Z"]
    CLK["Reloj común"] --> FF1
    CLK --> FF0
```

Para iniciar en el estado A, se activa CLEAR en ambos flip-flops antes de aplicar la secuencia.

#### 3.9. Comprobación teórica

Entrada de prueba: `1 0 1 0 1 1 0 1`

| Pulso | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| X | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 |
| Estado actual | A | B | C | B | C | B | B | C |
| Z | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 1 |
| Estado siguiente | B | C | B | C | B | B | C | B |

> 📝 En una máquina Mealy, Z depende directamente de X. Debe leerse **antes** del flanco activo y X debe permanecer estable alrededor de ese flanco.

---

### 4. 📷 Registro de evidencias

No hay evidencias prácticas porque la actividad APE 008 no se desarrolló.

---

### 5. ❓ Dudas pendientes

- ¿Cómo se determina la cantidad mínima de estados de una máquina?
- ¿Cuándo conviene usar el modelo Moore en lugar del Mealy?
- ¿Cómo se realiza correctamente la asignación binaria de estados?
- ¿Qué sucede cuando el circuito llega a un estado no utilizado?
- ¿Cómo influye el tipo de flip-flop en las ecuaciones del circuito?

---

### 6. 📝 Conclusión

Las máquinas de estados finitos permiten diseñar circuitos secuenciales que responden a las entradas mediante estados y transiciones. Se estudiaron los modelos Moore y Mealy y el procedimiento para transformar un problema de control en un circuito digital. El detector de la secuencia 101 permitió aplicar ese procedimiento, desde el diagrama de estados hasta las ecuaciones lógicas.

[⬅ Semana 8](#semana-8) · [⬆ Volver al índice](#-índice-de-contenidos)

</details>

## 🤖 Uso de herramientas de inteligencia artificial

Para la elaboración de este documento se utilizó ChatGPT como herramienta de apoyo para organizar la información, mejorar la estructura y presentación del repositorio en GitHub, y facilitar la redacción y comprensión de los temas correspondientes a las semanas 5, 7, 8 y 9.

La información generada fue revisada y contrastada con los contenidos establecidos en el sílabo de la asignatura y las guías de actividades práctico-experimentales (APE). La inteligencia artificial se utilizó como herramienta de apoyo y no como sustituto del estudio, análisis y comprensión de los contenidos por parte del estudiante.

---

[⬅ Volver al inicio](../README.md)
