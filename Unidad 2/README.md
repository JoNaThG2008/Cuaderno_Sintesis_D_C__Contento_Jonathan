# 📘 Unidad 2 – Diseño de circuitos
## Introducción

En esta unidad se estudian diferentes técnicas utilizadas en el diseño de circuitos digitales. Se comienza con los sistemas de selección y codificación de datos, mediante dispositivos como multiplexores, demultiplexores, codificadores y decodificadores. Posteriormente, se aborda la lógica secuencial, que permite almacenar información y controlar el comportamiento de un circuito mediante señales de reloj y estados internos.

A lo largo de las semanas se desarrollan conceptos teóricos y ejercicios prácticos para comprender cómo funcionan estos circuitos, cómo se representan mediante tablas y diagramas, y cómo se aplican en el diseño de sistemas digitales.

### 📚 Contenido de la unidad

- <details>
  <summary><strong>🔵 SEMANA 5: Selección y codificación de datos</strong></summary>

### 1. Introducción

En esta semana se estudio los circuitos combinacionales utilizados para seleccionar, distribuir, codificar y decodificar información digital, se analizó el funcionamiento de los multiplexores, demultiplexores, codificadores, decodificadores y displays de siete segmentos. También se estudió la implementación de funciones lógicas mediante multiplexores.

---

### 2. Síntesis de los contenidos estudiados

#### 2.1. Multiplexores (MUX)

Un multiplexor es un circuito combinacional que permite seleccionar una de varias entradas de datos y transmitirla hacia una única salida. La selección se realiza mediante líneas de control o selectores.

**Características principales:**
- Posee varias entradas de datos y una sola salida.
- Utiliza líneas selectoras para determinar qué entrada será transmitida.
- La cantidad de entradas depende del número de selectores, siguiendo la expresión:

```text
N = 2^n
```

Donde:
- N = cantidad de entradas.
- n = cantidad de selectores.

**Ejemplo: Multiplexor 4:1**

Tiene cuatro entradas (I0, I1, I2, I3), dos selectores (S1, S0) y una salida (Y).

| S1 | S0 | Salida seleccionada |
|:---:|:---:|:---:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

**Expresión booleana:**

```text
Y = (NOT S1 AND NOT S0 AND I0)
  OR (NOT S1 AND S0 AND I1)
  OR (S1 AND NOT S0 AND I2)
  OR (S1 AND S0 AND I3)
```

#### 2.2. Demultiplexores (DEMUX)

Un demultiplexor es un circuito combinacional que recibe una única entrada de datos y la distribuye hacia una de varias salidas, dependiendo de los selectores.

**Características principales:**
- Posee una entrada de datos y varias salidas.
- Los selectores determinan qué salida recibirá la señal.
- Es considerado el proceso inverso al multiplexor en cuanto a distribución de datos.

**Ejemplo: Demultiplexor 1:4**

| S1 | S0 | Salida que recibe D |
|:---:|:---:|:---:|
| 0 | 0 | Y0 |
| 0 | 1 | Y1 |
| 1 | 0 | Y2 |
| 1 | 1 | Y3 |

Cuando la entrada D está en 1, únicamente la salida seleccionada toma ese valor. Si D está en 0, todas las salidas permanecen en 0.

#### 2.3. Codificadores (Encoder)

Un codificador es un circuito combinacional que convierte una entrada activa en una representación binaria de menor cantidad de bits. 
Para decirlo de manera simple se podría decir que transforma el lenguaje "humano" al lenguaje "maquina" (bits). 

**Características principales:**
- Tiene varias entradas y un conjunto reducido de salidas.
- Cada entrada representa un código binario específico.
- Un codificador básico supone que solamente una entrada está activa a la vez.
- Los codificadores con prioridad permiten resolver situaciones en las que varias entradas están activas simultáneamente.

**Ejemplo: Codificador 4:2**

| D3 | D2 | D1 | D0 | Y1 | Y0 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

**Expresiones booleanas:**

```text
Y1 = D2 OR D3
Y0 = D1 OR D3
```

#### 2.4. Decodificadores (Decoder)

Un decodificador es un circuito combinacional que recibe una combinación binaria como entrada y activa una salida específica correspondiente a dicha combinación.
De manera sencilla convierte el lenguaje "maquina" a lenguaje "humano".

**Características principales:**
- Tiene un conjunto de entradas binarias y varias salidas.
- Cada combinación de entrada activa una salida determinada.
- Generalmente, solamente una salida permanece activa para cada combinación válida.

**Ejemplo: Decodificador 2:4**

| A | B | Y0 | Y1 | Y2 | Y3 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

**Expresiones booleanas:**

```text
Y0 = NOT A AND NOT B
Y1 = NOT A AND B
Y2 = A AND NOT B
Y3 = A AND B

```

#### 2.5. Displays de siete segmentos

Un display de siete segmentos es un dispositivo de visualización que permite representar números mediante siete segmentos luminosos identificados con las letras a, b, c, d, e, f y g.

Se puede utilizar un decodificador BCD a siete segmentos para convertir una entrada binaria de cuatro bits en las señales necesarias para representar los dígitos del 0 al 9 de forma decimal.

**Características principales:**
- Está compuesto por siete segmentos.
- Utiliza combinaciones de señales para representar números.
- Puede ser de cátodo común o ánodo común.
- En un display de cátodo común, un nivel lógico 1 enciende el segmento; en uno de ánodo común, un nivel lógico 0 lo enciende.

