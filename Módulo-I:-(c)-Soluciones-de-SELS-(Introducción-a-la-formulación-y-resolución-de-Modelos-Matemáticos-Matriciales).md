
# Matemática Aplicada (Introducción a la Modelación Matemática en Cs. Ambientales) 
- Comisión Ecología: Dr. Leandro Giordano / Prof. Silvana Ávila

## Módulo I: Sistemas de Ecuaciones Lineales y Modelos Matriciales

### Objetivo

* Aprender a formular y operar modelos matemáticos para la estimación de magnitudes físicas, ecológicas o demográficas, mediante el uso de sistemas de ecuaciones lineales y su representación matricial

### Aplicaciones

1. Hallar el conjunto soluciones posibles para un sistema de ecuaciones lineales que caracteriza una situación específica en tiempo o espacio [modelos estáticos]
    
    * Ejemplos: Estimar la distribución de individuos de distintas poblaciones en distintos sitios de acuerdo al stock disponible en cada sitio y a la cantidades necesarias por cada individuo de la población, interpolación espacial o temporal de valores de magnitudes físicas o ambientales formulando los correspondientes sistemas de ecuaciones lineales para determinar coeficientes de polinomios o planos (e.g. considerando la variación de estas magnitudes sobre una transecta o sobre una superficie)
>

2. Formular modelos dinámicos en tiempo discreto y evaluar su operación [modelos dinámicos]


    * Ejemplos: Identificar la estructura de un sistema demográfico y formular las ecuaciones lineales que representan la dinámica del tránsito de una cohorte, identificando la matriz de transición del sistema y, de ahí, realizar proyecciones fundadas sobre la evolución del sistema (e.g. concepto de autovalor)

>

3. Formular y operar sistemas discretos lineales para la representación de fenómenos de propagación o tránsito de una señal [funciones de transferencia de sistemas lineales] 


    * Ejemplos: Simular la propagación del vuelco de una sustancia contaminante entre 2 puntos situados en una red de drenaje o simular el tránsito de hidrogramas

### Elementos de Álgebra de Matrices para la Resolución de SELs. Pasos procedimentales 

####  Matriz Identidad

Se sabe que en el conjunto de números reales el número 1 presenta una propiedad particular: el producto entre cualquier número *k* y el número 1 será siempre *k* (o sea *k.1=k*). Esto es, la **propiedad de equivalencia**. 

Para este fin, en el Álgebra de Matrices se introduce la definición de la matriz de indentidad **I<sub>n</sub>** 

$$
\mathbf{I_n}=\begin{align*}
    \begin{bmatrix}
        1 & 0 & 0 & . & . & . & 0 \\
        0 & 1 & 0 & . & . & . & 0 \\
        0 & 0 & . & . & . & . & 0 \\
        0 & 0 & . & . & . & . & 0 \\
        . & . & . & . & . & . & 0 \\
        . & . & . & . & . & . & 0 \\
        . & . & . & . & . & . & 0 \\
        0 & 0 & . & . & . & . & 1 
    \end{bmatrix}
\end{align*}
$$

de dimensiones *nxn*, compuesta por una **diagonal principal** de *n* elementos con valor 1 (entradas con subíndices *i*=*j*) mientars el resto de los elementos de la matriz tiene valor 0. Luego, podrá comprobarse que si **A** es una matriz de dimensiones *mxn* entonces se debe cumplir:

$$
\mathbf{I_{m}A=AI_{n}=A}
$$

la propiedad de equivalencia. 

Así, por ejemplo para *n=1,2,5* las matrices identidades respectivas serían: 

$$\begin{align*}
    \mathbf{I_2}=
    \begin{bmatrix}
        1 & 0 \\
        0 & 1 
    \end{bmatrix}
    \\;
    \mathbf{I_3}=
    \begin{bmatrix}
        1 & 0 & 0  \\
        0 & 1 & 0  \\
        0 & 0 & .
    \end{bmatrix}
    \\;
    \mathbf{I_5}=
    \begin{bmatrix}
        1 & 0 & 0 & 0 & 0  \\
        0 & 1 & 0 & 0 & 0  \\
        0 & 0 & 1 & 0 & .  \\
        0 & 0 & 0 & 1 & 0  \\
        0 & 0 & 0 & 0 & 1 
    \end{bmatrix}
\end{align*}$$

> La matriz identidad presenta una utilidad clave para la resolución de SELs compatibles y determinados, como veremos más adelante cuando se introduzca la noción de matriz aumentada de un SEL y la forma escalonada reducida por filas.

####  Potenciación

