# 🧮 Álgebra superior

`🔵 Materia: Álgebra superior` &nbsp;·&nbsp; `🔵 Bimestre: 3/18` &nbsp;·&nbsp; `🟢 Modalidad: Actividades colaborativas`

> Documentación de mi avance en la materia: resumen temático por semana (`README.md`), definiciones (`glosario.md`), bitácora de trabajo (`notas.md`) y reglas de entrega (`formato_entrega.md`). Forma parte de mi carrera en [licenciatura-ids](https://github.com/Nerfe5/licenciatura-ids).

---

## 🎯 Objetivo general

*(Por completar con la introducción de la asignatura.)*

## 🗓️ Calendario (bimestre 3)

| Semana | Inicia | Unidad |
|---|---|---|
| 1 | 4 de enero de 2027 | 1. Números reales |
| 2 | 11 de enero de 2027 | 2. Números complejos |
| 3 | 18 de enero de 2027 | 3. Expresiones algebraicas |
| 4 | 25 de enero de 2027 | 4. Ecuaciones |
| 5 | 1 de febrero de 2027 | 4. Ecuaciones (continuación) |
| 6 | 8 de febrero de 2027 | 5. Desigualdades |
| 7 | 15 de febrero de 2027 | 5. Desigualdades (continuación) |

## 📚 Temario

1. **Números reales**
2. **Números complejos**
3. **Expresiones algebraicas**
4. **Ecuaciones**
5. **Desigualdades**

*(Los subtemas de cada unidad se agregan conforme avance el curso.)*

---

## 🧭 Semana 1 — Números reales (Unidad 1)

> Resumen elaborado a partir de la lectura de Stanecka (2023, pp. 5-23), el solucionario de números reales, el documento de preguntas frecuentes de la semana y la consigna de la Tarea 1.

### 🔢 Los conjuntos numéricos

Cada conjunto nace para resolver una operación que el anterior no podía:

| Conjunto | Símbolo | Qué agrega | Ejemplos |
|---|---|---|---|
| Naturales | ℕ | Contar | 1, 7, 25 |
| Enteros | ℤ | Restar siempre: el cero y los negativos | −4, 0, 12 |
| Racionales | ℚ | Dividir: todo cociente a/b de enteros con b ≠ 0 | 3/4, −0.5, 0.333… |
| Irracionales | 𝕀 | Decimales infinitos no periódicos, que no son fracción | π, √2, e |
| Reales | ℝ | La unión de racionales e irracionales: toda la recta numérica | −7, 0.25, √3 |

- La relación es de inclusión: **ℕ ⊂ ℤ ⊂ ℚ ⊂ ℝ**, y **ℝ = ℚ ∪ 𝕀**. Todo natural es también entero, racional y real.
- Un decimal finito (6.3) o periódico (0.333…) es racional porque se puede escribir como fracción (63/10, 1/3).
- Una raíz no siempre es irracional: **√4 = 2** es entero, pero **√5** sí es irracional.

### ⚙️ Propiedades de los números reales

| Propiedad | Suma | Multiplicación |
|---|---|---|
| Conmutativa | a + b = b + a | a · b = b · a |
| Asociativa | a + (b + c) = (a + b) + c | a · (b · c) = (a · b) · c |
| Elemento neutro | a + 0 = a | a · 1 = a |
| Inverso | a + (−a) = 0 | a · (1/a) = 1, con a ≠ 0 |
| Distributiva | a(b + c) = ab + ac | |

### ➕ Operaciones

- **Ley de los signos:** (+)(+) = +, (−)(−) = +, (+)(−) = −, (−)(+) = −.
- **Jerarquía:** primero paréntesis, corchetes y llaves (de adentro hacia afuera), luego potencias y raíces, después multiplicaciones y divisiones, y al final sumas y restas.
- **Fracciones:**
  - Suma y resta: a/b ± c/d = (ad ± bc)/bd, o con el mínimo común múltiplo de los denominadores.
  - Multiplicación: (a/b)(c/d) = ac/bd.
  - División: (a/b) ÷ (c/d) = ad/bc (en cruz).
  - Un número mixto se convierte en fracción: 3 1/9 = (3·9 + 1)/9 = 28/9.
- **Leyes de los exponentes:**
  - aᵐ · aⁿ = aᵐ⁺ⁿ
  - aᵐ / aⁿ = aᵐ⁻ⁿ
  - (a/b)ᵐ = aᵐ/bᵐ
  - a⁰ = 1, con a ≠ 0
  - a⁻ⁿ = 1/aⁿ
- **Leyes de los radicales:** ⁿ√(ab) = ⁿ√a · ⁿ√b y √(a/b) = √a/√b. Para simplificar, se busca un cuadrado perfecto: √18 = √(9·2) = 3√2.
- **Racionalización:** se multiplica numerador y denominador por la raíz del denominador para quitarla de ahí.

### 📏 Orden, valor absoluto y recta numérica

- En la recta, un número es mayor que todos los que quedan a su izquierda. Entre negativos, el que tiene mayor valor absoluto es el menor: −5 < −18/7.
- El **valor absoluto** |a| es la distancia de a al cero, y nunca es negativo: |−5| = 5.
- Para ordenar números de distinto tipo, conviene pasarlos a decimal: −18/7 ≈ −2.57, 3/5 = 0.6, √5 ≈ 2.24, 3π ≈ 9.42.

### 🛤️ Ruta hacia el éxito profesional (Clase 1)

| Pregunta | Mi respuesta |
|---|---|
| ¿De qué manera las operaciones con los números reales facilitan la resolución de problemas que tienen constantes enteras, racionales e irracionales? | Como todos esos números viven en un mismo conjunto con las mismas propiedades, un problema que mezcla enteros, fracciones y raíces se resuelve con las mismas reglas: jerarquía de operaciones, ley de los signos y leyes de exponentes y radicales. Eso permite trabajar con valores exactos (3√2, 5/56) y redondear solo al final, cuando se necesita una medida práctica. |

### ✅ Tarea 1: Números reales

**Qué pide la consigna:** resolver 10 ejercicios paso a paso, con el editor de ecuaciones de Word o con fotos legibles, sobre el mismo formato de la actividad. Se califica la presentación (10 %) y cada ejercicio (5 % el 1 y el 2; 10 % del 3 al 10).

| Ejercicio | Tema | Resultado |
|---|---|---|
| 1 | Clasificación de los números reales | Diagrama completo con tres ejemplos por conjunto, más una nota sobre la inclusión ℕ ⊂ ℤ ⊂ ℚ ⊂ ℝ |
| 2 | Propiedades | Tabla de 8 propiedades completa |
| 3 | Suma y resta de enteros | a) Problema del ascensor: piso 8 · b) 44 · c) −5 |
| 4 | Multiplicación de enteros | a) −369, también por propiedad distributiva · b) 13 |
| 5 | Suma y resta de fracciones | a) 538/63 = 8 34/63 · b) Sobró 5/56 del pastel |
| 6 | Multiplicación y división de fracciones | a) 1/21 · b) 2 |
| 7 | Leyes de los exponentes | a) (1/6)⁵ = 1/7776 · b) 5³ = 125 |
| 8 | Leyes de los radicales | a) √18 = 3√2 · b) 2√2 |
| 9 | Clasificación de números | −5 entero negativo; 2 y √4 enteros positivos; 3π y √5 irracionales; todos son reales y, salvo esos dos, racionales |
| 10 | Recta numérica | −5 < −18/7 < −1/4 < 0.3782 < 3/5 < 2 = √4 < √5 < 6.3 < 3π |

