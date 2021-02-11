# Tabs
Agrupa y organiza mucho contenido de forma rápida.

## Estructura

```html
<div class="tab">
<div class="tab-select">
    <button data-id="i1" class="tab-select-item is-active">Element #1</button>
    <!-- {...tab-select-item} -->
</div>
<div class="tab-item is-active" id="i1">
<!-- {...} -->
</div>
<!-- {...tab-item} -->
</div>
```

## Inicializar

Para poder activar el funcionamiento de este componente, debemos agregar el modulo `karasu.component` o `karasu`.

```html
<script src="../dest/js/karasu.component.js"></script>
<!-- or -->
<script src="../dest/js/karasu.js"></script>
```