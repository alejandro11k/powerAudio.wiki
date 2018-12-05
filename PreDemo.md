Entrega4
========

**Tareas y procedimientos**
---------------------------

#### Como usuario quiero poder vusualizar en la interfaz el pulso de la lista que se esta ejecutando en el Schedule

Al crear una lista y darle play a la misma en la parte superior arriba de la barra de progreso se muestra el pulso actual de la velocidad a la que se esta ejecutando el metronomo

#### Como usuario quiero saber si la aplicacion no funciona en mi navegador

Al cargar la aplicacion en un browser no compatible con audioWorklet se muestra en la parte superior un mensaje en rojo que lo indica y el boton de play se encuentra desabilitado tanto para el metronomo como para el scheduler

**Extras**
----------

Se reemplazo el uso de la libreria easyTimer en el metronomo por el propio clock del worker.

Se desabilito la navegacion cuando el metronomo o el schdeluder estan en funcionamiento

Se contemplo que cualquiera sea el orden que se le de a las funcionalidades del metronomo estas se comporten como fueron descriptas en las anteriores entregas

## Demo

https://power-audio.netlify.com/

## Codigo

https://github.com/alejandro11k/powerAudio/tree/predemo

## Arquitectura
 
 audioWorklet https://www.w3.org/TR/webaudio/#audioworklet

 javascript: http://exploringjs.com/es6.html

 vueJs: https://vuejs.org/

 vuex: https://vuex.vuejs.org
 
 vue-material: https://vuematerial.io/
 
 netlify: https://www.netlify.com/
