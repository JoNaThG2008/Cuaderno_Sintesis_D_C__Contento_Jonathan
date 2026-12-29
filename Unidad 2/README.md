# Unidad 2 –

<details>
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
<details>
<summary><strong>🔵 SEMANA 7: Análisis de la lógica secuencial </strong></summary>
  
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
  </details>
 [⬅ Volver al inicio](../README.md)
