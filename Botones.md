# Botones

> Los botones nos permiten declarar acciones que puede llevar a cabo el usuario, úsalos para decirle al usuario que hacer.

## Estructura

```html
<a href="#urlHere" class="btn {...}">Botón</a>
```

## Badge

```html
<a href="#urlHere" class="btn is-badge">Botón</a>
```

## Iconos

Para agregar un icono simplemente agregue un elemento `<i>` o `<span>` dentro del contenedor que incluya la clase `.btn`

```html
<a href="#urlHere" class="btn"><i class="fa fa-chevron-down"></i>Botón</a>
```

## Espaciado

El componente `component.button` cuenta con unas clases que nos permiten separar un botón de otro, agregue alguna de las siguientes clases a un contenedor `.btn`

| Clase | salida |
| ------------- | ------------- |
| `.offset-left`  | margin-left: 8px;  |
| `.offset-right`  | margin-right: 8px;  |
| `.offset-top`  | margin-top: 8px;  |
| `.offset-bottom`  | margin-bottom: 8px;  |

### Uso

```html
<a href="#urlHere" class="btn offset-right">Botón #1</a>
<a href="#urlHere" class="btn">Botón #2</a>
```

## Color

| Clase | salida |
| ------------- | ------------- |
| `is-color`  | #6a74ec  |
| `is-red`  | #be6161  |
| `is-green`  | #8fa975 |
| `is-blue`  | #6a92ec |
| `is-yellow`  | #b5a15c |
| `is-opposite`  | #263238 |

### Uso
```html
<a href="#urlHere" class="btn is-color">Botón</a>
```