Suponga que **A** es una matriz cuadrada (*nxn*), luego si *p* es un entero positivo, se define a la potenciación de forma análoga a la operación para los números reales:

$$\mathbf{A^p=A.A.A....A} \\; (p \\; veces)$$

Asimismo, se introduce la potenciación por 0, mediante:

$$\mathbf{A^0=I_n}$$

> La potenciación es una operación con importante aplicación para la resolución de problemas de sistemas dinámicos. En efecto, la operación de estos sistemas involucra el uso de transformaciones lineales (Kolman, cap. 1.5) mediante el producto entre matrices de transición y el valor de un vector de estados ([ver aquí](https://github.com/leangior/MAP/blob/main/docs/ResumenSistemasDinamicos.pdf)).También modelos como las **cadenas de Markov** se definen mediante esta operación.

##### Forma escalonada reducida por filas

Supóngase que luego de realizar operaciones elementales siguiendo reglas semejantes a las del método de eliminación, y partiendo de una matriz aumentada de un sistema lineal **[A|b]** con todos sus elementos distintos de 0, se hubiera llegado a una forma **[C|d]**:

$$\begin{align*}
    \mathbf{[c|d]}=
        \begin{bmatrix}
        1 & 0 & 0 & 2 &|& 4 \\
        0 & 1 & 0 & -1 &|& -5\\
        0 & 0 & 1 & 3 &|& 6    
    \end{bmatrix}
\end{align*}$$

para la cual es relativamente sencillo determinar la solución, a partir de las ecuaciones correspondientes:

$$\begin{matrix}
    x_1&+&0&+&0&+&2x_4&=&4 \\
    0&+&x_2&+&0&-&x_4&=&-5 \\
    0&+&0&+&x_3&+&3x_4&=&6 
\end{matrix}$$

> Sol: $s=(\dfrac{2x_3}{3},-1(3+\dfrac{x_3}{3}),x_3,2-\dfrac{x_3}{3})$

La simpleza de la matriz aumentada **[C|d]** se debe a que se presenta en **forma escalonada reducida por filas**- Una matriz se encuentra en esta forma si cumple con las siguientes propiedades:

- Todas las filas que están compuesta por 0 ocupan la parte inferior.

- La primera entrada distinta de 0, de izquierda a derecha, adquiere valor 1 y se denomina **uno principal**. 

- Para toda fila que presenta valores distintos a 0, el **uno principal** se encuentra a la derecha y bajo de los unos principales de las filas precedentes. 

- Toda entrada situada en la misma columna que un **uno principal** y que no sea esta, vale 0.

Para **reducir** la matriz aumentada **[A|b]** a su **forma escalonada** **[C|d]** se realizarán el mismo tipo de **operaciones por fila** a las que se realizaban entre ecuaciones cuando se aplicaba el método de eliminación. En efeto, pude advertirse que *el método de eliminación sólo afecta a los coeficientes y los términos independientes, no así a las incógnitas*. Luego, la matriz aumentada y la realización de operaciones por filas constituye, sobre todo, una economía de notación y encuadra el cómputo, facilitando su sistematizadión. 

Las operaciones por fila que pueden realizarse sobre un amatriz aumentada, se apoyan en los principios de proporcionalidad y aditividad y son análogas a las operaciones con ecuaciones que pueden realizarse en un SEL:

- (a) **Intercambiar filas** .

- (b) **Multiplicar todos los elementos de una fila por un valor real *k* distinto de 0**.

- (c) **Sumarle a una fila el producto escalar entre otra fila y un valor real *k* distinto de 0**.

Los distintos pasos para la resolución del un SEL mediante este método serán:

- Formulación del SEL como producto de matrices **Ax=b**.

- Formulación de la matriz aumentada **[A|b]**.

- Operar por filas hasta obtener la forma escalonada reducida por filas **[C|d]**.

- Reemplazar la matriz de coeficientes **A** por **C** y el vector de términos independientes **b** por **d**, re-elaborar el SEL y la solución por sustitución de incógnitas. 

Más adelante, se desarrollan ejemplos de aplicación de Sistemas de Ecuaciones Lineales y Matrices para la formulación y resolución de modelos matemáticos estáticos y dinámicos. En dicha se podrá apreciar en el primer ejemplo el desarrollo de un procedimiento de reducción que facilita aun más el cómputo de la matriz aumentada **[C|d]**, a partir de la formulación de **[A|b]** y siguiendo estos principios de cálculo, la cual es conocida como reducción de Gauss-Jordan. 

##### Sistemas Compatibles y Determinados

Ahora suponga que **Ax=b** representa un **sistema compatible y deteminado** de dimensiones *nxn* (*n* ecueciones linealmente independientes y *n* incógnitas). En este caso puede demostrarse que en su **forma escalonada reducida** por filas **[C|d]**, la s(sub)matriz **C** cumplirá con la siguiente propiedad:

$$\mathbf{C=I_n}$$

además, como se sabe que ambas matrices son equivalentes por fila y **C** cumple con esta propiedad, desarrollando esto en conjunto será:

$$\begin{align*}
\mathbf{Ax}=\mathbf{b} \approx
\mathbf{Cx}=&\mathbf{d} \\
\mathbf{C}=&\mathbf{I_n}
\end{align*}$$

lo que conduce a:

$$\begin{align*}
\mathbf{Cx}=&\mathbf{d} \\
\mathbf{I_nx}=&\mathbf{x} \\
\end{align*}$$

que permite finalmente establecer la igualdad:

$$\begin{align*}
    \mathbf{x}=&\mathbf{d}
\end{align*}$$

Esto es, para este caso el **vector de términos independientes** *d* (colmuna *n+1*) de la matriz aumentada **[C|d]**, **será la solución del sistema**.

##### Inversa de Una Matriz y Resolución de SELs compatibles (*nxn*)

Sea **A** una matriz cuadrada de dimensiones de **nxn**. Se denomina Inversa de la Matriz **A** a la matriz **A<sup>-1** que satisface la propiedad:

$$\mathbf{A^{-1}A=AA^{-1}=I_n}$$

Luego, puede advertirse que si **Ax=b** es un SEL de **nxn**, puede operarse aplicando el **producto de la matriz inversa a ambos términos**, obteniéndose **la solución de sistema**:

$$\begin{align*}
\mathbf{Ax}&=\mathbf{b} \\
\mathbf{A^{-1}Ax}&=\mathbf{A^{-1}b} \\
\mathbf{I_n x}&=\mathbf{A^{-1}b} \\
\mathbf{x}&=\mathbf{A^{-1}b}
\end{align*}$$

>Esta última propiedad de los sistemas compatibles y determinados puede explotarse mediante el uso de planillas de cálculo y lenguajes de programación de scripting, ya que la mayoría presentan bibliotecas de cómputo que incluyen la función *matriz inversa* ([ver aquí](https://support.google.com/docs/answer/3094253?hl=es-419)) y del *producto entre matrices* ([ver aquí](https://support.google.com/docs/answer/3094292?hl=es-419&ref_topic=3105706)), de modo tal que aun si el SEL es de dimensiones considerables podrá resolverse mediante 2 operaciones combinadas.

### Formulación y Resolución de Modelos Lineales

En esta sección veremos como aplicar principios de identificación, formulación y resolución de sistemas de ecuaciones lineales (Modelos Lineales). En primer lugar se desarrollarán ejemplos de aplicación utilizados para  caracterizar una situación específica en tiempo o espacio y a fin de estimar o interpolar alguna magnitud de interés (modelos estáticos). 

En segundo lugar, se introducirá al uso de SELs para la formulación de ecuaciones lineales que caractericen procesos dinámicos (ecuaciones dinámicas lineales), introduciendo el uso de transformaciones matriciales y las nociones de autovalor y autovector para la representación de procesos de Ecología de Poblaciones ([ver aquí](https://github.com/leangior/MAP/blob/main/docs/ResumenSistemasDinamicos.pdf)). Por último, se introducirán conceptos fundamentales de la teoría de sistemas lineales y mediante la noción de operador lineal (función de transferencia) se propondrán ejemplos de modelos lineales para la representación del tránsito de caudales o la propagación de contaminantes en un fluido.    

La **táctica seleccionada** consiste en presentar la formulación y resolución en **2 pasos básicos**:

- **Identificación/Visualización/Conceptualización**
  - Consiste en la correcta **identificación de las incógnitas** (¿Qué es lo que queremos representar? ¿Qué es lo que debemos estimar?) y de la información sobre **coeficientes** y **términos independientes**, así como sobre los métodos que permiten representar esta información mediante la **elaboración de un SEL** adecuado.

- **Operación y Resolución**
    - Consiste en **formular la represenatción matricial del SEL**, **elaborar la matriz ampliada** y proceder a **obtener la forma escalonada reducida por filas** para **hallar el conjunto solución** del SEL. 

#### Modelos Estáticos (Ejemplos de Aplicación)

#### Ejemplo 1. Distribución de Temperatura y Regla del Promedio

#### Identificación/Visualización/Conceptualziación

Supóngase que se dispone una placa, la cual se encuentra aislada por arriba y por debajo y con temperatura constante en cada uno de sus bordes, de acuerdo a como se muestra en la Fig. 1. Ahora suponga que se desea **estimar la temperatura en 4 puntos equiespaciados**, mediante el uso de un Modelo Lineal. Ahí, **la incógnita**. 

Para esto, en primer lugar, se decide adoptar a la **regla del promedio** de los 4 vecinos más próximos (asignar a cada uno de estos puntos la media aritmética de sus 4 vecinos más próximos) como **criterio de interpolación**, ya que el cómputo está constituído por una ecuación lineal (i.e. combinación lineal). Ahí, **el método que impone linealidad** en la estimación.

<p align="center">
[[https://github.com/leangior/MAP/blob/main/imgs/placa.png]] 

Fig.1 - Condiciones observadas para la formulación del Modelo Lineal. Se sabe que la placa mantiene los bordes a temperatura constante, sin intercambio de calor por debajo y por arriba y se desea estimar **T<sub>i</sub>** con **i=1,2,3,4**, utilizando la regla del promedio de los 4 vecinos más próximos
</p>

Si denotamos a la temperatura de cada uno de estos puntos como **T<sub>i</sub>** con **i=1,2,3,4**, de acuerdo a las **condiciones observadas** (Fig. 1) y aplicando la **regla del promedio**, se obtiene un **SEL de dimensiones 4x4**:

$$\begin{align*}
T_1&=\dfrac{T_2+T_3+60+100}{4} \\
T_2&=\dfrac{T_1+T_4+40+100}{4} \\
T_3&=\dfrac{T_1+T_4+60+0}{4} \\
T_4&=\dfrac{T_2+T_3+40+0}{4} 
\end{align*}$$

ó:

$$\begin{matrix}
4T_1&-&T_2&-&T_3&+&0&=160 \\
-T_1&+&4T_2&-&0&-&T_4&=140 \\
-T_1&+&0&+&4T_3&-&T_4&=60 \\
0&-&T_2&-&T_3&+&4T_4&=40
\end{matrix}$$

que es el **Modelo Lineal** que se utilizará para la estimación de **T<sub>i</sub>** (con **i=1,2,3,4**). COmo el sistema es determinado y compatible, tendrá **solución única**. Para hallar la solución se procede a la formulación del SEL como producto de matrices, y la posterior representación de la matriz aumentada y su reducción a la forma escalonada por filas.

#### Operación y Resolución

Sea **At=b** la formulación del SEL de 4x4 como producto matricial, la matriz aumentada **[A|b]** queda dada por (verifique):

$$\begin{align*}
    \mathbf{[A|b]}=
        \begin{bmatrix}
        4 & -1 & -1 & 0 &|& 160 \\
        -1 & 4 & 0 & -1 &|& 140\\
        -1 & 0 & 4 & -1 &|& 60 \\
        0 & -1 & -1 & 4 &|& 40    
    \end{bmatrix}
\end{align*}$$

Un aspecto que resalta es la **diagonal principal** constituída con **todos sus elementos con valor 4**. En efecto, si se multiplicaran todas las filas por 1/4, la diagonal estaría compuesta enteramente por el número 1. Debido a que resulta más sencilla la suma y el producto entre valores enteros, se dejará esa acción para después, pero ya se intuye que quizás nos ea tan difícil obtener **unos principales**.

A fin de **sistematizar nuestro cómputo para la reducción**, propondremos la siguiente **metodología**:

- Primeramente iremos eliminando los elementos de la (sub)matriz de coeficientes **A** que se encuentren por debajo de cada elemento de la *diagonal principal* de **A** (todos los *a<sub>ij</sub>* con *i=j*) en **[A|b]**. 
- Una vez eliminados estos coeficientes, procederemos en sentido contrario, eliminando todos los coeficientes que se encuentren por encima de esta *diagonal principal*.
- Deben realizarse toda la cantidad de operaciones válidas necesarias para que los elementos de esta *diagonal principal* valgan 1.

Una vez obtenida la forma escalonada reducida por filas **[C|d]**, como debe cumplir con **C=I_4**, se deduce que la solución única será **x=d**.

> **Paso 1**. Se procede a eliminar todos los coeficientes que están por debajo de la *diagonal principal* de la (sub)matriz de coeficientes
 >- Se multiplica por 4 la fila 2 y se le suma la fila 1, eliminando la entrada (2,1).
 >- Se multiplica por 4 la fila 3 y se le suma la fila 1, eliminando la entrada (3,1).
 > - La matriz **[A|b]** se reduce a la forma equivalente (verifique):

$$\begin{align*}
         \begin{bmatrix}
        4 & -1 & -1 & 0 &|& 160 \\
        0 & 15 & -1 & -4 &|& 720\\
        0 & -1 & 15 & -4 &|& 400 \\
        0 & -1 & -1 & 4 &|& 40    
    \end{bmatrix}
\end{align*}$$

> **Paso 2**. 
 >- Se multiplica por 15 la fila 3 y se le suma la fila 2, eliminando la entrada (3,2). 
 >- Se multiplica por 15 la fila 4 y se le suma la fila 2, eliminando la entrada (4,2).
 > - La matriz se reduce a la forma equivalente (verifique):

 $$\begin{align*}
         \begin{bmatrix}
        4 & -1 & -1 & 0 &|& 160 \\
        0 & 15 & -1 & -4 &|& 720\\
        0 & 0 & 224 & -64 &|& 6720 \\
        0 & 0 & -16 & 56 &|& 1320    
    \end{bmatrix}
\end{align*}$$

> **Paso 3**. 
 >- Se multiplica por 14 la fila 4 y se le suma la fila 3, eliminando la entrada (4,3). El resultado se multiplica por $\frac{1}{720}$, para obtener un valor 1 para la entrada (4,4). 
 
 > - La matriz se reduce a la forma equivalente (verifique):

 $$\begin{align*}
         \begin{bmatrix}
        4 & -1 & -1 & 0 &|& 160 \\
        0 & 15 & -1 & -4 &|& 720\\
        0 & 0 & 224 & -64 &|& 6720 \\
        0 & 0 & 0 & 1 &|& 35    
    \end{bmatrix}
\end{align*}$$

> **Paso 4**. 
> Una vez reducidos a 0 todos los elementos que están por debajo de la diagonal principal de la (sub)matriz de coeficientes, se procede en sentido contrario.
 >- A la fila 2 y se le suma 4 veces la fila 4 (4xfila 4) , eliminando la entrada (2,4). 
 >- A la fila 3 se le suma 64 veces la fila 4 (64xfila 4), eliminando la entrada (3,4). 
 > - La matriz se reduce a la forma equivalente (verifique):

 $$\begin{align*}
         \begin{bmatrix}
        4 & -1 & -1 & 0 &|& 160 \\
        0 & 15 & -1 & 0 &|& 860\\
        0 & 0 & 1 & 0 &|& 40 \\
        0 & 0 & 0 & 1 &|& 35    
    \end{bmatrix}
\end{align*}$$

> **Paso 5**. 
 >- A la fila 1 se le suma la fila 3 , eliminando la entrada (1,3). 
 >- A la fila 2 se le suma la fila 3, eliminando la entrada (2,3). El resultado se multiplica por $\frac{1}{15}$ para que la entrada (2,2) adquiera el valor 1. 
 > - La matriz se reduce a la forma equivalente (verifique):

 $$\begin{align*}
         \begin{bmatrix}
        4 & -1 & 0 & 0 &|& 200 \\
        0 & 1 &  0 & 0 &|& 60\\
        0 & 0 & 1 & 0 &|& 40 \\
        0 & 0 & 0 & 1 &|& 35    
    \end{bmatrix}
\end{align*}$$

> **Paso 5**. 
 >- Finalmente, a la fila 1 se le suma la fila 2 , eliminando la entrada (1,2). El resultado se multiplica por $\frac{1}{4}$ para que la entrada (1,1) adquiera valor 1. 
  adquiera el valor 1. 
 > - La matriz se reduce a la forma equivalente (verifique):

 $$\begin{align*}
         \begin{bmatrix}
        1 & 0 & 0 & 0 &|& 65 \\
        0 & 1 &  0 & 0 &|& 60\\
        0 & 0 & 1 & 0 &|& 40 \\
        0 & 0 & 0 & 1 &|& 35    
    \end{bmatrix}
\end{align*}$$

Que es la forma escalonada reducida por filas **[C|d]** equivalente a **[A|b]** y en donde **C=I<sub>4</sub>** y, por tanto, **x=d**. Así, la solución del SEL es:

$$s=(65^{°},60^{°},40^{°},35^{°})$$
 
ó, puesto de manera más clara:

> Las temperaturas estimadas de acuerdo a la regla del promedio y según las condiciones observadas son $T_1=65{°}\\;T_2=60{°}\\;T_3=40{°}\\;T_4=35{°}$