- **Procedimientos:** cada resultado va acompañado de su procedimiento paso a paso con el editor de ecuaciones, y cada paso dice qué regla se aplica (ley de los signos, propiedad distributiva, ley de exponentes o de radicales). Verifiqué todos los resultados con cálculo exacto en fracciones.
- **Trampas que encontré:** √4 no es irracional porque vale 2; y "3 veces 3/4" es una multiplicación (9/4), no un número mixto (3 3/4 = 15/4).
- **Detalles del material:**
  - En el diagrama del ejercicio 1, naturales y enteros aparecen como círculos separados, aunque ℕ ⊂ ℤ.
  - En las preguntas frecuentes, el problema de la pintura arrastra un redondeo (6.02 litros); el valor exacto es 6 litros, porque 10 ÷ (10/6) = 6.

### 💬 Foro de presentación (estación de inicio)

En el video de bienvenida, el profesor presenta el álgebra como un lenguaje universal de las ciencias y como una forma de pensar: encontrar patrones, modelar fenómenos y predecir, no solo resolver operaciones. Como ejemplo usa el cálculo de la dosis de un fármaco, que debe ser eficaz sin llegar a ser tóxica.

| Pregunta | Mi respuesta |
|---|---|
| Preséntate: nombre, país y carrera | México, Ingeniería en Desarrollo de Software, tercer bimestre (después de Introducción a la Programación en C). |
| ¿De qué manera el álgebra superior te ayudará a ser un profesionista competente? | Programar es traducir un problema real a un modelo que la computadora pueda resolver, y ese modelo casi siempre es algebraico. En C ya lo vi: 8/10 da 0 si ambos son enteros, así que entender los conjuntos numéricos permite escribir programas que calculen bien, no solo que compilen. Un algoritmo es justo eso: encontrar patrones, generalizar con variables y modelar. Y cuando un programa hace cálculos con consecuencias reales, como una dosis, la precisión deja de ser un detalle. |

