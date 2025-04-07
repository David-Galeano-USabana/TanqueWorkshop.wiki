## Integrantes
1. Luisa Niño     0000242467
2. David Galeano    0000243193

***
### Aportes
* Luisa Niño: OpenPLC (primario)/Codesys (secundario)/Maquetado
* David Galeano: Codesys (primario)/OpenPLC (secundario)/Maquetado

***
## Introduccion:
La automatización industrial permite supervisar y controlar procesos en tiempo real. En este proyecto se desarrolla una solución para monitorear el nivel de un tanque químico mediante una interfaz HMI en CODESYS y validación con OPENPLC.
El objetivo es garantizar el control eficiente del llenado del tanque, con alertas de seguridad en niveles críticos, integrando lógica Ladder, sensores y actuadores.

***
## Objetivos:
* Crear un sistema de detección automático de nivel de fluido general, no dependiente de ser basado en agua.
* Escribir en código de Codesys un sistema HMI para la simulación y visualización de este sistema.
* Crear un sistema físico que permita la realización de lo anterior.
* Aumentar el conocimiento acerca del tema que es sistemas automáticos de control.

***
## Requisitos/Materiales:

### Requisitos:

* Implementación de interfaz hombre-máquina en Codesys
* Automatización del proceso mediante PLC, sensores y LEDs como indicadores.
* Validación del sistema utilizando OpenPLC.
* Creación de un prototipo funcional para demostrar la automatización.
* Escritura de esta Wiki como texto guia.
* Producción de un video explicativo del sistema automatizado.

### Materiales:

* Jumpers (macho/macho, macho/hembra)
* Arduino Uno
* Sensor IR FC51 x3
* Cartón
* OpenPLC
* Codesys
* Computador (capaz de correr OpenPLC, Codesys y conectarse al Arduino)

***
## Procedimiento:
### Codesys:

El primer paso es iniciar con la creación del sistema base en el software Codesys, esto se puede realizar creando como mínimo 8 variables (para efectos de este proyecto, se usaron 9), estas siendo:

* (opcional INICIO)
* SENS_1 (Sensor nivel bajo)
* SENS_2 (Sensor nivel medio)
* SENS_3 (Sensor nivel alto)
* IND_0 (Indicador tanque vacío)
* IND_1 (Indicacor tanque bajo)
* IND_2 (Indicador tanque medio)
* IND_3 (Indicador tanque alto)
* IND_4 (Indicador error)

Siendo, como lo indica su nombre, SENS el input proveniente de los sensores infrarojos, mientras que IND es la señal que será enviada a los LED correspondientes.
Lo que se busca con estas 8(9) variables es simular a grandes razgos como se va a ver en realidad la lógica del sistema, por lo que se usará una combinación simple de sensores en sistemas de 3 (x* significa entrada alta, x- significa entrada baja):

1. 1- 2- 3-= IND_0*
2. 1* 2- 3-= IND_1*
3. 1* 2* 3-= IND_2*
4. 1* 2* 3*= IND_3*

Con combinaciones imposibles como solo 3 alto, solo 2 alto, 1 y 3 altos o 2 y 3 altos causando que el IND_5 entre en modo alto para demostra un estado de error crítico.
Por otro lado, específicamente se usarán otras variables de simulación nada más para controlar especificamente la visualización del nivel del agua en el sistema al momento de medición, estas siendo negativas de los sensores por como la lógica de transparecia de Codesys funciona. (para que en momento en que digase el sensor 1 no está detectando nada, codesys niegue este estado y lo muestre negatio, permitiendo que el agua sea vista en el nivel muy bajo, igual con los demás)

