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

## Soluciones de Sistemas de Ecuaciones Lineales

### Matriz Identidad

Es sabido que el $1$ desempeña un papel fundamental en los conjuntos de números. En efecto, se sabe que el producto entre cualquier número real y el número $1$ es, en efecto, el primero. Luego, cabe preguntarse ¿Existirá algún tipo de matriz dentro del Álgebra de matrices que bien pueda cumplir con esta propiedad? Esto es ¿existirá algún tipo de matriz que *sea algo así como el número 1 en las matrices*? 

En efecto, esto es así. Más específicamente, se introduce la definición de un tipo especial de matriz cuadrada, la *matriz identidad de orden n*.

Sea **I<sub>n</sub>** una matriz de dimensiones *nxn*, cuyas entradas o elementos de la diagonal principal son iguales a 1 y el resto de los elementos es igual a 0. En notación expandida, generalizando esto es:

$$\mathbf{I_n}=\begin{align}
  \begin{bmatrix}
  1 & 0 & . &. & . & 0 \\
  0 & 1 & . &. & . & 0 \\
  . & . & . &. & . & . \\
  . & . & . &. & . & . \\
  . & . & . &. & . & . \\
  0 & 0 & . &. & . & 1
  \end{bmatrix}
\end{align}$$ 

diremos que **I<sub>n</sub>** es la *matriz identidad de orden n*.

Así, por ejemplo podemos establecer que:

$$\begin{align}
  \mathbf{I_2}=
  \begin{bmatrix}
  1 & 0  \\
  0 & 1 
  \end{bmatrix}
  \\; 
  \\; 
  \\; 
  \mathbf{I_3}=
  \begin{bmatrix}
  1 & 0 & 0 \\
  0 & 1 & 0 \\
  0 & 0 & 1 \\
  \end{bmatrix}
  \\; 
  \\; 
  \\;
  \mathbf{I_5}=
  \begin{bmatrix}
  1 & 0 & 0 & 0 & 0 \\
  0 & 1 & 0 & 0 & 0 \\
  0 & 0 & 1 & 0 & 0 \\
  0 & 0 & 0 & 1 & 0 \\
  0 & 0 & 0 & 0 & 1
  \end{bmatrix}
\end{align}$$ 

Luego, además puede observarse la siguiente propiedad. Sea **A** una matriz de dimensiones *nxm*, luego es relativamente sencillo verificar que:

$$\mathbf{I_m A}=\mathbf{A I_n}=\mathbf{A}$$

Luego, cuando desarrollemos el método de eliminación valiéndonos de las propiedades de equivalencia de matrices y SELS y aplicando la reducción a la forma escalonada por filas, veremos que esta igualdad nos brindará un soporte teórico robusto, más específicamente para la resolución de sistemas compatibles y determinados.  

Ahora bien, suponga que **A** es una matriz cuadrada (de dimensiones *nxn*). Se definen las potencias de una matriz:

$$\mathbf{A^p}=A.A.A.....A \\; \\; (p \\; veces)$$

y se establece que

$$\mathbf{A^0}=\mathbf{I_n}$$

Más adelante, veremos que en Sistemas Dinámicos Lineales la potenciación adquiere especial interés (si **A** es una matriz de transformación transferencia, el valor del n-vector de n-estados del sistema en el k-ésimo paso de cálculo, desde el instante inicial, será igual al producto matricial entre esta matriz y el n-vector de estados iniciales).   