## Integrantes
1. Luisa Niño     0000242467
2. David Galeano    0000243193

***
### Aportes
* Luisa Niño: OpenPLC (primario)/Codesys (secundario)/Maquetado
* David Galeano: Codesys (primario)/OpenPLC (secundario)/Maquetado

***
## Introduccion:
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

### OpenPLC



### Funcionamiento:
***
## Prototipado:
***
## Análisis y conclusiones: