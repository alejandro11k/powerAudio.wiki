Entrega2
========

**Tareas y procedimientos**
---------------------------

#### Como usuario quiero poder iniciar el metronomo

Si el metronomo se encuentra apagado, presiono el boton on/off

#### Como usuario quiero poder detener el metronomo

Si el metronomo se encuentra en funcionamiento, presiono el boton on/off

#### Como usuario quiero poder cambiar la velocidad del metronomo

Deslizar el slide con la leyenda bpm, debajo del mismo se ve el valor en bpm de la velocidad seleccionada

#### Como usuario quiero poder cambiar el volumen de sonido del metronomo

Deslizar el slide con la leyenda vol para ajustar el volumen, devajo vera un valor que va de 0.03 minimo a 1.5 maximo e indica la intensidad del volumen del metronomo

#### Como usuario quiero poder elegir distintos sonidos para el click del metronomo

Debajo de la leyenda sound se encuentran dos radial, pudiendo seleccionar uno a la vez.

#### Como usuario quiero saber si el metronomo funciona en mi navegador

Se visualizar en la parte inferior si el navegador soporta audioWorklet, este chequeo se realiza cada vez que se recarga la pagina

#### Extra

Prototipada do la funcionalidad de limitar el tiempo del metronomo principal, desde la consola del navegador escribir b(valor) donde un valor > a 0 determina la cantidad de beats del metronomo antes de que este se detenga

Prototipado de la funcionalidad de rutinas de motronomo, desde la consola del navegador escribir s.test()

## Demo

https://power-audio.netlify.com/

## Codigo

https://github.com/alejandro11k/powerAudio/tree/entrega2

## Arquitectura
 
 audioWorklet https://www.w3.org/TR/webaudio/#audioworklet

 html5 https://www.w3.org/TR/html5/

 javascript: http://exploringjs.com/es6.html

 netlify: https://www.netlify.com/
