# Unidad 2 – Semana 5
## Selección y codificación de datos

### 1. Introducción

En esta semana se estudian los circuitos combinacionales utilizados para seleccionar, distribuir, codificar y decodificar información digital. Estos dispositivos permiten gestionar diferentes señales de entrada y generar respuestas específicas según las combinaciones binarias aplicadas.

Se analizaron los principios de funcionamiento de los multiplexores, demultiplexores, codificadores, decodificadores y displays de siete segmentos. También se estudió la implementación de funciones lógicas mediante multiplexores.

---

### 2. Síntesis de los contenidos estudiados

#### 2.1. Multiplexores (MUX)

Un multiplexor es un circuito combinacional que permite seleccionar una de varias entradas de datos y transmitirla hacia una única salida. La selección se realiza mediante líneas de control o selectores.

**Características principales:**
- Posee varias entradas de datos y una sola salida.
- Utiliza líneas selectoras para determinar qué entrada será transmitida.
- La cantidad de entradas depende del número de selectores, siguiendo la expresión \(N=2^n\).

**Ejemplo: Multiplexor 4:1**

Tiene cuatro entradas (I0, I1, I2, I3), dos selectores (S1, S0) y una salida (Y).

| S1 | S0 | Salida seleccionada |
|:---:|:---:|:---:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

**Expresión booleana:**

\[
Y=\overline{S_1}\overline{S_0}I_0+
\overline{S_1}S_0I_1+
S_1\overline{S_0}I_2+
S_1S_0I_3
\]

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

\[
Y_1=D_2+D_3
\]

\[
Y_0=D_1+D_3
\]

#### 2.4. Decodificadores (Decoder)

Un decodificador es un circuito combinacional que recibe una combinación binaria como entrada y activa una salida específica correspondiente a dicha combinación.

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

\[
Y_0=\overline A\overline B
\]

\[
Y_1=\overline AB
\]

\[
Y_2=A\overline B
\]

\[
Y_3=AB
\]

#### 2.5. Displays de siete segmentos

Un display de siete segmentos es un dispositivo de visualización que permite representar números mediante siete segmentos luminosos identificados con las letras a, b, c, d, e, f y g.

Se puede utilizar un decodificador BCD a siete segmentos para convertir una entrada binaria de cuatro bits en las señales necesarias para representar los dígitos decimales del 0 al 9.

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

\[
F(A,B,C)=\sum m(1,2,5,7)
\]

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

### 4. Circuitos resueltos por técnica

En esta sección se registran los circuitos desarrollados para demostrar el funcionamiento de cada dispositivo estudiado.

| Técnica | Circuito propuesto | Estado |
|---|---|:---:|
| Multiplexor | Multiplexor 4:1 | Por documentar |
| Demultiplexor | Demultiplexor 1:4 | Por documentar |
| Codificador | Codificador 4:2 | Por documentar |
| Decodificador | Decodificador 2:4 | Por documentar |
| Display de siete segmentos | Decodificador BCD a siete segmentos | Por documentar |
| Implementación con MUX | Función lógica de tres variables mediante MUX 8:1 | Por documentar |

*Nota: los circuitos deberán acompañarse de sus respectivos diagramas, tablas de verdad y explicaciones de funcionamiento. Las simulaciones se registrarán cuando hayan sido realizadas.*

---

### 5. Registro de prácticas y actividades

En este apartado se documentan las actividades prácticas relacionadas con los contenidos de la semana, incluyendo los ejercicios realizados y las simulaciones desarrolladas en Logisim-evolution.

**Actividades por registrar:**
- Diseño y comprobación de multiplexores.
- Diseño y comprobación de demultiplexores.
- Construcción de codificadores y decodificadores.
- Representación de números mediante displays de siete segmentos.
- Implementación de funciones lógicas utilizando multiplexores.

---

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
 [⬅ Volver al inicio](../README.md)
