# Collapse

Crea elementos ocultos de forma simple.

## Estructura

```html
<div class="collapse">
   <button class="collapse-trigger">collapse.button</button>
   <div class="collapse-content">{...}</div>
</div>
<!-- {...collapse} -->
```
:warning: Por defecto el componente `collapse` no cuenta con un diseño definido (Solo lo básico para ocultar/mostrar el contenido).

## Activar contenido por defecto

Si por algún motivo necesitamos mostrar el contenido de forma automática, debemos agregar la clase `is-active` a los contenedores que contengan las clases `collapse-trigger` y `collapse-content` respectivamente.

```html
<div class="collapse">
   <button class="collapse-trigger is-active">collapse.button</button>
   <div class="collapse-content is-active">{...}</div>
</div>
<!-- {...collapse} -->
```


## Modo acordeón

El componente `collapse` cuenta con un modo acordeón básico que podemos activar simplemente agregando la clase `is-collapsible` al contenedor que contenga la clase `collapse` a secas.

```html
<div class="collapse">
   {...}
</div>
<!-- {...collapse} -->
```


## Inicializar

Para poder activar el funcionamiento de este componente, debemos agregar el modulo `karasu.component` o `karasu`.

```html
<script src="../dest/js/karasu.component.js"></script>
<!-- or -->
<script src="../dest/js/karasu.js"></script>
```