**Tabla de representación para cátodo común:**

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

---

### 3. Implementación de funciones lógicas mediante multiplexores

Los multiplexores también pueden utilizarse para implementar funciones booleanas. Para ello, se emplean las variables de la función como selectores y se asignan valores a las entradas de datos según la tabla de verdad.

**Ejemplo:**

Implementar la siguiente función:

```text
F(A,B,C) = Σm(1,2,5,7)
```

Se utiliza un multiplexor 8:1, empleando las variables A, B y C como selectores.

| Entrada | A | B | C | Valor de F | Entrada del MUX |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | I0 = 0 |
| 1 | 0 | 0 | 1 | 1 | I1 = 1 |
| 2 | 0 | 1 | 0 | 1 | I2 = 1 |
| 3 | 0 | 1 | 1 | 0 | I3 = 0 |
| 4 | 1 | 0 | 0 | 0 | I4 = 0 |
| 5 | 1 | 0 | 1 | 1 | I5 = 1 |
| 6 | 1 | 1 | 0 | 0 | I6 = 0 |
| 7 | 1 | 1 | 1 | 1 | I7 = 1 |

De esta manera, el multiplexor reproduce el comportamiento de la función lógica mediante la selección de sus entradas de datos.

---

### 4. Actividades
#### Actividad práctico-experimental (APE 005)

**Título:** Codificación, decodificación y encaminamiento de datos.

La actividad práctico-experimental de esta semana consistió en el diseño, montaje y simulación de circuitos combinacionales relacionados con la selección y codificación de datos. Se trabajó con circuitos integrados de la familia 74LS, comprobando su funcionamiento mediante un montaje físico en protoboard y simulaciones.

#### 4.1. Montaje físico: codificador y display de siete segmentos

Se construyó un circuito utilizando los siguientes componentes:

- **74LS148:** codificador de prioridad de 8 a 3 líneas.
- **74LS04:** circuito integrado con seis inversores.
- **74LS47:** decodificador BCD a siete segmentos.
- **Display de siete segmentos de ánodo común.**
- Pulsadores para representar las entradas y un LED indicador de tecla presionada.

El funcionamiento del circuito consistió en presionar una de cuatro teclas (T0, T1, T2 o T3). El codificador 74LS148 generaba el código correspondiente a la entrada activa. Debido a que sus salidas trabajan con lógica activa en bajo, se utilizaron dos inversores del 74LS04 para adaptar las señales antes de enviarlas al 74LS47.

Finalmente, el 74LS47 interpretaba el código y activaba los segmentos necesarios para representar el número correspondiente en el display.

**Resultados obtenidos:**

| Tecla presionada | Código después de los inversores | Número mostrado |
|:---:|:---:|:---:|
| Ninguna | 00 | 0 |
| T0 | 00 | 0 |
| T1 | 01 | 1 |
| T2 | 10 | 2 |
| T3 | 11 | 3 |

También se comprobó el funcionamiento de la prioridad cuando se presionaban varias teclas simultáneamente. En estos casos prevalecía la entrada de mayor índice.

#### 4.2. Simulación del demultiplexor 74LS138

Se utilizó el circuito integrado 74LS138 para comprobar su funcionamiento como demultiplexor.

Mediante las líneas de selección se determinaba cuál de las cuatro salidas debía activarse. Se utilizó una señal de reloj de 1 Hz como entrada de datos, conectada a una entrada de habilitación del integrado.

**Resultados de la simulación:**

| Tecla | Salida seleccionada | Resultado |
|:---:|:---:|:---|
| Ninguna | Ninguna | Ningún LED parpadea |
| T0 | Y0 | LED L0 parpadea |
| T1 | Y1 | LED L1 parpadea |
| T2 | Y2 | LED L2 parpadea |
| T3 | Y3 | LED L3 parpadea |

Esta simulación permitió comprobar cómo una única señal puede distribuirse hacia diferentes salidas dependiendo de las líneas de selección.

#### 4.3. Simulación del multiplexor 74LS153

Se utilizó el multiplexor 74LS153 para implementar una función lógica de tres variables, utilizando A y B como líneas de selección y C como variable de datos.

**Función implementada:**

```text
F(A,B,C) = Σm(1,2,6,7)
```

**Asignación de las entradas del multiplexor:**

| Entrada de datos | Valor conectado |
|:---:|:---:|
| 1C0 | C |
| 1C1 | NOT C |
| 1C2 | 0 (GND) |
| 1C3 | 1 (+5 V) |

**Resultados de la simulación:**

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

Además, se utilizó la segunda mitad del 74LS153 como selector de cuatro fuentes, conectando diferentes señales a sus entradas:

- GND: nivel lógico 0.
- +5 V: nivel lógico 1.
- Reloj de 1 Hz.
- Reloj de 4 Hz.

De esta manera, se comprobó que el multiplexor puede seleccionar tanto niveles lógicos constantes como señales variables.

#### 4.4. Diagnóstico de fallas

Durante las pruebas se identificaron y corrigieron algunos errores de conexión:

- Inversión del orden de las variables de selección en el 74LS153.
- Conexión incorrecta de la señal de habilitación del 74LS138.
- Desplazamiento de una conexión correspondiente a un segmento del display.

La corrección de estos errores permitió obtener los resultados esperados en las simulaciones y en el montaje físico.

