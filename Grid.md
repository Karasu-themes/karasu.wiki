# Sistema de rejillas
Crea layout en poco tiempo.

## Medidas

`karasu.layout` cuenta con 5 medidas que nos proporcionaran un layout pensado en **mobile-first**.

| Clase | medida |
| ------------- | ------------- |
| `c{num}`  |  todo |
| `c{num}-xs`  |  > 480px |
| `c{num}-sm`  |  > 567px |
| `c{num}-md`  |  > 768px |
| `c{num}-lg`  |  > 992px |
| `c{num}-xlg`  |  > 1200px |

`{num}` es un valor numérico de 1 entre 12.

## Filas

`karasu.layout` no cuenta con una clase especifica para ordenar por filas cada columna. Se recomienda utilizar `karasu.utils` o bien agregar una propia.

```html
<div class="flex wrap">
<div class="c12 c4-sm"></div>
<div class="c12 c4-sm"></div>
<div class="c12 c4-sm"></div>
</div>
```

## Modificar puntos de ruptura

Si usa sass, puede modificar los puntos de ruptura por defecto de `karasu` desde `./source/core/settings`