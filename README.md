# Ruleta Sí / No

Una ruleta de decisiones en un solo archivo HTML: sin dependencias, sin build, sin servidor.
Se abre con doble click o desde <https://fsola99.github.io/ruleta/>.

El slider reparte el disco entre **Sí** y **No**, y la rueda se dibuja con esas proporciones exactas.

## Controles

| Acción | Resultado |
| --- | --- |
| Click en el botón o en la rueda | Siempre **SÍ** |
| `Enter` | Giro honesto: respeta el porcentaje del slider |
| `Espacio` con la rueda enfocada | Siempre **SÍ** |
| `Shift` + click | Giro honesto, solo esa vez |
| `H` | Alterna el modo honesto de forma permanente |

Con el slider en 0 % de "Sí" no queda sector donde aterrizar y el giro amañado cae en **No**;
un 1 % basta para que siga funcionando.

## Cómo está hecho

La rueda es un `<canvas>` de dos sectores. Antes de animar, el giro elige el ángulo de llegada
—dentro del sector "Sí", o según la probabilidad real en modo honesto— y de ahí deriva la rotación
final; la animación son 5 a 7 vueltas con easing hasta ese ángulo ya decidido.

Respeta `prefers-reduced-motion` y es navegable por teclado.