---

### 5. Registro de evidencias y resultados

La actividad se documentó mediante tablas de resultados, comprobaciones de funcionamiento, simulaciones y fotografías del montaje.

**Evidencias que se incorporan al cuaderno:**

| Evidencia | Descripción |
|---|---|
| Montaje físico | Circuito integrado por el 74LS148, 74LS04 y 74LS47 con display. |
| Simulación del demultiplexor | Funcionamiento del 74LS138 con cuatro salidas. |
| Simulación del multiplexor | Implementación de la función lógica mediante el 74LS153. |
| Tablas de resultados | Comparación de los valores predichos y observados. |
| Diagnóstico de fallas | Errores encontrados y correcciones realizadas. |



### 6. Registro de dudas pendientes

Las siguientes preguntas quedan registradas para su posterior revisión:

- ¿Cómo se implementa un codificador cuando existen varias entradas activas simultáneamente?
- ¿Cómo se construye la tabla de verdad completa de un decodificador BCD a siete segmentos?
- ¿Cómo se implementa el decodificador BCD a siete segmentos en Logisim-evolution?
- ¿Qué procedimiento permite simplificar una función lógica antes de implementarla mediante un multiplexor?

---

### 7. Conclusión

El estudio de la selección y codificación de datos permitió comprender el funcionamiento de diferentes circuitos combinacionales utilizados para administrar información digital. Se identificaron las diferencias entre multiplexores, demultiplexores, codificadores y decodificadores, además de conocer el funcionamiento de los displays de siete segmentos.

Asimismo, se comprendió que los multiplexores no solamente permiten seleccionar señales de entrada, sino que también pueden utilizarse para implementar funciones lógicas, convirtiéndose en una herramienta útil para el diseño de circuitos digitales.

</details>
\<details>
&#x20; \<summary>\<strong>🟢 SEMANA 7: Análisis de la lógica secuencial\</strong>\</summary>
## 1. Síntesis teórica

En esta semana se inició el estudio de la lógica secuencial, que se diferencia de la lógica combinacional porque su salida no depende únicamente de las entradas actuales, sino también del estado anterior del circuito. Esto permite almacenar información y construir sistemas capaces de recordar estados.

### 1.1. Latches y almacenamiento de información

Un latch es un circuito secuencial capaz de almacenar un bit de información (0 o 1). Su funcionamiento se basa en la realimentación, es decir, parte de sus salidas se conecta nuevamente a sus entradas para conservar el estado almacenado.

A diferencia de los flip-flops, los latches son dispositivos sensibles al nivel de una señal de habilitación y no exclusivamente a un flanco de reloj.

### 1.2. Latch SR con compuertas NOR

El latch SR está formado por dos compuertas NOR conectadas mediante realimentación. Tiene dos entradas:

- S (Set): permite establecer la salida Q en 1.
- R (Reset): permite establecer la salida Q en 0.

Su funcionamiento es el siguiente:

| S | R | Q siguiente | Estado |
|---|---|---|---|
| 0 | 0 | Q anterior | Mantiene |
| 0 | 1 | 0 | Reinicio |
| 1 | 0 | 1 | Establecer |
| 1 | 1 | No permitido | Prohibido |

La combinación S = 1 y R = 1 es un estado prohibido porque ambas salidas del circuito pasan a 0, perdiéndose la condición de complementariedad entre Q y Q negada.

### 1.3. Latch SR con compuertas NAND

También se puede construir un latch SR utilizando dos compuertas NAND. En este caso, las entradas son activas en bajo y se representan como S̅ y R̅.

| S̅ | R̅ | Q siguiente | Estado |
|---|---|---|---|
| 1 | 1 | Q anterior | Mantiene |
| 0 | 1 | 1 | Establecer |
| 1 | 0 | 0 | Reinicio |
| 0 | 0 | No permitido | Prohibido |

La principal diferencia con el latch construido con NOR es que las entradas de control son activas en bajo. Por ello, las combinaciones de establecimiento y reinicio cambian.

### 1.4. Latch D

El latch D es una variante que utiliza una sola entrada de datos, denominada D, y una señal de habilitación E.

Su funcionamiento evita que las entradas de establecimiento y reinicio se activen simultáneamente. Cuando E está activa, el circuito permite que la salida siga el valor de D. Cuando E está desactivada, conserva el último valor almacenado.

| E | D | Q siguiente |
|---|---|---|
| 0 | X | Q anterior |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Donde X representa cualquier valor, porque la entrada D no afecta al circuito mientras está deshabilitado.

### 1.5. Señal de reloj y diagramas de tiempo

Una señal de reloj es una señal periódica que alterna entre los niveles lógicos 0 y 1. Se utiliza para establecer referencias temporales en los circuitos digitales.

Algunas de sus características principales son:

- **Período (T):** tiempo que tarda en completarse un ciclo.
- **Frecuencia (f):** cantidad de ciclos que ocurren por segundo.
- **Ciclo de trabajo:** porcentaje del período durante el cual la señal permanece en nivel alto.

La relación entre período y frecuencia es:

```text
f = 1 / T
T = 1 / f
```

Los diagramas de tiempo permiten representar los cambios de las señales y observar cómo responde un circuito ante diferentes entradas.

También se estudian los siguientes tiempos:

