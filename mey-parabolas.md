[← Regresar al Índice](README.md)

---

# 📐 Propiedades de las Parábolas (Funciones Cuadráticas)

## 1. Forma general

Una función cuadrática tiene la forma general:

$$f(x) = ax^2 + bx + c$$

donde $a \neq 0$, $b$ y $c$ son números reales.

---

## 2. Propiedades principales

### a) Dirección de la apertura

- **Si $a > 0$:** La parábola abre hacia arriba (tiene un mínimo en el vértice)
- **Si $a < 0$:** La parábola abre hacia abajo (tiene un máximo en el vértice)
  
  ![Texto alternativo](image.png "Título opcional")

**Ejemplo:**
En $P(x) = -0.3x^2 + 3x + 5$, como $a = -0.3 < 0$, la parábola tiene un máximo (por ejemplo, consumo óptimo de agua).

### b) Vértice de la parábola

El vértice es el punto crítico (máximo o mínimo) y se calcula con:

$$x_v = -\frac{b}{2a}$$

Para encontrar la coordenada $y$ del vértice:
$$y_v = f(x_v)$$

**Vértice:** $(x_v, y_v)$

### c) Eje de simetría

La parábola es simétrica respecto a la recta vertical:
$$x = x_v = -\frac{b}{2a}$$

### d) Discriminante y raíces

El discriminante es: $\Delta = b^2 - 4ac$

- **Si $\Delta > 0$:** Dos raíces reales distintas
- **Si $\Delta = 0$:** Una raíz real doble
- **Si $\Delta < 0$:** No hay raíces reales

Las raíces se calculan con:
$$x = \frac{-b \pm \sqrt{\Delta}}{2a}$$

---

## 3. Ejemplo práctico: Cantidad óptima de agua

**Problema:** Una planta necesita una cantidad específica de agua diaria. El rendimiento de la planta (en kg de producción) según los litros de agua aplicados está dado por:

$$P(x) = -0.3x^2 + 3x + 5$$

donde $x$ = litros de agua diarios y $P(x)$ = kg de producción.

**Análisis:**
- **Coeficientes:** $a = -0.3$, $b = 3$, $c = 5$
- **Dirección:** Como $a = -0.3 < 0$, la parábola abre hacia abajo (máximo)
- **Vértice (cantidad óptima de agua):** 
  - $x_v = -\frac{3}{2(-0.3)} = -\frac{3}{-0.6} = 5$ litros
  - $P(5) = -0.3(5)^2 + 3(5) + 5 = -7.5 + 15 + 5 = 12.5$ kg
  - **Óptimo:** 5 litros de agua producen 12.5 kg (máximo rendimiento)
- **Eje de simetría:** $x = 5$ litros
- **Discriminante:** $\Delta = (3)^2 - 4(-0.3)(5) = 9 + 6 = 15 > 0$

**Interpretación:** La planta alcanza su máximo rendimiento con exactamente 5 litros de agua diarios.

---

## 4. Resumen de fórmulas

| Elemento        | Fórmula                               |
| --------------- | ------------------------------------- |
| Vértice (x)     | $x_v = -\frac{b}{2a}$                 |
| Vértice (y)     | $y_v = f(x_v)$                        |
| Eje de simetría | $x = x_v$                             |
| Discriminante   | $\Delta = b^2 - 4ac$                  |
| Raíces          | $x = \frac{-b \pm \sqrt{\Delta}}{2a}$ |

---

## 5. Metodología para Problemas de Optimización

### 📊 **¿Qué es la Optimización?**

La **optimización** es el proceso de encontrar el valor máximo o mínimo de una función. En el caso de las parábolas, buscamos el **vértice** que representa el punto óptimo.

### 🔍 **Pasos para Resolver Problemas de Optimización**

```mermaid
graph TD
    A[ Identificar la función cuadrática] --> B[ Verificar el coeficiente 'a']
    B --> C{¿a > 0 o a < 0?}
    C -->|a > 0| D[Mínimo en el vértice]
    C -->|a < 0| E[Máximo en el vértice]
    D --> F[ Calcular el vértice]
    E --> F
    F --> G[ Interpretar el resultado]
    G --> H[ Verificar la respuesta]
```

### 📋 **Proceso Paso a Paso**

#### **Paso 1: Identificar la función cuadrática**
- Establecer la función $f(x) = ax^2 + bx + c$
- Identificar los coeficientes $a$, $b$, y $c$

#### **Paso 2: Verificar el tipo de optimización**
- **Si $a > 0$:** La parábola abre hacia arriba → **MÍNIMO**
- **Si $a < 0$:** La parábola abre hacia abajo → **MÁXIMO**

#### **Paso 3: Calcular el punto óptimo (vértice)**
- Coordenada x: $x_v = -\frac{b}{2a}$
- Coordenada y: $y_v = f(x_v)$

#### **Paso 4: Interpretar el resultado**
- Explicar qué significa el valor óptimo en el contexto del problema
- Indicar las unidades correspondientes

#### **Paso 5: Verificar la respuesta**
- Comprobar que el resultado tenga sentido práctico
- Evaluar puntos cercanos para confirmar que es el óptimo

### 🌱 **Ejemplo aplicado: Optimización del riego**

**Problema:** Optimizar la cantidad de agua para maximizar la producción.

**Función:** $P(x) = -0.3x^2 + 3x + 5$

**Solución siguiendo los pasos:**

1. **Identificar:** $a = -0.3$, $b = 3$, $c = 5$
2. **Verificar:** $a = -0.3 < 0$ → **MÁXIMO**
3. **Calcular:** $x_v = -\frac{3}{2(-0.3)} = 5$ litros
   $P(5) = 12.5$ kg
4. **Interpretar:** 5 litros de agua diarios maximizan la producción en 12.5 kg
5. **Verificar:** 
   - $P(4) = 11.2$ kg < 12.5 kg ✓
   - $P(6) = 11$ kg < 12.5 kg ✓

**Conclusión:** El punto óptimo es correcto.

---

# 📝 Notas personales

*Escribe aquí tus notas, dudas o ejercicios adicionales...*
