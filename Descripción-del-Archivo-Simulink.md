En esta página se encuentra la descripción del archivo de Simulink, el cual es parte de la primera mitad de lo que hay que solucionar con el reto.

Para ello y para tener una mejor explicación hemos decidido enumerar los bloques.

![Simulink_Reto](https://user-images.githubusercontent.com/99983026/205161561-65307da6-7d40-47ce-9d8f-8975cfce3465.jpg)

* **Bloque 1**
Este es el ALSA Audio Capture de la Raspberry pi, con este podemos capturar el audio de entrada proveniente del micrófono que se encuentra conectado a la Raspberry Pi.
 * **Bloque 2**
El bloque Data Type Conversion 1 convierte una señal de entrada de cualquier tipo de dato de Simulink® al tipo de dato que nosotros especificamos, en este caso nos generaba una matriz que no era capaz de procesar por lo que al poner este bloque lo convertimos a un tipo de dato legible para el programa.
 * **Bloque 3**
El bloque A-Weighting Filter es un filtro de banda de paso diseñado para simular el volumen percibido de los tonos de bajo nivel. 
 * **Bloque 4**
El bloque Memory retiene y retrasa su entrada en un paso importante de tiempo de integración. Cuando se coloca en un subsistema iterador, retiene y retrasa su entrada en una iteración. Este bloque acepta señales continuas y discretas. El bloque acepta una entrada y genera una salida. Cada señal puede ser una matriz escalar, vectorial, matricial o N-D. Si la entrada no es escalar, el bloque retiene y retrasa todos los elementos de la entrada en el mismo paso de tiempo, con esto se sacan las muestras anteriores.
 * **Bloque 5**
El bloque Demux extrae los componentes de una señal de vector de entrada y emite señales separadas. Los puertos de señal de salida están ordenados de arriba a abajo, en este caso el Demux 1 divide las muestras actuales en dos señales, siendo en ambos casos  (Demux 1 y Demux 2) la primera mitad de muestras las que se ocupan durante el Mux..
 * **Bloque 6**
El bloque Mux combina entradas con el mismo tipo de datos y complejidad en un vector virtual. Se Puede usar múltiples bloques Mux para crear una señal mux en etapas, pero el resultado es plano como si usara un solo bloque Mux, en este se suman las dos señales que anteriormente se sacaron con los Demux.
 * **Bloque 7**
El bloque Terminator se utiliza para tapar bloques cuyos puertos de salida no se conectan a otros bloques en este caso cada uno de los Demux utilizados. 
 * **Bloque 8**
 El bloque Demux extrae los componentes de una señal de vector de entrada y emite señales separadas. Los puertos de señal de salida están ordenados de arriba a abajo, en este caso el Demux 2 divide las muestras anteriores en otras dos señales, siendo en ambos casos  (Demux 1 y Demux 2) la primera mitad de muestras las que se ocupan durante el Mux.
 * **Bloque 9**
El bloque Window Function tiene tres modos de operación que le permiten aplicar una ventana, calcular una ventana o calcular y aplicar una ventana a una señal de entrada. Puede seleccionar el modo a través del parámetro Operación. En cada modo, el bloque primero crea un vector de ventana w muestreando la ventana especificada en el parámetro Tipo de ventana, con una ventana de kaiser.
 * **Bloque 10**
El bloque Magnitude FFT