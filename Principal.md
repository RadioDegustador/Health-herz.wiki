# Health - Herz 

## Grupo de trabajo

Bienvenidos a este espacio, en el cual se mostrará el avance correspondiente proyecto propuesto en el curso de Sistemas Embebidos (2016508-1), este proyecto es desarrollado por Diana Castaño, Leonardo Pérez y Nicolas González.

### Contactos:
* Diana Patricia Castaño Cortés Código: 25451735 Correo institucional: dpcastanoc@unal.edu.co

* Carlos Leonardo Pérez Liévano Código: 25451760 Correo institucional: clperezl@unal.edu.co

* Nicolas Eduardo González Padilla Código: 25451730 Correo institucional: negonzalezp@unal.edu.co

Se aclara que esta NO es una web oficial de la Universidad Nacional de Colombia, somos un grupo de estudiantes que documentan el trabajo desarrollado para el curso de Sistemas Embebidos.

## Antecedentes

De acuerdo con la Organización mundial de la salud, en 2012 alrededor de 17.5 millones de muertes fueron dadas por enfermedades cardíacas [1], de las cuales el 75%  de estas se dieron países en vía de desarrollo; para empeorar la situación las posibilidades de supervivencia disminuye en zonas que no cuentan con un adecuado servicio de salud.

## ¿Qué es?

Dispositivo electrónico dedicado a la recolección de muestras auditivas de auscultación cardiaca, diseñado para facilitar el trabajo de profesionales de la salud que trabajen tanto en espacios urbanos como rurales. 

## ¿Para qué sirve?

Facilita la recolección y comparación de muestras de auscultación cardiaca, con miras a facilitar el diagnóstico médico de enfermedades cardiacas.
Inicialmente el producto se plantea como una herramienta que facilite el tratamiento en población rural, generando la posibilidad de que un sólo profesional de la salud recolecte muestras que serán analizadas por un grupo más grande de médicos especializados en dolencias cardíacas.

## Concepción artística

![Concepción artística del producto](http://i65.tinypic.com/23h8t35.jpg)

## Diagrama de flujo del producto

![Diagrama de flijo del producto](https://bitbucket.org/repo/K8okjo/images/775098157-diagrama_flujo_total.jpg)

En la imagen anterior se puede ver el diagrama de flujo planteado para nuestro producto, a continuación listaremos cada una de las etapas y un breve resumen de su funcionamiento.

* **Adquisición de la señal cardíaca:** Esta etapa se realiza mediante el amplificador de instrumentación AD620 que tiene a la entrada dos micrófonos _Electret_ en modo diferencial, el diseño del mismo se realizó en el proyecto final de la asigatura Electrónica Análoga II.

* **Conversión análoga-digital de la señal:** En esta etapa se hará uso del conversor análogo-digital de 10 bits disponible en el microcontrolador _SAM3N_, que está montado la tarjeta embebida en la que se desarrollará el producto. 

* **Procesamiento digital de señal:** Esta etapa se realizará en el microcontrolador _SAM3N_, en esta se filtrará la señal recibida por los microfonos aplicando un filtro pasa banda entre 1Hz y 400Hz (frecuencias en las que se encontrará nuestra señal de interés), adicionalmente es necesario implementar un filtro rechaza-banda a 60Hz para eliminar el ruido proveniente de la red eléctrica.

* **Montar los datos en servidor local:** Esta etapa se realizara en el microprocesador _i.MX283_ disponible en la tarjeta embebida en la que se desarrollará el producto. Se creará un servidor python en la cual se graficará la señal cardíaca, ya filtrada, y adicionalmente se permitira guardarla en un archivo de texto plano según lo requiera el profesional de la salud para su posterior análisis. 

* **Visualización:** Está ultima etapa es en la que ratifica la flexibilidad de nuestro producto, ya que la visualización podra hacerse a través de cualquier dispositivo que cuente con un navegador web (Ej: computador, smartphone, etc).

## Resultados
![](https://bitbucket.org/repo/gkbknX5/images/4246960603-Screenshot_20180607-162045.png)

### Referencias

[1] World Health Organization, A global brief on   hypertension.Publication date: April 2013.  Available at: https://goo.gl/DhwbkM
