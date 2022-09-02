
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