# Caso situación: Ethereum

Para poder finalizar este curso, te propongo que realices el siguiente caso sobre Ethereum. Te invito que trabajes la siguiente guía, en la que el reto es aplicar todos los conocimientos que adquiriste a lo largo de este curso en este caso práctico. A lo largo del caso te aparecerán una serie de preguntas que te recomiendo respondas, pues con base en estas respuestas podrás responder de una mejor manera el cuestionario posterior.

En este caso se te pone en los zapatos de un analista de la mesa de dinero de un fondo de capital privado y te han solicitado que analices la posible incursión del fondo al mercado de las criptomonedas, específicamente Ethereum (ETH-USD).

En el año 2013, Vitalik Buterin creó Ethereum, después de percibir limitaciones en la funcionalidad del lenguaje de programación de Bitcoin (BTC). Un año después, Buterin y algunos colaboradores crearon una organización sin fines de lucro llamada Fundación Ethereum, una organización dedicada a la investigación de esta criptomoneda, el desarrollo de protocolos centrales y el crecimiento del ecosistema. La primera venta colectiva de Ethereum recaudó 31,529 BTC (18 millones de dólares en ese momento) a cambio de aproximadamente 60 millones de ether (ETH).  

Ethereum es la segunda criptomoneda más utilizada en el mundo y funciona como una infraestructura donde es posible cimentar nuevos proyectos dentro de su plataforma de blockchain. Ethereum es una plataforma global de código abierto para aplicaciones descentralizadas (2021, Ethereum.org), y el ether (ETH) es la moneda de las aplicaciones de Ethereum. Para el año 2015, lo único que se podía hacer con esta criptomoneda era enviar ETH de una cuenta de Ethereum a otra, hoy es posible pagar o recibir fondos en tiempo real, intercambiar ETH con otros tokens, ganar intereses en ETH y otros tokens basados en Ethereum, y acceder al mundo de las criptomonedas con un valor estable y menos volátil. 

Para desempeñar tu labor como analista debes evaluar posibles estrategias con Ethereum.

## **Desarrollo guiado del ejercicio**

Asegúrate de tener instaladas las siguientes librerías: 

numpy\* 

pandas\* 

matplot\* 

sklearn\* 

yfinance 

ta 

mplfinance 

1. 

\*Incluidas en Colab de Google 

Descarga los datos históricos del precio del Ethereum (ETH-USD) desde el 1 de septiembre de 2019 hasta el 1 de septiembre del 2021 de Yahoo Finance:

Parte 1:

1. Crea un gráfico de los precios de cierre (Close) del Ethereum  
2. Calcula los retornos diarios aritméticos y logarítmicos del Ethereum  
3. Crea un gráfico de los retornos diarios logarítmicos del precio del Ethereum  
4. Calcula el promedio del retorno logarítmico anual  
5. Calcula la volatilidad histórica diaria anualizada

Parte 2:

1. Realiza un diagrama de velas japonesas para los últimos 63 días de los datos que descargó para Ether

Realiza una gráfica donde compare el precio de cierre de Ethereum (ETH-USD) versus el índice de mercado de S\&P 500 (^GSPC) escaladas a un valor inicial de $ 100: 

2. 

Descargue dos años de datos del S\&P 500 (desde el 1 de septiembre de 2019 hasta el 1 de septiembre del 2021\) 

* 

Escalar las series de precios a un valor de $ 100 (Ether y S\&P 500\) 

* 

Realice un gráfico de las series de precios escaladas a un valor de $ 100 del Ether versus el mercado americano  

* 

Parte 3:

1. Implementa una estrategia de trading a partir de la generación de señales automáticas:  
2. Calcula las Medias Móviles Exponenciales (EMA) de corto plazo (5 días) y de largo plazo (20 días)  
3. Encuentra las señales de compra y venta para implementar la estrategia con el cruce de las Medias Móviles Exponenciales de 5 y 20 días.   
4. Crea una gráfica que muestre las señales de compra y venta generadas para la estrategia de trading.

Parte 4:

Crear las siguientes estadísticas del análisis técnico de Ethereum (ETH-USD) para entrenar los modelos de machine learning de clasificación:

Medias Móviles Exponenciales (EMA) de 5, 20, 50 y 100 días 

* 

Índice de fuerza relativa (RSI) 

* 

Rango verdadero medio (ATR) 

* 

Rango de porcentaje de Williams (WR) 

* 

Definir el Target (1 si el precio sube el día siguiente, \-1 si baja), elimina el último día para el que no tenemos información del precio el día siguiente y elimina los primeros 29 días dónde los indicadores técnicos no tienen suficiente información. 

Por último, divida la base de datos con los primeros 90% de los datos para entrenar los modelos de clasificación y el 10% restante de la base de datos como prueba.

1. Implemente un modelo de clasificación de Random Forest con los parámetros como default  
2. Implemente un modelo de Clasificación de Redes Neuronales con dos capas ocultas de 64 y 32 neuronas, respectivamente. Utilizar el solver de “adam” y un máximo de 1000 interacciones.  
3. Compare los resultados obtenidos del AUC en ambos modelos 

¿Cuál modelo tiene mejor desempeño? 

4. 

Analiza los resultados obtenidos en los pasos detallados previamente, y responda las siguientes preguntas en el siguiente cuestionario sumativo.   
