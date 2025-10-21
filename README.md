# Objeto Math en JavaScript

## ¿Qué es?
El objeto `Math` en JavaScript permite realizar operaciones matemáticas complejas sin necesidad de librerías externas. No se construye con `new`, sino que se usa directamente como `Math.función()`.

## Principal uso
Se utiliza para:
- Calcular potencias, raíces, redondeos y valores absolutos.
- Generar números aleatorios.
- Acceder a constantes matemáticas como π (PI) o e (Euler).

## Principales propiedades
- **Math.PI** → Devuelve el valor de π (3.141592653...).
- **Math.E** → Devuelve el número de Euler (2.718...).
- **Math.LN2** → Devuelve el logaritmo natural de 2.
- **Math.SQRT2** → Devuelve la raíz cuadrada de 2.

## Métodos más usados
| Método | Descripción | Ejemplo |
|--------|--------------|----------|
| `Math.round(x)` | Redondea al entero más cercano | `Math.round(4.6)` → 5 |
| `Math.floor(x)` | Redondea hacia abajo | `Math.floor(4.9)` → 4 |
| `Math.ceil(x)` | Redondea hacia arriba | `Math.ceil(4.1)` → 5 |
| `Math.random()` | Devuelve un número aleatorio entre 0 y 1 | `Math.random()` |
| `Math.sqrt(x)` | Raíz cuadrada de x | `Math.sqrt(9)` → 3 |
| `Math.pow(x, y)` | x elevado a la potencia y | `Math.pow(2, 3)` → 8 |
| `Math.abs(x)` | Valor absoluto de x | `Math.abs(-5)` → 5 |

## Ejemplo práctico
En el archivo `index.html` se muestra cómo generar un número aleatorio del 1 al 10 y calcular su raíz cuadrada.
