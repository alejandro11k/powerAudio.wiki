Entrega4
========

**Tareas y procedimientos**
---------------------------

#### Como usuario quiero poder vusualizar el progreso y la duracion de la lista que se esta ejecutando en el Schedule

Al crear una lista y darle play a la misma en la parte superior se puede ver una barra de progreso que muestra cuanto falta para que la lista termine de ejecutarse y el tiempo que va transcurriendo mientras la misma esta sonando

#### Como usuario quiero poder borrar la lista completa en el Scheduler sin tener que borrar item por item

Al presionar duarnte 2 segundos el boton + que se utiliza para agregar elementos a la lista, la misma se borrara completamente

#### Como usuario quiero visualizar de manera stardard el boton que inicia y para el metronomo

Cuando el metronomo no esta en funcionamiento muestra el icono ▹ y una vez accionado este se muesta ■ en color rojo

#### Como usuario quiero poder elegir que uno o dos beats que suenen diferente cada x pulsos

Ajustar los numeros deseados utilizando los botons +/- que se encuentran en la parte inferior-derecha de la pantalla. Esto puede realizarse antes de iniciar el metronomo, durante e icluso mientras la opcion propia esta en ejecucion. 

Tambien puedo visualizar en la parte superior izquierda, a la derecha y a la izquierda del timer counters de los beats.

Ademas el sonido de los streesers se adapta automaticamente al sonido seleccionado para el metronomo.

#### Como usuario quiero poder solo escuchar el o los beats que suenan unicamente cada x pulsos

Una vez seleccionados el o los stressed beats accionar el switch con la leyenda "Stress only"

#### Como usuario quiero que la presentacion visual del metronomo sea agradable

El metronomo presenta un diseño minimalista en cuanto a elementos y disposicion de los mismos.

## Demo

https://power-audio.netlify.com/

## Codigo

https://github.com/alejandro11k/powerAudio/tree/entrega4

## Arquitectura
 
 audioWorklet https://www.w3.org/TR/webaudio/#audioworklet

 javascript: http://exploringjs.com/es6.html

 vueJs: https://vuejs.org/
 vuex: https://vuex.vuejs.org
 vue-material: https://vuematerial.io/
 
 netlify: https://www.netlify.com/
