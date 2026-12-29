# 📘 Unidad 2 – Diseño de Circuitos

[⬅ Volver al inicio](../README.md)

## Introducción

En esta unidad se estudian diferentes técnicas utilizadas en el diseño de circuitos digitales. Se comienza con los sistemas de selección y codificación de datos (multiplexores, demultiplexores, codificadores y decodificadores). Posteriormente, se aborda la lógica secuencial, que permite almacenar información y controlar el comportamiento de un circuito mediante señales de reloj y estados internos.

A lo largo de las semanas se desarrollan conceptos teóricos y ejercicios prácticos para comprender cómo funcionan estos circuitos, cómo se representan mediante tablas y diagramas, y cómo se aplican en el diseño de sistemas digitales.

> 🔎 **VERIFICAR:** Contrastar los temas, las prácticas y las evidencias de esta unidad con el sílabo oficial. Esta versión todavía no se ha comparado con él.

---

## 📚 Índice de contenidos

<details open>
<summary><strong>Ver las semanas de la unidad</strong></summary>

| Semana | Tema | Práctica |
|:---:|:---|:---:|
| [🔵 Semana 5](#semana-5) | Selección y codificación de datos | APE 005 |
| [🟢 Semana 7](#semana-7) | Análisis de la lógica secuencial | APE 006 |
| [🟣 Semana 8](#semana-8) | Flip-flops disparados por flanco | APE 007 |
| [🟠 Semana 9](#semana-9) | Circuitos secuenciales sincrónicos | APE 008 |

</details>

> 🔎 **VERIFICAR:** La unidad salta de la semana 5 a la semana 7. Confirmar en el sílabo qué corresponde a la semana 6 (tema, práctica o evaluación).

### 🚦 Estado general de la unidad

| Semana | Ejercicios teóricos | Simulación | Montaje físico | Evidencias adjuntas |
|:---:|:---:|:---:|:---:|:---:|
| 5 | ✅ Resueltos | 📝 Declarada, sin captura | 📝 Declarado, sin fotografía | ⏳ Pendientes |
| 7 | ✅ Resueltos | ⏳ Pendiente | 🔎 Según la guía | ⏳ Pendientes |
| 8 | ✅ Resueltos | ⏳ Pendiente | 🔎 Según la guía | ⏳ Pendientes |
| 9 | ✅ Resueltos | ⏳ Pendiente | 🔎 Según la guía | ⏳ Pendientes |

---

<a id="semana-5"></a>

<details>
<summary><strong>🔵 SEMANA 5: Selección y codificación de datos</strong></summary>

<br>

### 📌 Información general

| Campo | Detalle |
|:---|:---|
| **Tema** | Multiplexores, demultiplexores, codificadores, decodificadores y displays de siete segmentos. |
| **Práctica** | APE 005 – Codificación, decodificación y encaminamiento de datos. |
| **Objetivo** | Comprender y comprobar los circuitos combinacionales que seleccionan, distribuyen, codifican y decodifican información digital. |

> 🔎 **VERIFICAR:** Confirmar el objetivo de la semana con la guía de la práctica APE 005.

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

> ⚠️ **REVISAR:** Estas ecuaciones solo son válidas si hay **exactamente una** entrada activa. Además, "ninguna entrada activa" y "D0 activa" producen la misma salida (00). Para distinguirlas se usa una señal de validez:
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

> 🔎 **VERIFICAR:** La práctica usa un **74LS47** con display de **ánodo común**, cuyas salidas son activas en bajo (los niveles son inversos a los de esta tabla). Además, según su hoja de datos, el 74LS47 dibuja el 6 sin el segmento `a` y el 9 sin el segmento `d`.

#### 1.6. Implementación de funciones con multiplexores

Para implementar una función booleana, las variables se conectan a los selectores y en las entradas de datos se colocan los valores de la tabla de verdad. El ejemplo se desarrolla en la sección de ejercicios.

---

### 2. 🧪 Actividad práctica APE 005

**Título:** Codificación, decodificación y encaminamiento de datos.

La actividad consistió en el diseño, montaje y simulación de circuitos combinacionales de selección y codificación de datos, con circuitos integrados de la familia 74LS.

#### 2.1. Montaje físico: codificador y display de siete segmentos

**Componentes:**

| Componente | Función |
|:---|:---|
| 74LS148 | Codificador de prioridad de 8 a 3 líneas (entradas y salidas activas en bajo). |
| 74LS04 | Seis inversores (se usaron dos). |
| 74LS47 | Decodificador BCD a siete segmentos (salidas activas en bajo). |
| Display de ánodo común | Visualización del número. |
| Pulsadores (T0 a T3) | Entradas del circuito. |
| LED | Indicador de tecla presionada. |

```mermaid
flowchart LR
    T["Teclas T0 a T3"] --> E["74LS148<br>Codificador"]
    E --> I["74LS04<br>Inversores"]
    I --> D["74LS47<br>Decodificador"]
    D --> S["Display<br>ánodo común"]
```

**Funcionamiento:** al presionar una tecla, el 74LS148 genera el código de la entrada activa. Como sus salidas son activas en bajo, dos inversores del 74LS04 adaptan las señales antes de enviarlas al 74LS47, que activa los segmentos del número correspondiente.

**Resultados registrados:**

| Tecla presionada | Código tras los inversores | Número mostrado |
|:---:|:---:|:---:|
| Ninguna | 00 | 0 |
| T0 | 00 | 0 |
| T1 | 01 | 1 |
| T2 | 10 | 2 |
| T3 | 11 | 3 |

Al presionar varias teclas a la vez, prevaleció la de mayor índice.

> 📝 **COMPLETAR:** Indicar de qué señal se obtuvo el LED de tecla presionada. La salida `GS` del 74LS148 permite distinguir "ninguna tecla" de "T0", que muestran el mismo número.

> 🔎 **VERIFICAR:** Revisar en el montaje las conexiones de las entradas C y D del 74LS47 (a GND para mostrar 0–3), sus entradas de control (LT, BI/RBO, RBI), la entrada de habilitación EI del 74LS148 y las resistencias de los segmentos.

#### 2.2. Simulación del demultiplexor con 74LS138

El 74LS138 es un decodificador de 3 a 8 líneas que puede funcionar como demultiplexor. Se usaron cuatro de sus salidas y una señal de reloj de 1 Hz como dato, conectada a una entrada de habilitación.

| Tecla | Salida seleccionada | Resultado |
|:---:|:---:|:---|
| Ninguna | Ninguna | Ningún LED parpadea |
| T0 | Y0 | Parpadea el LED L0 |
| T1 | Y1 | Parpadea el LED L1 |
| T2 | Y2 | Parpadea el LED L2 |
| T3 | Y3 | Parpadea el LED L3 |

> ⚠️ **REVISAR:** Si los selectores provienen del codificador anterior, "ninguna tecla" y "T0" generan la misma dirección (00). Para que no parpadee ningún LED, `GS` u otra señal debe deshabilitar el 74LS138. Comprobar cómo se hizo en la simulación.

> 📝 **COMPLETAR:** Indicar qué entrada de habilitación recibió el reloj (G1, G2A o G2B) y cómo se conectaron los LED. Las salidas del 74LS138 son activas en bajo y la entrada de selección que no se usa (C) debe fijarse en GND.

#### 2.3. Simulación del multiplexor con 74LS153

Se implementó una función de tres variables con A y B como selectores y C como dato:

```text
F(A,B,C) = Σm(1,2,6,7)
```

| Entrada de datos | Valor conectado |
|:---:|:---:|
| 1C0 | C |
| 1C1 | NOT C |
| 1C2 | 0 (GND) |
| 1C3 | 1 (+5 V) |

| A | B | C | Entrada seleccionada | F |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1C0 | 0 |
| 0 | 0 | 1 | 1C0 | 1 |
| 0 | 1 | 0 | 1C1 | 1 |
| 0 | 1 | 1 | 1C1 | 0 |
| 1 | 0 | 0 | 1C2 | 0 |
| 1 | 0 | 1 | 1C2 | 0 |
| 1 | 1 | 0 | 1C3 | 1 |
| 1 | 1 | 1 | 1C3 | 1 |

> 🔎 **VERIFICAR:** En la hoja de datos del 74LS153, el selector **B** es el bit más significativo y **A** el menos significativo. Por eso la variable A de la función va al pin B del integrado, y la variable B al pin A. Las habilitaciones 1G y 2G son activas en bajo.

La segunda mitad del 74LS153 se usó como selector de cuatro fuentes: GND, +5 V, reloj de 1 Hz y reloj de 4 Hz. Así se comprobó que un multiplexor puede seleccionar niveles constantes y señales variables.

> 📝 **COMPLETAR:** Indicar qué fuente se conectó a cada entrada (2C0 a 2C3) y registrar lo observado en la salida 2Y.

#### 2.4. Diagnóstico de fallas

| Falla encontrada | Corrección |
|:---|:---|
| Orden invertido de las variables de selección del 74LS153. | Se corrigió la conexión. |
| Conexión incorrecta de la habilitación del 74LS138. | Se corrigió la conexión. |
| Conexión desplazada de un segmento del display. | Se corrigió la conexión. |

> 📝 **COMPLETAR:** Describir para cada falla el síntoma observado, cómo se detectó y la conexión final correcta.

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

> 🔎 **VERIFICAR:** Los ejercicios teóricos usan `Σm(1,2,5,7)` y la práctica usa `Σm(1,2,6,7)`. Confirmar que ambas funciones son intencionales.

---

### 4. 📷 Registro de evidencias

| Evidencia | Descripción | Estado |
|:---|:---|:---:|
| Montaje físico | 74LS148, 74LS04 y 74LS47 con display. | ⏳ Pendiente |
| Simulación del demultiplexor | 74LS138 con cuatro salidas. | ⏳ Pendiente |
| Simulación del multiplexor | Función lógica con 74LS153. | ⏳ Pendiente |
| Tablas de resultados | Valores previstos y observados. | ⏳ Pendiente |
| Diagnóstico de fallas | Errores y correcciones. | ⏳ Pendiente |

> 📝 **COMPLETAR:** Agregar fotografías y capturas. En las tablas de la práctica, separar las columnas de **valor previsto** y **valor observado**.

---

### 5. ❓ Dudas pendientes

- ¿Cómo se implementa un codificador cuando hay varias entradas activas simultáneamente?
- ¿Cómo se construye la tabla de verdad completa de un decodificador BCD a siete segmentos?
- ¿Cómo se implementa el decodificador BCD a siete segmentos en Logisim-evolution?
- ¿Qué procedimiento permite simplificar una función antes de implementarla con un multiplexor?

---

### 6. 📝 Conclusión

El estudio de la selección y codificación de datos permitió comprender los circuitos combinacionales que administran información digital. Se identificaron las diferencias entre multiplexores, demultiplexores, codificadores y decodificadores, y se conoció el funcionamiento de los displays de siete segmentos. Además, se comprobó que los multiplexores no solo seleccionan señales, sino que también permiten implementar funciones lógicas.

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
| **Objetivo** | Comprobar mediante simulación cómo los latches SR y D almacenan un bit, cómo responden a distintas secuencias de entrada y qué ocurre en el estado prohibido. |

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

**Actividades contempladas en la práctica:**

1. Construir en simulación latches SR y D con compuertas universales.
2. Comprobar el almacenamiento de un bit ante distintas secuencias de entrada.
3. Identificar el estado prohibido del latch SR.
4. Incorporar una señal de reloj generada con un temporizador 555.
5. Verificar el comportamiento de los circuitos mediante sus salidas.

> 📝 **COMPLETAR:** Indicar el simulador utilizado, la secuencia de entradas aplicada, los valores de RA, RB y C, y los resultados observados.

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

> ⚠️ **REVISAR:** La práctica pide **compuertas universales**. La opción A usa además AND y NOT, por lo que la opción B (cuatro compuertas NAND) se ajusta mejor a ese requisito.

---

### 4. 📷 Registro de evidencias

| Evidencia | Descripción | Estado |
|:---|:---|:---:|
| Simulación del latch SR | Circuito con compuertas universales. | ⏳ Pendiente |
| Simulación del latch D | Almacenamiento de un bit. | ⏳ Pendiente |
| Tabla de resultados | Respuesta ante diferentes entradas. | ⏳ Pendiente |
| Estado prohibido | Comportamiento de ambas salidas. | ⏳ Pendiente |
| Señal de reloj | 555 en configuración astable. | ⏳ Pendiente |

> 📝 **COMPLETAR:** Agregar las capturas de las simulaciones y los resultados realmente obtenidos.

---

### 5. ❓ Dudas pendientes

- ¿Por qué el latch SR presenta un estado prohibido cuando sus dos entradas se activan a la vez?
- ¿Qué ventajas tiene un latch D frente a un latch SR?
- ¿Cuál es la diferencia entre un circuito sensible al nivel y uno disparado por flanco?
- ¿Cómo afectan los tiempos de establecimiento y mantenimiento a un circuito secuencial?
- ¿Cómo se modifica la frecuencia de la señal generada con el 555?

---

### 6. 📝 Conclusión

La lógica secuencial permite que un circuito recuerde información gracias a la realimentación. Los latches SR almacenan un bit mediante órdenes de establecimiento y reinicio, y el latch D simplifica su control y evita la combinación prohibida. La señal de reloj y los parámetros de tiempo son la base para sincronizar circuitos más complejos.

> 📝 **COMPLETAR:** Añadir una conclusión sobre lo observado al realizar la práctica APE 006.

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

**Título:** Flip-flops y disparo por flanco.

**Actividades contempladas en la práctica:**

1. Simular flip-flops D y JK.
2. Comparar el comportamiento ante flancos de subida y de bajada.
3. Experimentar con las entradas asíncronas PRESET y CLEAR.
4. Comparar el funcionamiento de un latch con el de un flip-flop.

**Aspectos que se deben comprobar:**

- El cambio de estado ocurre en el flanco correspondiente.
- El flip-flop D almacena el valor de su entrada.
- El flip-flop JK realiza mantenimiento, SET, RESET y conmutación.
- Las entradas asíncronas modifican la salida sin depender del reloj.

> 📝 **COMPLETAR:** Indicar el simulador, los componentes utilizados y lo observado en cada prueba.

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

| Evidencia | Descripción | Estado |
|:---|:---|:---:|
| Captura 1 | Simulación del flip-flop D. | ⏳ Pendiente |
| Captura 2 | Simulación del flip-flop JK. | ⏳ Pendiente |
| Captura 3 | Comprobación de los flancos de reloj. | ⏳ Pendiente |
| Captura 4 | Prueba de las entradas asíncronas. | ⏳ Pendiente |
| Captura 5 | Comparación entre latch y flip-flop. | ⏳ Pendiente |

> 📝 **COMPLETAR:** Agregar las capturas y observaciones obtenidas durante la simulación.

---

### 5. ❓ Dudas pendientes

- ¿Qué diferencias hay entre los flip-flops activados por flanco de subida y por flanco de bajada?
- ¿Cómo se reconoce el tipo de flanco en el símbolo lógico?
- ¿Qué consecuencias tiene activar a la vez PRESET y CLEAR?
- ¿Cómo se convierte un flip-flop de un tipo a otro con lógica combinacional?

---

### 6. 📝 Conclusión

Los flip-flops son elementos fundamentales de los circuitos secuenciales porque almacenan información y cambian de estado en sincronía con una señal de reloj. Se estudiaron los tipos D, JK y T, sus tablas características y de excitación, las entradas asíncronas y su diferencia con los latches. Estos conceptos son la base para diseñar circuitos secuenciales más complejos.

> 📝 **COMPLETAR:** Añadir una conclusión sobre lo observado al realizar la práctica APE 007.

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

**Título:** Diseño de una máquina de estados finitos.

**Actividades contempladas en la práctica:**

1. Convertir un requerimiento de control en un diagrama de estados.
2. Elaborar la tabla de transiciones.
3. Asignar códigos binarios a los estados.
4. Obtener las ecuaciones de entrada de los flip-flops.
5. Simplificar las ecuaciones con mapas de Karnaugh.
6. Implementar y simular el circuito.
7. Comprobar que las transiciones correspondan al comportamiento esperado.

**Aspectos que se deben comprobar:**

- Cada combinación de entradas produce la transición correspondiente.
- El circuito conserva su estado entre flancos de reloj.
- Las salidas responden según el modelo seleccionado.
- Las ecuaciones representan correctamente la tabla de estados.

> 🔎 **VERIFICAR:** Confirmar en la guía si el detector de secuencia 101 es el requerimiento asignado para la APE 008 o solo un ejercicio de estudio.

---

### 3. 💡 Ejercicios y circuitos resueltos

> **Tipo:** resuelto teóricamente.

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

| Evidencia | Descripción | Estado |
|:---|:---|:---:|
| Captura 1 | Diagrama de estados. | ⏳ Pendiente |
| Captura 2 | Tabla de transiciones y asignación binaria. | ⏳ Pendiente |
| Captura 3 | Mapas de Karnaugh y ecuaciones. | ⏳ Pendiente |
| Captura 4 | Implementación con flip-flops. | ⏳ Pendiente |
| Captura 5 | Simulación de las transiciones. | ⏳ Pendiente |

> 📝 **COMPLETAR:** Incorporar las capturas y observaciones obtenidas durante la práctica.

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

> 📝 **COMPLETAR:** Añadir una conclusión sobre lo observado al simular el circuito de la práctica APE 008.

[⬅ Semana 8](#semana-8) · [⬆ Volver al índice](#-índice-de-contenidos)

</details>

---

[⬅ Volver al inicio](../README.md)
