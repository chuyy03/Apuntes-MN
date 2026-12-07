# 📐 Apuntes de Métodos Numéricos
**Referencia principal:** *Métodos Numéricos para Ingenieros* (7.ª ed.) — Steven C. Chapra & Raymond P. Canale.

Este repositorio contiene apuntes teóricos, fórmulas fundamentales y esquemas de algoritmos correspondientes al temario de la asignatura **Métodos Numéricos**[span_0](start_span)[span_0](end_span).

---

## 📑 Índice de Contenidos
1. [Tipos de Error](#1-tipos-de-error)
2. [Raíces de Ecuaciones](#2-raíces-de-ecuaciones)
3. [Sistemas de Ecuaciones Lineales](#3-sistemas-de-ecuaciones-lineales)
4. [Interpolación y Ajuste de Curvas](#4-interpolación-y-ajuste-de-curvas)
5. [Derivación e Integración Numérica](#5-derivación-e-integración-numérica)
6. [Área de Aplicación (Ingeniería)](#6-área-de-aplicación-ingeniería)

---

## 1. Tipos de Error
*(Chapra, Parte 1 - Capítulos 3 y 4)*

En los métodos numéricos se trabaja con aproximaciones; por lo tanto, es indispensable cuantificar qué tan cerca está un resultado del valor real.

* **Error verdadero ($E_t$):** Diferencia entre el valor verdadero y el valor aproximado.
  $$E_t = \text{Valor verdadero} - \text{Valor aproximado}$$
* **Error relativo porcentual verdadero ($\varepsilon_t$):** Normaliza el error respecto al valor real.
  $$\varepsilon_t = \left| \frac{\text{Error verdadero}}{\text{Valor verdadero}} \right| \times 100\%$$
* **Error relativo porcentual aproximado ($\varepsilon_a$):** Se utiliza en métodos iterativos cuando no se conoce el valor verdadero.
  $$\varepsilon_a = \left| \frac{\text{Aproximación actual} - \text{Aproximación anterior}}{\text{Aproximación actual}} \right| \times 100\%$$
* **Criterio de paro ($\varepsilon_s$):** Tolerancia prefijada basada en $n$ cifras significativas (Criterio de Scarborough):
  $$\varepsilon_s = (0.5 \times 10^{2-n})\%$$
* **Fuentes principales de error:**
  * **Error de redondeo:** Producido por el límite de cifras significativas que puede almacenar una computadora.
  * **Error de truncamiento:** Resulta de usar una aproximación en lugar de un procedimiento matemático exacto (ej. truncar una Serie de Taylor).

---

## 2. Raíces de Ecuaciones
*(Chapra, Parte 2 - Capítulos 5 y 6)*

Buscan determinar el valor de $x$ que satisface $f(x) = 0$.

### A. Métodos Cerrados (de intervalo)
Requieren dos valores iniciales $x_l$ y $x_u$ que encierren la raíz, cumpliendo el Teorema de Bolzano: $f(x_l) \cdot f(x_u) < 0$. Siempre convergen, aunque pueden ser lentos.

1. **Método de Bisección:** Divide el intervalo repetidamente a la mitad.
   $$x_r = \frac{x_l + x_u}{2}$$
2. **Método de Falsa Posición (Regla Falsa):** Une $f(x_l)$ y $f(x_u)$ mediante una línea recta; la intersección con el eje $x$ estima la raíz.
   $$x_r = x_u - \frac{f(x_u)(x_l - x_u)}{f(x_l) - f(x_u)}$$

### B. Métodos Abiertos
Requieren uno o dos valores iniciales que no necesariamente encierran la raíz. Convergen muy rápido, pero pueden diverger.

3. **Método de Newton-Raphson:** Utiliza la recta tangente en el punto $x_i$ para proyectar la siguiente raíz. Requiere conocer la primera derivada $f'(x)$.
   $$x_{i+1} = x_i - \frac{f(x_i)}{f'(x_i)}$$
4. **Método de la Secante:** Aproxima la derivada mediante una diferencia dividida finita hacia atrás (útil cuando derivar analíticamente es complejo).
   $$x_{i+1} = x_i - \frac{f(x_i)(x_{i-1} - x_i)}{f(x_{i-1}) - f(x_i)}$$

---

## 3. Sistemas de Ecuaciones Lineales
*(Chapra, Parte 3 - Capítulos 9 y 11)*

Resuelven sistemas de la forma $[A]\{X\} = \{B\}$.

### A. Métodos Directos (Exactos en aritmética infinita)
1. **Eliminación Gaussiana:** Consta de dos fases: *eliminación hacia adelante* para llevar la matriz aumentada $[A|B]$ a una forma triangular superior, y *sustitución hacia atrás* para hallar las incógnitas. (Se recomienda pivoteo parcial para evitar divisiones entre cero y reducir errores de redondeo).
2. **Método de Gauss-Jordan:** Extiende la eliminación eliminando las incógnitas tanto arriba como abajo de la diagonal principal, transformando la matriz $A$ en la matriz identidad $[I]$ para obtener el vector solución directamente.

### B. Métodos Iterativos
Ideales para sistemas grandes y dispersos. Requieren que la matriz sea **diagonalmente dominante** ($|a_{ii}| > \sum_{j \neq i} |a_{ij}|$) para garantizar la convergencia.

3. **Método de Jacobi:** Despeja cada variable $x_i$ de la ecuación $i$-ésima y calcula todas las nuevas aproximaciones usando únicamente los valores de la iteración anterior ($k$).
   $$x_i^{(k+1)} = \frac{b_i - \sum_{j \neq i} a_{ij} x_j^{(k)}}{a_{ii}}$$
4. **Método de Gauss-Seidel:** Mejora al método de Jacobi utilizando los valores recién calculados de forma inmediata dentro de la misma iteración ($k+1$), acelerando la convergencia.

---

## 4. Interpolación y Ajuste de Curvas
*(Chapra, Parte 5 - Capítulos 17 y 18)*

Permiten estimar valores intermedios entre datos discretos $(x_0, y_0), (x_1, y_1), \dots, (x_n, y_n)$.

* **Ajuste de Curvas (Regresión por Mínimos Cuadrados):** Se utiliza cuando los datos presentan ruido o error experimental significativo. Busca una función que siga la tendencia general minimizando la suma de los cuadrados de los residuos ($S_r = \sum e_i^2$).
  * *Regresión lineal:* $y = a_0 + a_1x$
  * *Regresión polinomial:* $y = a_0 + a_1x + a_2x^2 + \dots + a_mx^m$
* **Interpolación:** Se utiliza cuando los datos son muy precisos y se requiere que la curva pase exactamente por todos los puntos.
  * **Interpolación Polinomial de Newton (Diferencias Divididas):** Permite agregar términos de grado superior fácilmente sin recalcular los coeficientes anteriores.
  * **Interpolación de Lagrange:** Reformula el polinomio de Newton evitando el cálculo de diferencias divididas mediante sumas ponderadas.
  * **Trazadores Cúbicos (Splines):** Ajusta polinomios de tercer grado por tramos entre cada par de puntos adyacentes, evitando las oscilaciones bruscas (fenómeno de Runge) de los polinomios de grado alto.

---

## 5. Derivación e Integración Numérica
*(Chapra, Parte 6 - Capítulos 21 y 23)*

### A. Integración Numérica (Fórmulas de Newton-Cotes)
Aproximan la integral definida $I = \int_a^b f(x)\,dx$ sustituyendo $f(x)$ por polinomios interpolantes.

* **Regla del Trapecio (Compuesta):** Aproxima el área bajo la curva mediante $n$ segmentos lineales de ancho $h = \frac{b-a}{n}$.
  $$I \approx \frac{h}{2} \left[ f(x_0) + 2\sum_{i=1}^{n-1} f(x_i) + f(x_n) \right]$$
* **Regla de Simpson 1/3 (Compuesta):** Usa parábolas (polinomios de 2.º grado). Requiere un número **par** de segmentos ($n$).
  $$I \approx \frac{h}{3} \left[ f(x_0) + 4\sum_{i=1,3,5}^{n-1} f(x_i) + 2\sum_{j=2,4,6}^{n-2} f(x_j) + f(x_n) \right]$$
* **Regla de Simpson 3/8:** Usa polinomios cúbicos (3.º grado) sobre 3 segmentos ($h = \frac{b-a}{3}$).
  $$I \approx \frac{3h}{8} \left[ f(x_0) + 3f(x_1) + 3f(x_2) + f(x_3) \right]$$

### B. Derivación Numérica
Estima derivadas a partir de diferencias finitas divididas derivadas de la Serie de Taylor:
* **Diferencia hacia adelante:** $f'(x_i) \approx \frac{f(x_{i+1}) - f(x_i)}{h}$
* **Diferencia hacia atrás:** $f'(x_i) \approx \frac{f(x_i) - f(x_{i-1})}{h}$
* **Diferencia centrada (mayor precisión, orden $O(h^2)$):** $f'(x_i) \approx \frac{f(x_{i+1}) - f(x_{i-1})}{2h}$

---

## 6. Área de Aplicación (Ingeniería)
*(Enfoque en Ingeniería en Sistemas Automotrices)*

Los métodos anteriores tienen aplicación directa en el modelado, simulación y control de sistemas vehiculares:

| Tema | Aplicación en Ingeniería Automotriz |
| :--- | :--- |
| **Tipos de Error** | Calibración de sensores (MAP, MAF, temperatura) y cuantificación de incertidumbre en adquisición de datos (ADC de microcontroladores). |
| **Raíces de Ecuaciones** | Estimación del Estado de Carga (**SoC**) en baterías de vehículos eléctricos (BMS) y cálculo de velocidad terminal considerando resistencia aerodinámica. |
| **Sistemas Lineales** | Análisis estructural de chasis por elemento finito (FEM), equilibrio de fuerzas en sistemas de suspensión y balances de flujo en redes de enfriamiento. |
| **Interpolación y Ajuste** | Construcción de mapas de inyección y encendido (tablas *look-up* de la ECU) y caracterización de curvas de torque/potencia en dinamómetro. |
| **Derivación e Integración** | Cálculo de trabajo neto en ciclos termodinámicos (Otto/Diésel) mediante diagramas $P\text{-}V$, y obtención de velocidad/desplazamiento a partir de acelerómetros. |

---

## 🛠️ Cómo crear este repositorio desde tu terminal

Si quieres inicializar el proyecto localmente y subirlo a GitHub usando Git:

```bash
# 1. Crear carpeta y entrar en ella
mkdir metodos-numericos-chapra
cd metodos-numericos-chapra

# 2. Inicializar repositorio
git init

# 3. Crear el archivo README.md y pegar el contenido
touch README.md

# 4. Hacer el primer commit y subir a GitHub
git add README.md
git commit -m "Docs: Agrega apuntes completos basados en Chapra"
git branch -M main
git remote add origin [https://github.com/TU_USUARIO/metodos-numericos-chapra.git](https://github.com/TU_USUARIO/metodos-numericos-chapra.git)
git push -u origin main
# Apuntes-MN
