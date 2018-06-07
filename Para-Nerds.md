# Fonendoscopio análogo
## Señal de Salida
![Caracterización señal de salida en el dominio del tiempo](http://i66.tinypic.com/2wr0th5.jpg)

Figura 1.Caracterización señal de salida en el dominio del tiempo


![Caracterización señal de salida dominio de la frecuencia](http://i67.tinypic.com/2e53a51.jpg)

Figura 2.Caracterización señal de salida en el dominio del tiempo

* Amplitud (Señal de Salida):  1 Vpp
* Banda de frecuencias de interés : 10 - 100 (Hz)

## Circuito amplificador diseñado

### Especificaciones:
* Banda de frecuencias de operación: 0 - 19k (Hz)
* Tensión de alimentación: ±5V
* Corriente de alimentación máxima:  100mA

### Esquemático
![](http://i65.tinypic.com/mshzyd.jpg)

Figura 3.  Esquemático circuito diseñado

### PCB
![](http://i64.tinypic.com/1629vgo.jpg)

Figura 4. PCB del circuito impreso

## Servidor Python:
Se emplea un servidor python que usa un archivo html, para poder mostrar la información del paciente la cual será enviada por la llave WiFi.
### Página:

![](http://i68.tinypic.com/2agsruu.png)

## Filtro Digital (Implementado en el SAM3S)

![](http://i67.tinypic.com/11m8ade.png)

Figura 5. Respuesta en frecuencia filtro pasabandas implementado en el microcontrolador SAM3S, con frecuencias de paso entre 20 Hz y 40 Hz.

![](http://i64.tinypic.com/9hma92.png)

Figura 6. Muestra de filtrado implementado en **MATLAB**.