- **Establecimiento (setup):** tiempo durante el cual una entrada debe permanecer estable antes del instante de referencia.
- **Mantenimiento (hold):** tiempo durante el cual la entrada debe continuar estable después del instante de referencia.
- **Propagación:** tiempo que tarda un cambio en la entrada en reflejarse en la salida.

### 1.6. Temporizador 555 en configuración astable

El circuito integrado 555 puede configurarse en modo astable para generar una señal periódica de reloj sin necesitar una señal externa de activación.

En esta configuración, el condensador se carga y descarga continuamente, provocando que la salida cambie entre los niveles alto y bajo.

Su frecuencia aproximada se calcula mediante:

```text
f = 1.44 / ((RA + 2RB) * C)
```

Donde:
- RA y RB representan las resistencias del circuito.
- C representa la capacitancia del condensador.

## 2. Actividad práctico-experimental (APE 006)

**Nombre de la práctica:** Almacenamiento de un bit con latches.

**Objetivo:** Comprobar el funcionamiento de los latches SR y D mediante simulación, observando cómo almacenan un bit, cómo responden ante diferentes secuencias de entrada y cómo se comportan frente a estados prohibidos.

**Actividades contempladas en la práctica:**

1. Construcción simulada de latches SR y D utilizando compuertas universales.
2. Comprobación del almacenamiento de un bit ante diferentes secuencias de entrada.
3. Identificación del estado prohibido del latch SR.
4. Incorporación de una señal de reloj generada mediante un temporizador 555.
5. Verificación del comportamiento de los circuitos mediante sus salidas.

## 3. Circuitos resueltos

### 3.1. Latch SR con compuertas NOR

**Datos:** Se desea almacenar un bit utilizando un latch SR construido con compuertas NOR.

**Funcionamiento:**

- Si S = 1 y R = 0, la salida Q se establece en 1.
- Si S = 0 y R = 1, la salida Q se establece en 0.
- Si S = 0 y R = 0, se conserva el estado anterior.
- Si S = 1 y R = 1, se presenta una condición prohibida.

**Resultado:** El circuito permite almacenar un bit mediante dos entradas de control y realimentación entre las compuertas.

### 3.2. Latch SR con compuertas NAND

**Datos:** Se desea almacenar un bit utilizando dos compuertas NAND con entradas activas en bajo.

**Funcionamiento:**

- Si S̅ = 0 y R̅ = 1, Q se establece en 1.
- Si S̅ = 1 y R̅ = 0, Q se establece en 0.
- Si ambas entradas son 1, conserva el estado anterior.
- Si ambas entradas son 0, se presenta una condición prohibida.

**Resultado:** El circuito realiza la misma función de almacenamiento que el latch NOR, pero utiliza entradas de control activas en bajo.

### 3.3. Latch D

**Datos:** Se desea almacenar el valor de una entrada D utilizando una señal de habilitación E.

Para construirlo a partir de un latch SR con NOR se utilizan las siguientes señales:

```text
S = E AND D

R = E AND NOT D
```

**Funcionamiento:**

- Cuando E = 0, las entradas del latch SR permanecen desactivadas y se conserva el valor anterior.
- Cuando E = 1, el valor de D determina el estado de la salida Q.
- Si D = 1, Q pasa a 1.
- Si D = 0, Q pasa a 0.

**Resultado:** El latch D permite almacenar un bit y evita la combinación prohibida del latch SR mediante el control de sus entradas.

## 4. Registro de evidencias y resultados

En esta sección se incorporarán las evidencias de la práctica APE 006.

| Evidencia | Descripción |
|---|---|
| Simulación del latch SR | Circuito construido con compuertas universales. |
| Simulación del latch D | Comprobación del almacenamiento de un bit. |
| Tabla de resultados | Respuesta de los circuitos ante diferentes entradas. |
| Estado prohibido | Identificación de la combinación no permitida del latch SR. |
| Señal de reloj | Incorporación del temporizador 555 en configuración astable. |

**Nota:** Se deben agregar las capturas de las simulaciones y los resultados realmente obtenidos durante la práctica.

## 5. Dudas pendientes

- ¿Por qué el latch SR presenta un estado prohibido cuando sus dos entradas se activan simultáneamente?
- ¿Qué ventajas tiene utilizar un latch D frente a un latch SR?
- ¿Cuál es la diferencia entre un circuito sensible al nivel y uno disparado por flanco?
- ¿Cómo afectan los tiempos de establecimiento y mantenimiento al funcionamiento de un circuito secuencial?
- ¿Cómo se puede modificar la frecuencia de una señal generada mediante el temporizador 555?

\</details>
\<details>
&#x20; \<summary>\<strong>🟣 SEMANA 8: Flip-flops disparados por flanco\</strong>\</summary>
---
<details>
  <summary><strong>📌 Información general</strong></summary>

**Tema:** Flip-flops disparados por flanco: D, JK y T. Entradas asíncronas. Tablas características y de excitación.

**Práctica:** APE 007 – Flip-flops y disparo por flanco.

**Objetivo:** Comprender el funcionamiento de los flip-flops, sus diferentes tipos y su utilización en circuitos secuenciales sincronizados mediante una señal de reloj.

</details>

## 1. 📖 Síntesis teórica

### 1.1. ¿Qué es un flip-flop?

Un flip-flop es un circuito lógico secuencial capaz de almacenar un bit de información. Su estado de salida cambia principalmente cuando recibe un evento específico de la señal de reloj, conocido como flanco.

