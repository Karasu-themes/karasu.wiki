# Utilities
Conjunto de clases para manipular valores css de uso comun.

## Display

| Clase | salida |
| ------------- | ------------- |
| `.inline`  | display: inline; |
| `.iblock`  | display: inline-block; |
| `.flex`  | display: flex; |
| `.iflex`  | display: inline-flex; |

## Flexbox

| Clase | salida |
| ------------- | ------------- |
| `.wrap`  | flex-wrap: wrap; |
| `.nwrap`  | flex-wrap: no-wrap; |
| `.content-start`  | justify-content: flex-start; |
| `.content-end`  | justify-content: flex-end; |
| `.content-around`  | justify-content: flex-around; |
| `.content-between`  | justify-content: flex-between; |
| `.content-center`  | justify-content: flex-center; |
| `.content-stretch`  | justify-content: stretch; |
| `.item-start`  | align-items: flex-start; |
| `.item-end`  | align-items: flex-end; |
| `.item-center`  | align-items: flex-center; |
| `.item-stretch`  | align-items: stretch; |
| `.self-start`  | align-self: flex-start; |
| `.self-end`  | align-self: flex-end; |
| `.self-center`  | align-self: flex-center; |
| `.self-stretch`  | align-self: stretch; |
| `.row`  | flex-direction: row; |
| `.row-reverse`  | flex-direction: row-reverse; |
| `.column`  | flex-direction: column; |
| `.column-reverse`  | flex-direction: column-reverse; |

## Padding

| Clase | salida |
| ------------- | ------------- |
| `.p{num}`  | padding: {num}px |
| `.p{num}-l`  | padding-left: {num}px |
| `.p{num}-t`  | padding-top: {num}px |
| `.p{num}-r`  | padding-right: {num}px |
| `.p{num}-b`  | padding-bottom: {num}px |
| `.p{num}-x`  | padding-left: {num}px; padding-right: {num}px; |
| `.p{num}-y`  | padding-top: {num}px; padding-bottom: {num}px; |

> {num} es un valor numérico múltiplo de 4 (máximo 48).


## Margin

| Clase | salida |
| ------------- | ------------- |
| `.m-auto`  | margin-left: 0px; padding-right: 0px; |
| `.m{num}`  | margin: {num}px |
| `.m{num}-l`  | margin-left: {num}px |
| `.m{num}-t`  | margin-top: {num}px |
| `.m{num}-r`  | margin-right: {num}px |
| `.m{num}-b`  | margin-bottom: {num}px |
| `.m{num}-x`  | margin-left: {num}px; margin-right: {num}px; |
| `.m{num}-y`  | margin-top: {num}px; margin-bottom: {num}px; |

> {num} es un valor numérico múltiplo de 4 (máximo 48).

## Text

| Clase | salida |
| ------------- | ------------- |
| `.txt-left`  | text-align: left; |
| `.txt-center`  | text-align: center; |
| `.txt-right`  | text-align: right; |

## Puntos de ruptura

La mayoría de `utils` que encontraras en `karasu.utils` tienen su punto de ruptura (breakpoint), esto significa que podremos utilizar un estilo diferente para cada tipo de pantalla. Para activarlo simplemente agrega `-{breakpoint}` al final del nombre de la clase:

| breakpoint | medida |
| ------------- | ------------- |
| `-xs`  |  > 480px |
| `-sm`  |  > 567px |
| `-md`  |  > 768px |
| `-lg`  |  > 992px |
| `-xlg`  |  > 1200px |

### Ejemplo

```html
<div class="txt-left-md">Texto alineado a la derecha</div>
```

## Ocultar elementos

> En proceso