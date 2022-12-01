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
El bloque Mux combina entradas con el mismo tipo de datos y complejidad en un vector virtual. Se Puede usar múltiples bloques Mux para crear una señal mux en etapas, pero el resultado es plano como si usara un solo bloque Mux, en este se concatenan las dos señales que anteriormente se sacaron con los Demux.
 * **Bloque 7**
El bloque Terminator se utiliza para tapar bloques cuyos puertos de salida no se conectan a otros bloques en este caso cada uno de los Demux utilizados. 
 * **Bloque 8**
 El bloque Demux extrae los componentes de una señal de vector de entrada y emite señales separadas. Los puertos de señal de salida están ordenados de arriba a abajo, en este caso el Demux 2 divide las muestras anteriores en otras dos señales, siendo en ambos casos  (Demux 1 y Demux 2) la primera mitad de muestras las que se ocupan durante el Mux.
 * **Bloque 9**
El bloque Window Function tiene tres modos de operación que le permiten aplicar una ventana, calcular una ventana o calcular y aplicar una ventana a una señal de entrada. Puede seleccionar el modo a través del parámetro Operación. En cada modo, el bloque primero crea un vector de ventana w muestreando la ventana especificada en el parámetro Tipo de ventana, con una ventana de kaiser.
 * **Bloque 10**
El bloque Magnitude FFT calcula una estimación no paramétrica del espectro usando el método del periodograma, en nuestro caso una magnitud al cuadrado con una implementación auto y una longitud 32768.
 * **Bloque 11**
El bloque Add la única función que realiza es la suma del resultado de la FFT con el bloque 12 (Gain).
 * **Bloque 12**
El bloque Gain multiplica la entrada por un valor constante (ganancia). La entrada y la ganancia pueden ser cada una un escalar, un vector o una matriz. El valor del bloque se especifica en el parámetro "Gain". El parámetro Multiplicación le permite especificar la multiplicación matricial o por elementos. Para la multiplicación de matrices, este parámetro también le permite indicar el orden de los multiplicandos.
La ganancia se convierte de dobles al tipo de datos especificado en la máscara de bloque fuera de línea utilizando el redondeo al más cercano y la saturación. A continuación, la entrada y la ganancia se multiplican y el resultado se convierte al tipo de datos de salida utilizando los modos de redondeo y desbordamiento especificados. En nuestro caso la ganancia esta establecida como "1/32768".
 * **Bloque 13**
El bloque Log establece la realización de algún tipo de operación logarítmica, en este caso nosotros utilizamos Log10.
 * **Bloque 14**
El bloque Gain multiplica la entrada por un valor constante (ganancia). La entrada y la ganancia pueden ser cada una un escalar, un vector o una matriz. El valor del bloque se especifica en el parámetro "Gain". El parámetro Multiplicación le permite especificar la multiplicación matricial o por elementos. Para la multiplicación de matrices, este parámetro también le permite indicar el orden de los multiplicandos.
La ganancia se convierte de dobles al tipo de datos especificado en la máscara de bloque fuera de línea utilizando el redondeo al más cercano y la saturación. A continuación, la entrada y la ganancia se multiplican y el resultado se convierte al tipo de datos de salida utilizando los modos de redondeo y desbordamiento especificados. En nuestro caso la ganancia esta establecida como "10".
 * **Bloque 15**
El bloque Constant genera una señal de valor constante real o compleja. Utilice este bloque para proporcionar una entrada de señal constante. El bloque genera salida escalar, vectorial o matricial, dependiendo de:
* La dimensionalidad del parámetro de valor constante
* La configuración de los parámetros de vector de interpretación como parámetro 1-D
La salida del bloque tiene las mismas dimensiones y elementos que el parámetro Valor constante. Si especifica para este parámetro un vector que desea que el bloque interprete como un vector, seleccione la casilla de verificación Interpretar parámetros de vector como 1-D. De lo contrario, si especifica un vector para el parámetro Valor constante, el bloque trata ese vector como una matriz.
En nuestro caso decidimos incluir una constante con un valor de 5, ya que con eso se mostraba el micrófono calibrado con un sonómetro, logrando así una casi perfecta calibración. 
 * **Bloque 16**
El bloque Add la única función que realiza es la suma del resultado de la señal con la ganancia (bloque 15) y la constante (bloque 16).
 * **Bloque 17**
El bloque MQTT Publish publica en tiempo real en Thinkspead las mediciones con respecto al audio que entra por el micrófono conectado a la raspberry, cabe destacar que lo que se pública en Thinkspead son las señales de audio ya filtradas, y estas se publican cada 30 segundos, ya que contamos con la versión gratuita de la plataforma.
 * **Bloque 18** 
El bloque Display muestra el valor de los datos de entrada. Se puede especificar la frecuencia de la visualización. Para datos de entrada numéricos, también puede especificar el formato de visualización. Si la entrada del bloque es una matriz, puede cambiar el tamaño del bloque vertical u horizontalmente para mostrar más que solo el primer elemento. Si la entrada del bloque es un vector, el bloque agrega secuencialmente campos de visualización de izquierda a derecha y de arriba a abajo. El bloque muestra tantos valores como sea posible. Un triángulo negro indica que el bloque no muestra todos los elementos de matriz de entrada. De igual manera muestra los primeros 200 elementos de una señal vectorial y las primeras 20 filas y 10 columnas de una señal matricial. En nuestro caso existen dos Displays, el 0 y el 1. El Display 0, existe solo para entregar el valor de 0 cuando si se manden valores a Thinkspeak y cuando no se puedan mandar imprimirá un -1.
 * **Bloque 19**
El bloque Display muestra el valor de los datos de entrada. Se puede especificar la frecuencia de la visualización. Para datos de entrada numéricos, también puede especificar el formato de visualización. Si la entrada del bloque es una matriz, puede cambiar el tamaño del bloque vertical u horizontalmente para mostrar más que solo el primer elemento. Si la entrada del bloque es un vector, el bloque agrega secuencialmente campos de visualización de izquierda a derecha y de arriba a abajo. El bloque muestra tantos valores como sea posible. Un triángulo negro indica que el bloque no muestra todos los elementos de matriz de entrada. De igual manera muestra los primeros 200 elementos de una señal vectorial y las primeras 20 filas y 10 columnas de una señal matricial. En nuestro caso existen dos Displays, el 0 y el 1. El Display 1, es el encargado de enseñarnos el valor en decibeles de cada uno de los sonidos que captura el micrófono.

Siendo esta la descripción detallada de cada uno de los bloques que comprende el código realizado en Simulink.