A diferencia de un latch, que puede cambiar su estado mientras su señal de habilitación está activa, el flip-flop responde a un instante determinado de la señal de reloj.

**Características principales:**
- Almacena un bit de información.
- Posee dos salidas complementarias: Q y Q̅.
- Puede activarse por flanco de subida o de bajada.
- Se utiliza en registros, contadores y sistemas secuenciales.

### 1.2. Señal de reloj y tipos de flanco

La señal de reloj es una señal periódica que permite sincronizar los cambios de estado de los circuitos secuenciales.

Existen dos tipos principales de disparo:

- **Flanco de subida:** ocurre cuando la señal cambia de nivel bajo a nivel alto.
- **Flanco de bajada:** ocurre cuando la señal cambia de nivel alto a nivel bajo.

El tipo de flanco depende del diseño del flip-flop utilizado.

### 1.3. Tipos de flip-flops

#### 🔹 Flip-flop D (Data)

El flip-flop D almacena el valor presente en su entrada D cuando ocurre el flanco activo del reloj.

**Ecuación característica:**

```text
Q(t+1) = D
```

**Tabla característica:**

| D | Q(t+1) |
|---|---|
| 0 | 0 |
| 1 | 1 |

**Funcionamiento:** La salida toma el valor de la entrada D cuando se produce el flanco activo del reloj.

#### 🔹 Flip-flop JK

El flip-flop JK es una evolución del flip-flop SR. Permite mantener, establecer, reiniciar o invertir el estado de salida.

**Tabla característica:**

| J | K | Q(t+1) | Operación |
|---|---|---|---|
| 0 | 0 | Q(t) | Mantener |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | NOT Q(t) | Conmutar |

**Ecuación característica:**

```text
Q(t+1) = (J AND NOT Q) OR (NOT K AND Q)
```

**Funcionamiento:** Cuando J y K están en 1, la salida cambia al estado contrario en cada flanco activo del reloj.

#### 🔹 Flip-flop T (Toggle)

El flip-flop T cambia su estado cuando la entrada T está en 1 y conserva su estado cuando T está en 0.

**Tabla característica:**

| T | Q(t+1) | Operación |
|---|---|---|
| 0 | Q(t) | Mantener |
| 1 | NOT Q(t) | Conmutar |

**Ecuación característica:**

```text
Q(t+1) = T XOR Q(t)
```

**Funcionamiento:** Se utiliza principalmente en circuitos contadores, porque permite alternar el estado de salida en cada flanco activo cuando T vale 1.

### 1.4. Comparación de los flip-flops

| Tipo | Funcionamiento principal | Aplicación |
|---|---|---|
| D | Almacena el valor de su entrada. | Registros de datos. |
| JK | Permite mantener, establecer, reiniciar o conmutar. | Contadores y circuitos de control. |
| T | Alterna su estado cuando T = 1. | Contadores binarios. |

### 1.5. Entradas asíncronas: PRESET y CLEAR

Algunos flip-flops poseen entradas adicionales que permiten modificar su estado sin esperar un flanco de reloj.

- **PRESET (PRE):** establece la salida Q en 1.
- **CLEAR (CLR):** establece la salida Q en 0.

Estas entradas se conocen como asíncronas porque actúan independientemente de la señal de reloj.

**Tabla de funcionamiento conceptual:**

| PRE | CLR | Q | Operación |
|---|---|---|---|
| 0 | 0 | Según el reloj | Funcionamiento normal |
| 1 | 0 | 1 | Preset |
| 0 | 1 | 0 | Clear |
| 1 | 1 | No permitido en este modelo | Estado no válido |

**Nota:** Esta tabla supone entradas asíncronas activas en nivel alto. En circuitos integrados reales pueden ser activas en nivel bajo, por lo que es necesario revisar su hoja de datos.

### 1.6. Tabla de excitación

Las tablas de excitación permiten determinar qué valores deben colocarse en las entradas de un flip-flop para conseguir una transición determinada entre el estado actual y el siguiente.

**Flip-flop D:**

| Q(t) | Q(t+1) | D |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Flip-flop JK:**

| Q(t) | Q(t+1) | J | K |
|---|---|---|---|
| 0 | 0 | 0 | X |
| 0 | 1 | 1 | X |
| 1 | 0 | X | 1 |
| 1 | 1 | X | 0 |

**Flip-flop T:**

| Q(t) | Q(t+1) | T |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Nota:** La X representa una condición indiferente; puede tomar 0 o 1 sin afectar la transición deseada.

### 1.7. Diferencia entre latch y flip-flop

| Característica | Latch | Flip-flop |
|---|---|---|
| Activación | Por nivel de habilitación. | Por flanco de reloj. |
| Cambio de estado | Mientras está habilitado. | En el flanco activo. |
| Sincronización | Sensible al nivel. | Sensible al flanco. |
| Aplicaciones | Almacenamiento básico. | Registros y contadores sincronizados. |

---

## 2. 🧪 Actividad práctica APE 007 – Flip-flops y disparo por flanco

**Objetivo:** Comprobar el funcionamiento de los flip-flops y observar cómo responden ante diferentes señales de entrada y eventos de reloj.

### Actividades desarrolladas según la práctica

1. Simular flip-flops D y JK.
2. Comprobar el comportamiento ante flancos de subida y bajada.
3. Experimentar con las entradas asíncronas PRESET y CLEAR.
4. Comparar el funcionamiento de un latch con el de un flip-flop.

