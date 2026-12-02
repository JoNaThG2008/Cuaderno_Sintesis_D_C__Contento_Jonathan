# Unidad 2 – Semana 5
## Selección y codificación de datos

### 1. Introducción

En esta semana se estudio los circuitos combinacionales utilizados para seleccionar, distribuir, codificar y decodificar información digital, se analizó el funcionamiento de los multiplexores, demultiplexores, codificadores, decodificadores y displays de siete segmentos. También se estudió la implementación de funciones lógicas mediante multiplexores.

---

### 2.  Contenidos estudiados

#### 2.1. Multiplexores (MUX)

Un multiplexor es un circuito combinacional que permite seleccionar una de varias entradas de datos y transmitirla hacia una única salida. 

**Características principales:**
- Posee varias entradas de datos y una sola salida.
- Utiliza líneas selectoras para determinar qué entrada será transmitida.
- La cantidad de entradas depende del número de selectores, siguiendo la expresión:

$$
N = 2^n
$$

**Ejemplo: Multiplexor 4:1**

Tiene cuatro entradas (I0, I1, I2, I3), dos selectores (S1, S0) y una salida (Y).

| S1 | S0 | Salida seleccionada |
|:---:|:---:|:---:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

**Expresión booleana:**

$$

Y = \overline{S_1}\overline{S_0}I_0
+ \overline{S_1}S_0I_1
+ S_1\overline{S_0}I_2
+ S_1S_0I_3
  
$$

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

**Características
 [⬅ Volver al inicio](../README.md)
