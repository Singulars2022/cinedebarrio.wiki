# Public (a veces también llamada static)

Aquí van todos los recursos "publicos" que deben poder ser accedidos desde el navegador del cliente _sin reestricción alguna_. Generalmente:

- Imágenes
- Audio
- Puede haber vídeo
- Archivos CSS

# src (sources - código fuente)

## assets

- Recursos que van a pasar por proceso de Webpack y de Babel
- Objetivo es generar uno o varios .js, .css, para que el cliente solo tenga que descargar pocos recursos. 
- Además, tiene la ventaja que comprime el CSS y JS
- Babel también transforma el JS para que sea compatible con el 99,8% de todos los navegadores existentes en el mundo.

### icons (y otras subcarpetas)

Podemos a partir si lo estimaís necesario crear subcarpetas dentro de assets, para organizar todos recursos.  

## Componentes

Van todos nuestros componentes .vue

### UX

Típicamente van los componentes reutilizables con muy poca lógica, y que son elementos de interfaz de usuario que cumplen un cometido específico. Algunos ejemplos: los botones de nuestra app, un modal, toasts, pop up, badges.

### pages

Van las páginas de una app que no son componentes en sí. Tipo:

- Contáctanos (esta página podría tener dentro un componetne FormContact.vue)
- Instrucciones
- Ayuda
- 


