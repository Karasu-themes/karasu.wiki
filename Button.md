# Botones

> Úsalos para decirle al usuario que acción debe tomar.

## Estructura

```html
<a href="#urlHere" class="btn {...}">Botón</a>
```

## Badge

```html
<a href="#urlHere" class="btn is-badge">Botón</a>
```

## Iconos

Para agregar un icono simplemente agregue un elemento `<i>` o `<span>` con la clase `btn-icon` dentro del contenedor que incluya la clase `.btn`

```html
<a href="#urlHere" class="btn"><i class="fa fa-chevron-down btn-icon"></i>Botón</a>
```

> puede usar un set de iconos como FontAwesome, material designs o similar.

### Usar solo iconos

Se puede dar el caso que solo necesitemos usar únicamente un icono sin texto, para esos casos, agregue la clase `is-only-icon` al contenedor que contiene la clase `btn`.

```html
<a href="#urlHere" class="btn"><i class="fab fa-github btn-icon"></i></a>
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