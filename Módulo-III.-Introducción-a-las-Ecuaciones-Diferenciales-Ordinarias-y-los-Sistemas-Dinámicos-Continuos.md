# Matemática Aplicada (Introducción a la Modelación Matemática en Cs. Ambientales) 
- Comisión Ecología: Dr. Leandro Giordano / Prof. Silvana Ávila

## Módulo III: Introducción a las Ecuaciones Diferenciales Ordinarias y los Sistemas Dinámicos Continuos

### Objetivo

* Poder formular expresiones formales que caractericen la dinámica de procesos físicos y ecológicos (i.e. mediante ecuaciones diferenciales ordinarias de primer orden)

### Aplicaciones

1. Formulación de sistemas dinámicos continuos
    
    * Ejemplos: Identificar flujos y estados, elaborar ecuaciones de conservación y obtener la solución general o particular de lso modelos formulados 
    

## Ámbito de Aplicación

#### Análisis de Sistemas Ambientales

Ya se ha visto que **todo sistema puede definirse como un conjunto de componentes y flujos**. Así, cada *componente queda caracterizada por mecanismos específicos* que describen las **leyes que regulan el flujo de materia, energía o información a través su frontera y que alteran el estado del sistema**.

Consecuentemente, el caso más simple de un **sistema dinámico** queda descrito por una única componente, caracterizada por una única variable de estado $x(t)$ - la cual representa la cantidad de materia, energía o información presente en el sistema en un instante específico -, que varía en función del tiempo  y de acuerdo a las tasas instantáneas de entrada y salida de materia, energía o información $I(t)$ y $Q(t)$. Esto se ejemplifica en la figura 1.

<p align = "center">
[[https://github.com/leangior/MAP/blob/main/imgs/DiagramaSistemaSimple.png]]
</p>

<p align = "center">
Fig.1 - Sistema Dinámico Simple con una única componente, caracterizada por una única variable de estado. Los flujos de entrada y salida de materia, energía o información se consideran 'agregados', esto es: la suma de todas las entradas y las sumas de todas las salidas, respectivamente.
</p>

En función de todo lo anteriormente expuesto en el transcurso de este taller, se sabe que $\frac{dx}{dt}$ será la tasa de variación instantánea de $x(t)$. A la vez, podemos suponer que la cantidad total de materia, energía o información dependerá del balance entre entradas y salidas, de forma tal que matemáticamente esto se puede expresar mediante la siguiente ecuación:

$$\dfrac{dx}{dt}=I(t)-Q(t)$$

la cual es una **ecuación de conservación**, pues establece que la 'cantidad total de materia/energía/información disponible en un instante variará de acuerdo a la diferencia entre de las tasas instantáneas de entrada y salida de materia/energía/información'. Así, por ejemplo, si la salida es mayor a la entrada, la cantidad disponible en el sistema disminuirá, si ocurre lo contrario aumentará y si ambas tasas son iguales, la cantidad permanecerá estable. 

Por otro lado en muchos problemas de aplicación, es bastante común que resulte más fácil obtener datos o información sobre las tasas de entrada y salida que sobre el valor de la cantidad total disponible. Por ejemplo:

- En un tramo fluvial es más fácil medir el caudal de ingreso y el caudal de salida que el volumen almacenado instantáneamente en dicho tramo. 

- Para el conteo de humedad en el suelo o el cómputo de las reservas subterráneas, en donde la observación directa de los volúmenes almacenados es una práctica poco común o de difícil consecución fuera de la escala de laboratorio.  

- Ciertamente, para una población es más sencillo _medir_ las muertes, nacimientos y flujos migratorios, que realizar un censo de población o al menos es más fácil realizarlo con mayor frecuencia.

En procesos como estos, de acuerdo a la información de entrada y salidas podrían postularse _leyes_ que caractericen $I(t)$ y $Q(t)$. 

**Luego, el problema planteado consiste en hallar la estructura de** $x(t)$ a partir de la información provista por $I(t)$ y $Q(t)$. Intuitivamente, si se sabe que:

$$\dfrac{dx}{dt}=I(t)-Q(t)$$

podría operarse mediante:

$$\int dx=\int \left [I(t)-Q(t) \right] dt $$

resolviéndose la integración, de acuerdo a las reglas del álgebra presentadas previamente, obteniéndose una **solución general** que involucra una **constante de integración** $C \in \mathbb{R}$. Esto es, un conjunto de infinitas soluciones. A la vez, si se conociera el valor de la cantidad $x(t)$ para $t=t_0$, denominado **condición inicial**, podría operarse para obtener el valor de $C$ que satisface dicha condición, obteniéndose una **solución particular**. 


> Asimismo, las ideas que se desarrollaron también pueden aplicarse para analizar la variación de un conjutno de estados dentro de un sistema, en un espacio unidimensional, considerando un instante o un intervalo de tiempo fijo, dado que también se obtendrían ecuaciones diferenciales ordinarias en dicho caso. Un ejemplo típico de aplicación es la obtención de la curva de distribución estática de presión $P(z)$, en función de la elevación $z$, para en un volumen de aire a temperatura constante (proceso isotérmico).


    