### 🏅 Puntos extra 1 (activación de la materia)

Cuestionario autocalificable de 5 preguntas sobre operaciones con fracciones: suma, producto por un entero, resta, división y producto de potencias. Lo resolví antes de iniciar el curso, como actividad de activación de la materia, y obtuve **10/10**.

### 📚 Recursos de la semana

- **Lectura:** Stanecka (2023), *Introducción a la matemática*, pp. 5-23 (naturales, enteros, racionales, irracionales, orden, valor absoluto, potenciación, radicación y racionalización).
- **Ejercicios:** *Números reales. Solucionario* (IES Sant Vicent Ferrer, s. f.).
- **Preguntas frecuentes** de la semana, con problemas resueltos por los profesores.
- **Videos** sobre números enteros, racionales e irracionales y un **podcast** generado con IA (episodio 1, "De la recta numérica al álgebra").
- **Ejercicios de repaso** autocalificables: 6/6.

### 🔑 Palabras clave de la semana

`Números reales` · `Racionales` · `Irracionales` · `Ley de los signos` · `Fracciones` · `Leyes de los exponentes` · `Radicales` · `Recta numérica` · `Valor absoluto`

---

## 📝 Seguimiento de entregas (modalidad colaborativa)

- [x] Puntos extra 1 (activación de la materia): 10/10, 22 de diciembre de 2026
- [x] Foro de presentación (estación de inicio): participación publicada el 30 de diciembre de 2026
- [x] Semana 1 — Tarea 1 (números reales, 10 ejercicios): entregada el 22 de diciembre de 2026
- [ ] Semana 2 — Tarea con el Asesor académico virtual
- [ ] Semana 3 — Tarea 3
- [ ] Semana 4 — Tarea con el Asesor académico virtual
- [ ] Semana 5 — Tarea 5
- [ ] Semana 6 — Tarea 6
- [ ] Semana 7 — Tarea colaborativa integradora

---

## 📚 Fuentes del material de la semana

### Semana 1

- IES Sant Vicent Ferrer. (s. f.). *Números reales. Solucionario*.
- Stanecka, N. (Comp.). (2023). *Introducción a la matemática* (Ciclo de nivelación). Editorial Económicas.