### Aspectos que se deben comprobar

- El cambio de estado ocurre en el flanco correspondiente.
- El flip-flop D almacena el valor de su entrada.
- El flip-flop JK permite realizar las operaciones de mantenimiento, SET, RESET y conmutación.
- Las entradas asíncronas pueden modificar la salida sin depender del reloj.

---

## 3. 💡 Circuitos y ejercicios resueltos

Los siguientes ejercicios permiten comprobar teóricamente el funcionamiento de cada tipo de flip-flop.

### Ejercicio 1. Flip-flop D

**Enunciado:** Un flip-flop D recibe la siguiente secuencia de valores en su entrada: 1, 0, 1, 1. Determinar la salida después de cada flanco activo del reloj, considerando que inicialmente Q = 0.

| Flanco | Entrada D | Salida Q |
|---|---|---|
| Inicial | - | 0 |
| 1 | 1 | 1 |
| 2 | 0 | 0 |
| 3 | 1 | 1 |
| 4 | 1 | 1 |

**Resultado:** La salida Q toma el valor de D en cada flanco activo del reloj.

### Ejercicio 2. Flip-flop JK

**Enunciado:** Un flip-flop JK inicia con Q = 0 y recibe las siguientes combinaciones de entrada: (1,0), (0,0), (1,1) y (0,1). Determinar la salida después de cada flanco activo.

| Flanco | J | K | Q(t) | Q(t+1) |
|---|---|---|---|---|
| Inicial | - | - | - | 0 |
| 1 | 1 | 0 | 0 | 1 |
| 2 | 0 | 0 | 1 | 1 |
| 3 | 1 | 1 | 1 | 0 |
| 4 | 0 | 1 | 0 | 0 |

**Resultado:** El flip-flop JK realiza las operaciones de SET, mantenimiento, conmutación y RESET según sus entradas.

### Ejercicio 3. Flip-flop T

**Enunciado:** Un flip-flop T inicia con Q = 0 y recibe la secuencia de entradas T = 1, 1, 0, 1, 0. Determinar el estado de salida después de cada flanco activo.

| Flanco | T | Q(t) | Q(t+1) |
|---|---|---|---|
| Inicial | - | - | 0 |
| 1 | 1 | 0 | 1 |
| 2 | 1 | 1 | 0 |
| 3 | 0 | 0 | 0 |
| 4 | 1 | 0 | 1 |
| 5 | 0 | 1 | 1 |

**Resultado:** La salida cambia cuando T = 1 y mantiene su estado cuando T = 0.

---

## 4. 📷 Registro de evidencias

En esta sección se incorporarán las evidencias correspondientes a la práctica APE 007.

| Evidencia | Descripción |
|---|---|
| Captura 1 | Simulación del flip-flop D. |
| Captura 2 | Simulación del flip-flop JK. |
| Captura 3 | Comprobación de los flancos de reloj. |
| Captura 4 | Prueba de las entradas asíncronas. |
| Captura 5 | Comparación entre latch y flip-flop. |

> **Pendiente:** Agregar las capturas y observaciones obtenidas durante la simulación.

---

## 5. ❓ Dudas pendientes

- ¿Qué diferencias existen entre los flip-flops activados por flanco de subida y los activados por flanco de bajada?
- ¿Cómo se determina el tipo de flanco de un flip-flop a partir de su símbolo lógico?
- ¿Qué consecuencias puede tener activar simultáneamente las entradas PRESET y CLEAR?
- ¿Cómo se puede convertir un flip-flop de un tipo a otro utilizando lógica combinacional?

---

## 6. 📝 Conclusión

Los flip-flops son elementos fundamentales de los circuitos secuenciales porque permiten almacenar información y modificar su estado de manera sincronizada con una señal de reloj. Se estudiaron los tipos D, JK y T, sus tablas características, tablas de excitación y entradas asíncronas.

Además, se identificaron las diferencias entre los latches y los flip-flops, comprendiendo la importancia del disparo por flanco en el diseño de sistemas digitales. Los ejercicios permiten reforzar su funcionamiento y sirven como base para el diseño de circuitos secuenciales más complejos.
\</details>
\<details>
&#x20; \<summary>\<strong>🟠 SEMANA 9: Análisis y diseño de circuitos secuenciales sincrónicos\</strong>\</summary>
---

<details>
  <summary><strong>📌 Información general</strong></summary>

**Tema:** Análisis y diseño de circuitos secuenciales sincrónicos mediante máquinas de estados finitos.

**Práctica:** APE 008 – Diseño de una máquina de estados finitos.

**Objetivo:** Comprender el funcionamiento de las máquinas de estados finitos y aplicar un procedimiento de diseño que permita transformar un problema de control en un circuito secuencial.

</details>

## 1. 📖 Síntesis teórica

### 1.1. ¿Qué es un circuito secuencial sincrónico?

Un circuito secuencial sincrónico es un sistema digital cuya salida depende tanto de las entradas actuales como del estado en el que se encontraba anteriormente.

Su funcionamiento está coordinado por una señal de reloj, que determina cuándo se actualiza el estado del circuito.

**Características principales:**
- Almacena información mediante flip-flops.
- Utiliza una señal de reloj para sincronizar los cambios de estado.
- Sus salidas pueden depender de las entradas actuales y del estado almacenado.
- Se utiliza en sistemas de control, detectores de secuencias y circuitos digitales.

