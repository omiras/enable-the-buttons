# Habilitar botones con eventos

Abre cada HTML en el navegador y completa su último `<script>`. El botón **Continuar** empieza deshabilitado: tu código debe habilitarlo cuando se cumpla la condición y volver a deshabilitarlo cuando deje de cumplirse. Escribe el JavaScript dentro de cada HTML. No necesitas instalar dependencias.

| Archivo | Reto |
| --- | --- |
| [index1.html](index1.html) | Seleccionar «Sí» en un `<select>` |
| [index2.html](index2.html) | Marcar la casilla de aceptación |
| [index3.html](index3.html) | Escribir un prefijo admitido y un teléfono de 9 cifras |

## Ver la solución en GitHub Pages

Cuando actives GitHub Pages desde la rama `solution`, podrás probar los tres ejercicios resueltos aquí:

- [Ejercicio 1: select](https://omiras.github.io/enable-the-buttons/index1.html)
- [Ejercicio 2: checkbox](https://omiras.github.io/enable-the-buttons/index2.html)
- [Ejercicio 3: teléfono y prefijo](https://omiras.github.io/enable-the-buttons/index3.html)

## Pistas comunes

1. Recupera el control que cambia y el botón con `document.querySelector()`.
2. Escucha `change` en el `<select>` o el checkbox. En los campos de texto del ejercicio 3, `input` permite comprobar mientras se escribe.
3. Lee `.value` en el `<select>` y los campos de texto; en un checkbox, lee `.checked`.
4. Actualiza la propiedad `.disabled` del botón. Si la condición es verdadera, `disabled` debe ser `false`; si deja de cumplirse, vuelve a `true`.

```js
const control = document.querySelector("#miControl");
const boton = document.querySelector("#miBoton");
control.addEventListener("change", function () {
  boton.disabled = !control.checked;
});
```

El fragmento muestra la técnica con nombres genéricos: usa los ID reales de cada ejercicio y decide qué condición necesitas comprobar.

### Ejercicio 3

El prefijo debe ser uno de `+34`, `+44`, `+49` o `+33`. El objeto `countryFlags` ya relaciona cada prefijo con una imagen. Para consultar una clave guardada en una variable, usa corchetes: `countryFlags[prefijo]`. Muestra la bandera en `#flagDisplay` cuando el prefijo sea válido y quítala cuando no lo sea. El teléfono debe tener exactamente nueve cifras. Comprueba los dos campos antes de habilitar el botón.

## Comprueba el comportamiento

- En `index1.html`, elige «Sí» y después «No»: el botón debe habilitarse y deshabilitarse.
- En `index2.html`, marca y desmarca la casilla: el botón debe seguir su estado.
- En `index3.html`, prueba un prefijo admitido con nueve cifras, cambia el prefijo por uno no admitido y borra una cifra del teléfono. Comprueba también que la bandera aparece y desaparece según el prefijo.

## Ayuda con IA

Copia y pega **todo** el contenido de [PROMPT-PARA-IA.md](PROMPT-PARA-IA.md) en ChatGPT antes de plantear tu duda. Pide una pista sobre el paso en el que te has atascado.
