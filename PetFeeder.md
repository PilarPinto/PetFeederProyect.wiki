### The solution you and your pet needs

**Problema:** Según la revista Dinero, este año, 1 de cada 3 familias colombianas tienen mascota, se muestra que hay una tendencia en el crecimiento de este factor[1]. Gran proporción de esas personas trabaja, estudia o realiza actividades fuera de su casa, por lo que las mascotas pueden pasar varias horas solas sin recibir alimento. Para resolver este problema está: **PetFreeder**.

![petfreeder](https://github.com/PilarPinto/PetFeederProyect/blob/master/PETIMAGE.png)
##### Modificada de http://reachoutradio.org/programs/petsus

# Funciones

* Modifica los días, horas y número de veces a alimentar a tu mascota desde tu celular.
* Aliméntala si prefieres manualmente o a través de la app en tu celular.
* Controla las porciones entregadas a tu mascota 

# Diagrama de bloques


# Diagrama estructural

![petfreeder](https://github.com/PilarPinto/PetFeederProyect/blob/master/DiaEstru.PNG)

# Diagrama funcional

![](https://github.com/PilarPinto/PetFeederProyect/blob/master/Diagrama%20Funcional.png)

# Elementos de hardware

##RTC

El dispositivo RTC permite entregar una fecha, hora, minutos y segundos, esta compuesto por el integrado DS1307 embebido en un chip que cuenta con alimentación continua debido a una bateria de Litio. Este dispositivo hace uso del protocolo I2C para generar una transmisión de los datos refrescando cada segundo los mismos.
Los registros de este dispositivo están localizados desde la dirección 00h a 07h.

![](https://github.com/PilarPinto/PetFeederProyect/blob/master/2822215068-estructura%20datos%20RTC.png)

**Referencia**
[1]*Ávila Raul* Mascotas en Colombia: Cariño con Millones. Tomado de: http://www.dinero.com/opinion/columnistas/articulo/mascotas-en-colombia-carino-con-millones-por-raul-avila/224703