### 1.2. Máquinas de estados finitos (FSM)

Una máquina de estados finitos (FSM, por sus siglas en inglés) es un modelo utilizado para representar el comportamiento de un circuito secuencial mediante un conjunto limitado de estados.

Cada estado representa una condición o situación del sistema. Dependiendo de las entradas recibidas, la máquina puede permanecer en el mismo estado o pasar a otro.

**Elementos principales:**

- **Estados:** representan las diferentes condiciones del sistema.
- **Entradas:** señales que influyen en las transiciones.
- **Transiciones:** cambios de un estado a otro.
- **Salidas:** respuestas que genera el circuito.
- **Reloj:** sincroniza las transiciones de estado.

### 1.3. Modelos Moore y Mealy

Existen dos modelos principales para diseñar máquinas de estados finitos.

#### 🔹 Modelo Moore

En una máquina Moore, las salidas dependen únicamente del estado actual.

**Características:**
- La salida está asociada a cada estado.
- Los cambios de salida se producen cuando cambia el estado.
- Puede necesitar más estados para representar un mismo comportamiento.

**Relación funcional:**

```text
Estado siguiente = f(Estado actual, Entradas)

Salida = f(Estado actual)
```

#### 🔹 Modelo Mealy

En una máquina Mealy, las salidas dependen del estado actual y de las entradas recibidas.

**Características:**
- Las salidas se determinan mediante el estado y las entradas.
- Puede necesitar menos estados que una máquina Moore.
- La salida puede cambiar cuando cambia una entrada, sin esperar necesariamente a una transición de estado.

**Relación funcional:**

```text
Estado siguiente = f(Estado actual, Entradas)

Salida = f(Estado actual, Entradas)
```

#### Comparación entre Moore y Mealy

| Característica | Moore | Mealy |
|---|---|---|
| Dependencia de la salida | Estado actual. | Estado actual y entradas. |
| Cambios de salida | Al cambiar de estado. | Al cambiar el estado o las entradas. |
| Diagrama | Salidas dentro de los estados. | Salidas en las transiciones. |
| Número de estados | Puede ser mayor. | Puede ser menor. |

### 1.4. Diagrama de estados

El diagrama de estados es una representación gráfica del funcionamiento de una máquina de estados finitos.

Utiliza símbolos para representar los estados y flechas para indicar las transiciones entre ellos.

**Elementos utilizados:**

- Círculos: representan los estados.
- Flechas: representan las transiciones.
- Etiquetas: indican las condiciones de entrada.
- Salidas: se representan dentro de los estados en Moore y sobre las transiciones en Mealy.

### 1.5. Tabla de transición de estados

La tabla de transición permite organizar el comportamiento de una máquina de estados.

Relaciona el estado actual y las entradas con el estado siguiente y las salidas correspondientes.

| Estado actual | Entrada | Estado siguiente | Salida |
|---|---|---|---|
| A | 0 | A | 0 |
| A | 1 | B | 0 |
| B | 0 | C | 0 |
| B | 1 | B | 0 |

*Nota: esta tabla es un ejemplo parcial. Las tablas completas deben incluir todas las combinaciones de entradas y estados.*

### 1.6. Procedimiento para diseñar una máquina de estados finitos

Para diseñar un circuito secuencial sincrónico se sigue un procedimiento ordenado:

1. **Analizar el problema:** identificar qué debe realizar el circuito, sus entradas y sus salidas.
2. **Definir los estados:** determinar las diferentes situaciones necesarias para representar el comportamiento.
3. **Construir el diagrama de estados:** representar gráficamente los estados y sus transiciones.
4. **Crear la tabla de estados:** organizar las transiciones y salidas.
5. **Asignar códigos binarios:** representar cada estado mediante combinaciones de bits.
6. **Seleccionar los flip-flops:** determinar qué tipo de flip-flop se utilizará.
7. **Construir las tablas de excitación:** obtener los valores necesarios en las entradas de los flip-flops.
8. **Simplificar las ecuaciones:** utilizar mapas de Karnaugh para obtener las funciones lógicas.
9. **Construir el circuito final:** implementar las ecuaciones mediante compuertas y flip-flops.
10. **Verificar el funcionamiento:** comprobar que el circuito cumpla con las transiciones establecidas.

---

## 2. 🧪 Actividad práctica APE 008 – Diseño de una máquina de estados finitos

**Objetivo:** Diseñar y simular una máquina de estados finitos a partir de un requerimiento de control, verificando sus transiciones y ecuaciones lógicas.

### Actividades contempladas en la práctica

1. Interpretar un requerimiento de control y convertirlo en un diagrama de estados.
2. Elaborar la tabla de transiciones.
3. Asignar códigos binarios a los estados.
4. Obtener las ecuaciones de entrada de los flip-flops.
5. Simplificar las ecuaciones mediante mapas de Karnaugh.
6. Implementar y simular el circuito.
7. Comprobar que las transiciones correspondan al comportamiento esperado.

### Aspectos que se deben comprobar

- Que cada combinación de entradas produzca la transición correspondiente.
- Que el circuito conserve correctamente su estado entre flancos de reloj.
- Que las salidas respondan de acuerdo con el modelo seleccionado.
- Que las ecuaciones obtenidas representen correctamente la tabla de estados.

---

## 3. 💡 Circuito resuelto: Detector de secuencia de tres bits