![image](https://github.com/user-attachments/assets/cff02707-3cec-4053-b905-04474f4f159a)
![image](https://github.com/user-attachments/assets/f07fb64a-9131-4dbc-a149-6ea1dd5db9b4)
![image](https://github.com/user-attachments/assets/5fcbdc3c-eee6-415d-ba46-4982545426be)

Además de cubrir los requerimientos mínimos, el HMI fue enriquecido con:

- **Cambios de color** para los indicadores LED simulados.
- **Etiquetas de estado** dinámicas (e.g., "Tanque vacío", "Nivel medio").
- **Aparición/desaparición de objetos visuales** según el estado de los sensores.
- Distribución visual armónica y organizada de todos los elementos en la pantalla.

Este diseño busca no solo cumplir con la lógica del sistema, sino también ofrecer una interfaz clara, profesional y fácilmente comprensible para el usuario.
}

### OpenPLC:

Desde el lado del OpenPLC, se hace una modificación previa al reemplazar el pin 6 de inputs digitales a outputs digitales desde el menu previo a la exportación para aumentar el máximo de salidas a las 5 requeridas, disminuyendo las entradas máximas a 4, 1 por encima de los 3 requeridos. En cuanto a la programación en sí, las mayores diferencias son:

1. Se remueven las entradas negadas al no ser necesarios para el modelo físico en sí.
2. Las entradas son negadas en todo caso, esto es debido al funcionamiento de los sensores escogidos (enviando pulso bajo en activación)

Esto lleva a un "pinout":

* Sensor bajo, medio, alto = %IX0.0-%IX0.2
* LED indicador lleno, normal, bajo, vacío, error = %QX0.0-%QX0.4

![WhatsApp Image 2025-04-06 at 22 59 10_2b4fd40a](https://github.com/user-attachments/assets/6b19b789-15ea-4c4c-8d5f-d22e9ae0c2ba)

### Físico:

En el lado del funcionamiento físico en sí, se mantiene el uso extra del pin digital 6 del UNO para funciones de salida, por lo que todos los pines 6, 7, 8, 12, 13 están cableados y funcionan como las salidas de los LEDs, mientras que los pines 2, 3, 4 están funcionando como las entradas recibiendo la información de los sensores infrarojos (los cuales están calibrados a la máxima distancia posible: 2-3 cm). La corriente al circuito está siendo recibida enteramente por el puerto USB-B del UNO al computador, mientras que el voltaje de lo que no está conectado directamente al Arduino UNO esta siendo dado por este mismo a uno de los rieles de la protoboard usada en el montaje.

![WhatsApp Image 2025-04-06 at 21 43 24_c64f53ea](https://github.com/user-attachments/assets/2acc3679-c33a-42a0-b8e9-aa64e53b1797)

Todo esto se guarda en una caja oscura para mantener la mayor cantidad de luz fuera del rango de detección de los sensores.

![WhatsApp Image 2025-04-06 at 22 30 02_5f3c825a](https://github.com/user-attachments/assets/ab2c34b5-7147-424b-9f26-06f9386dae0e)
![WhatsApp Image 2025-04-06 at 22 30 24_07389652](https://github.com/user-attachments/assets/ff31337c-b825-4083-bb1f-2d66cbe13bc1)

***
## Prototipado:

En esta etapa del proyecto nos centramos principalmente en la construcción física del prototipo, enfrentando varios desafíos relacionados con la **conexión de componentes** y la **estabilidad del montaje**.

## Problemas de conexión

Durante el maquetado inicial, utilizamos una protoboard convencional con cables jumper, pero nos encontramos con múltiples inconvenientes:

- Los **jumpers se desconectaban fácilmente**, causando interrupciones en el circuito.
- Algunos cables **no encajaban bien en los pines del Arduino Uno**.
- La **inestabilidad general del cableado** dificultaba las pruebas continuas y generaba errores de lectura o funcionamiento intermitente.

## Solución improvisada

Ante la **falta de jumpers macho-macho**, adoptamos una solución creativa para mejorar la estabilidad de las conexiones:

- Utilizamos **cable de cobre de un cable UTP** (de red) para hacer conexiones más rígidas y adaptables.
- Estos cables se conectaban desde la **protoboard a puertos hembra** de jumpers macho-hembra.
- El **extremo macho del jumper** se conectaba al Arduino.

![image](https://github.com/user-attachments/assets/bbf81877-0835-46fe-b25f-527929227fae)

Este sistema no ofreció una estabilidad del 100%, pero fue una mejora considerable en comparación con las conexiones iniciales, permitiéndonos continuar con el desarrollo.

## Diseño físico del prototipo

![Imagen de WhatsApp 2025-04-06 a las 22 28 10_702c617b](https://github.com/user-attachments/assets/fc027dd2-e2b3-43fc-877c-8e9fb9761bdf)

Para mejorar la precisión de los sensores y simular de manera más realista un entorno controlado, implementamos las siguientes estrategias:

- Construimos una **"caja negra"** con materiales opacos para aislar los sensores de la **interferencia de la luz solar directa**.
- Incorporamos una **tapita deslizante o móvil** que simula el comportamiento del nivel del tanque. A medida que esta tapa sube:
  - Permite el paso de luz de forma controlada.
  - Activa secuencialmente los sensores colocados a distintas alturas.

Este diseño permite recrear el efecto de un líquido subiendo dentro del tanque, activando los sensores de nivel en función de su posición.


***
## Análisis y conclusiones:

Durante el desarrollo del proyecto, se abordaron múltiples dimensiones del proceso de automatización industrial, desde la simulación hasta la implementación física. A continuación, se presentan los principales análisis y reflexiones:

### Aspectos positivos

- **La lógica Ladder**, desarrollada tanto en CODESYS como en OPENPLC, demostró ser eficaz para interpretar correctamente los niveles del tanque y activar las salidas esperadas.
- La **interfaz HMI en CODESYS** permitió visualizar el estado del sistema en tiempo real y facilitó las pruebas de lógica.
- A pesar de las limitaciones físicas y de materiales, se logró un **montaje funcional** y representativo de un sistema de monitoreo automatizado.
- La **caja oscura** y la **tapa móvil** fueron soluciones efectivas para simular con precisión el comportamiento de un tanque real con sensores ópticos.

### Desafíos enfrentados

- El **montaje físico fue la parte más desafiante**, especialmente debido a la inestabilidad del cableado y la falta de jumpers adecuados.
- La **calibración de sensores IR** fue delicada, ya que su comportamiento varía con la luz ambiente y con pequeñas obstrucciones.
- Fue necesario **negar señales**, tanto por lógica como por el comportamiento físico de los sensores (que activan en LOW), lo cual introdujo cierta complejidad adicional.

### Aprendizajes clave

- La experiencia resaltó la importancia de una buena **planificación de hardware** y selección de materiales adecuados para evitar fallos en la fase de pruebas.
- Aprendimos cómo **traducir una simulación virtual a un sistema físico**, y cómo los errores que no se ven en software pueden emerger claramente en el prototipo.
- Se profundizó en el uso práctico de plataformas como **CODESYS** y **OPENPLC**, integrando conceptos vistos teóricamente en clase.

### Conclusión general

Este proyecto nos permitió acercarnos de forma práctica al mundo de la automatización industrial, entendiendo no solo cómo diseñar un sistema funcional, sino también cómo adaptarse ante fallos inesperados. A pesar de las limitaciones materiales, se logró un sistema operativo, documentado y replicable. Además, se cumplió con el objetivo de crear una solución que no dependiera exclusivamente del agua, sino que respondiera a cualquier tipo de líquido o elemento que active el sensor, lo que mejora su versatilidad.
