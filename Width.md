# Sistema de rejillas basado en width

Similar a [grid](https://github.com/Karasu-themes/karasu/wiki/Grid), `layout.width` nos permite generar layout basados en porcentaje dándonos una variedad de posibilidades en nuestras estructuras.

| Clase | medida |
| ------------- | ------------- |
| `w{num}`  |  todo |
| `w{num}-xs`  |  > 480px |
| `w{num}-sm`  |  > 567px |
| `w{num}-md`  |  > 768px |
| `w{num}-lg`  |  > 992px |
| `w{num}-xlg`  |  > 1200px |

`{num}` es un valor numérico múltiplo de 5 _(5, 10, 15, etc)_ con un máximo de 100.

## Filas

`layout.width` no cuenta con una clase especifica para ordenar por filas cada columna. Se recomienda utilizar `karasu.utils` o bien agregar una propia.

```html
<div class="flex wrap">
<div class="w100 c50-sm"></div>
<div class="w100 c50-sm"></div>
<div class="w100 c50-sm"></div>
</div>
```

## Modificar la cantidad de porcentaje

Si usa sass, puede modificar dicho valor desde `./source/core/settings`, buscando la variable `$layout-grid-columns-widths`.