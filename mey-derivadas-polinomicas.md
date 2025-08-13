[← Regresar al Índice](README.md)

---

# 📐 Clase: Derivadas de Funciones Polinómicas

## 1. Definición de derivada

La **derivada** de una función $f(x)$ en un punto $x$ se define como:

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

La derivada representa la **razón de cambio instantánea** o la **pendiente de la recta tangente** en ese punto.

---

## 2. Reglas básicas de derivación

### 2.1 Regla de la constante
Si $f(x) = c$ (donde $c$ es una constante):
$$f'(x) = 0$$

### 2.2 Regla de la potencia
Si $f(x) = x^n$ (donde $n$ es un número real):
$$f'(x) = n \cdot x^{n-1}$$

### 2.3 Regla del múltiplo constante
Si $f(x) = c \cdot g(x)$:
$$f'(x) = c \cdot g'(x)$$

### 2.4 Regla de la suma y resta
Si $f(x) = g(x) \pm h(x)$:
$$f'(x) = g'(x) \pm h'(x)$$

---

## 3. Derivadas de funciones polinómicas

### 3.1 Ejemplos básicos

| Función      | Derivada       |
| ------------ | -------------- |
| $f(x) = 5$   | $f'(x) = 0$    |
| $f(x) = x$   | $f'(x) = 1$    |
| $f(x) = x^2$ | $f'(x) = 2x$   |
| $f(x) = x^3$ | $f'(x) = 3x^2$ |
| $f(x) = x^4$ | $f'(x) = 4x^3$ |

### 3.2 Polinomio general
Para $f(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0$:

$$f'(x) = n a_n x^{n-1} + (n-1) a_{n-1} x^{n-2} + \cdots + a_1$$

---

## 4. Ejemplo paso a paso

**Dada:** $f(x) = 3x^4 - 5x^3 + 2x^2 - 7x + 1$

**Derivar término por término:**

- $\frac{d}{dx}(3x^4) = 3 \cdot 4x^3 = 12x^3$
- $\frac{d}{dx}(-5x^3) = -5 \cdot 3x^2 = -15x^2$
- $\frac{d}{dx}(2x^2) = 2 \cdot 2x = 4x$
- $\frac{d}{dx}(-7x) = -7 \cdot 1 = -7$
- $\frac{d}{dx}(1) = 0$

**Resultado:**
$$f'(x) = 12x^3 - 15x^2 + 4x - 7$$

---

## 5. Propiedades de las derivadas

### 5.1 Interpretación geométrica
- La derivada en un punto es la **pendiente de la recta tangente**
- Si $f'(x) > 0$: la función es **creciente**
- Si $f'(x) < 0$: la función es **decreciente**
- Si $f'(x) = 0$: **punto crítico** (posible máximo o mínimo)

### 5.2 Interpretación física
- En problemas de movimiento: $f'(x)$ representa la **velocidad**
- En problemas de economía: $f'(x)$ representa la **razón de cambio marginal**

### 5.3 Continuidad y derivabilidad
- Si una función es derivable en un punto, entonces es continua en ese punto
- El recíproco no siempre es cierto

---

## 6. Aplicación práctica: Crecimiento de una planta

**Problema:** La altura de una planta (en cm) después de $t$ días está dada por:
$$h(t) = 0.2t^3 - 0.5t^2 + 3t + 5$$

**Encontrar la velocidad de crecimiento:**

$$h'(t) = \frac{d}{dt}(0.2t^3 - 0.5t^2 + 3t + 5)$$

$$h'(t) = 0.6t^2 - t + 3$$

**Interpretación:**
- $h'(t)$ = velocidad de crecimiento (cm/día)
- En $t = 1$ día: $h'(1) = 0.6(1)^2 - 1 + 3 = 2.6$ cm/día
- En $t = 3$ días: $h'(3) = 0.6(9) - 3 + 3 = 5.4$ cm/día

**Conclusión:** La planta crece más rápido conforme pasan los días.

---

## 7. Puntos críticos y optimización

### 7.1 Encontrar puntos críticos
Los puntos críticos ocurren cuando $f'(x) = 0$

**Ejemplo:** Para $f(x) = x^3 - 3x^2 + 2$
- $f'(x) = 3x^2 - 6x = 3x(x - 2)$
- Puntos críticos: $x = 0$ y $x = 2$

### 7.2 Clasificación de puntos críticos
- **Máximo local:** $f'(x)$ cambia de (+) a (-)
- **Mínimo local:** $f'(x)$ cambia de (-) a (+)
- **Punto de inflexión:** $f'(x)$ no cambia de signo

---

## 8. Ejercicios propuestos

### Ejercicio 1
Encuentra la derivada de:
a) $f(x) = 2x^5 - 3x^4 + x^2 - 8$
b) $g(x) = 4x^3 + 7x - 2$
c) $h(x) = x^6 - 5x^3 + 10$

### Ejercicio 2
Dada $f(x) = x^4 - 4x^3 + 6x^2$:
a) Encuentra $f'(x)$
b) Determina los puntos críticos
c) Evalúa $f'(2)$ e interpreta el resultado

### Ejercicio 3
La posición de un objeto está dada por $s(t) = t^3 - 6t^2 + 9t + 1$ metros.
a) Encuentra la velocidad $v(t) = s'(t)$
b) ¿En qué momento la velocidad es cero?
c) ¿Cuál es la velocidad en $t = 4$ segundos?

---

## 9. Resumen de fórmulas

| Regla     | Función              | Derivada                |
| --------- | -------------------- | ----------------------- |
| Constante | $f(x) = c$           | $f'(x) = 0$             |
| Potencia  | $f(x) = x^n$         | $f'(x) = nx^{n-1}$      |
| Múltiplo  | $f(x) = cg(x)$       | $f'(x) = cg'(x)$        |
| Suma      | $f(x) = g(x) + h(x)$ | $f'(x) = g'(x) + h'(x)$ |
| Resta     | $f(x) = g(x) - h(x)$ | $f'(x) = g'(x) - h'(x)$ |

### Notaciones comunes
- $f'(x)$ ← Notación de Lagrange
- $\frac{df}{dx}$ ← Notación de Leibniz
- $\frac{d}{dx}[f(x)]$ ← Operador diferencial

---

# 📝 Notas personales

*Escribe aquí tus notas, dudas o ejercicios adicionales...*