### 3.1. Planteamiento del problema

Diseñar una máquina de estados finitos que detecte la secuencia binaria **101** en una entrada serial X.

Cuando se complete la secuencia, la salida Z debe activarse durante la detección. Se utilizará una máquina Mealy y se permitirá detectar secuencias que se superpongan.

### 3.2. Definición de estados

Se necesitan tres estados para representar el progreso de la detección:

| Estado | Significado |
|---|---|
| A | No se ha detectado ningún bit inicial de la secuencia. |
| B | Se ha recibido el primer bit: 1. |
| C | Se ha recibido la secuencia parcial: 10. |

La máquina comienza en el estado A.

### 3.3. Diagrama de estados

Las transiciones se representan con el formato `Entrada/Salida`.

```text
             1/0
        ┌───────────┐
        ▼           │
      ┌─────┐     ┌─────┐
 ┌───►│  A  │────►│  B  │
 │    └─────┘ 1/0 └─────┘
 │       ▲           │
 │       │           │ 0/0
 │       │           ▼
 │       │         ┌─────┐
 │       └── 0/0 ──│  C  │
 │                 └─────┘
 │                    │
 └────────── 1/1 ─────┘
```

**Interpretación:**
- Desde A, si llega 0, permanece en A.
- Desde A, si llega 1, pasa a B.
- Desde B, si llega 1, permanece en B porque ese bit puede iniciar una nueva secuencia.
- Desde B, si llega 0, pasa a C.
- Desde C, si llega 0, regresa a A.
- Desde C, si llega 1, detecta la secuencia 101, activa Z y pasa a B para permitir superposición.

### 3.4. Tabla de transición de estados

| Estado actual | X | Estado siguiente | Z |
|---|---|---|---|
| A | 0 | A | 0 |
| A | 1 | B | 0 |
| B | 0 | C | 0 |
| B | 1 | B | 0 |
| C | 0 | A | 0 |
| C | 1 | B | 1 |

### 3.5. Asignación de estados

Para implementar el circuito se asignan códigos binarios a los estados.

Se utilizarán dos flip-flops D:

| Estado | Q1 | Q0 |
|---|---|---|
| A | 0 | 0 |
| B | 0 | 1 |
| C | 1 | 0 |
| No utilizado | 1 | 1 |

### 3.6. Tabla de transición binaria

| Q1 | Q0 | X | Q1 siguiente | Q0 siguiente | Z |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 |

### 3.7. Obtención de las ecuaciones

Como se utilizarán flip-flops D, las entradas de cada flip-flop corresponden directamente al estado siguiente:

```text
D1 = Q1 siguiente

D0 = Q0 siguiente
```

A partir de la tabla de transición y considerando el estado no utilizado como condición indiferente para la simplificación, se obtienen:

**Ecuación para el primer flip-flop:**

```text
D1 = NOT Q1 AND Q0 AND NOT X
```

**Ecuación para el segundo flip-flop:**

```text
D0 = X
```

**Ecuación de salida:**

```text
Z = Q1 AND NOT Q0 AND X
```

### 3.8. Esquema lógico del circuito

El circuito se compone de:

- Dos flip-flops D para almacenar el estado actual.
- Compuertas lógicas para implementar D1.
- Una conexión directa de X a D0.
- Compuertas lógicas para obtener la salida Z.
- Una señal de reloj común para ambos flip-flops.
- Un mecanismo de inicialización para comenzar en el estado A.

**Resultado esperado:** El circuito debe activar Z cuando recibe la secuencia 101 y regresar al estado B para permitir detectar una nueva secuencia que comparta el último bit de la anterior.

---

## 4. 📷 Registro de evidencias

En esta sección se incorporarán las evidencias correspondientes a la práctica APE 008.

| Evidencia | Descripción |
|---|---|
| Captura 1 | Diagrama de estados de la máquina diseñada. |
| Captura 2 | Tabla de transiciones y asignación binaria. |
| Captura 3 | Mapas de Karnaugh y ecuaciones simplificadas. |
| Captura 4 | Implementación del circuito con flip-flops. |
| Captura 5 | Simulación y comprobación de las transiciones. |

> **Pendiente:** Incorporar las capturas y observaciones obtenidas durante la práctica.

---

## 5. ❓ Dudas pendientes

- ¿Cómo determinar la cantidad mínima de estados que necesita una máquina de estados finitos?
- ¿En qué situaciones conviene utilizar el modelo Moore en lugar del modelo Mealy?
- ¿Cómo se realiza correctamente la asignación binaria de estados?
- ¿Qué sucede cuando el circuito llega a un estado no utilizado?
- ¿Cómo influye la selección del tipo de flip-flop en las ecuaciones del circuito?

---

## 6. 📝 Conclusión

Las máquinas de estados finitos permiten representar y diseñar circuitos secuenciales capaces de responder a diferentes condiciones de entrada mediante estados y transiciones. Durante esta semana se estudiaron los modelos Moore y Mealy, sus diferencias y el procedimiento necesario para transformar un problema de control en un circuito digital.

El detector de secuencia 101 permitió aplicar estos conocimientos mediante la definición de estados, la construcción de tablas de transición, la asignación binaria y la obtención de ecuaciones lógicas. Estos procedimientos constituyen una base importante para diseñar sistemas digitales de control más complejos.
  </details>
 [⬅ Volver al inicio](../README.md)
