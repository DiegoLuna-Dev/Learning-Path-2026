# 📓 MATRICES INVERSAS

*Fecha:* 13 de mayo de 2026  
*Área:* Álgebra  
*Estado:* 🟡 En repaso 

---

## 🎯 Objetivos de Aprendizaje
- [ ] [RESOLVER MI PRIMER EJERCICIO SIN AYUDA]
- [ ] [Dominar el cálculo de determinantes 2x2]

## 📝 Conceptos Clave
> *Definición rápida:* [Una matriz inversa es aquella que, multiplicada
> por la matriz original, produce la matriz identidad.]

### 1. Resolucion de la matriz
*   *Punto importante 1:* Buscar primero la determinante, si es 0 nono hay matris inversa
*   *Punto importante 2:* $$A^{-1} = \frac{1}{|A|} \cdot (Adj(A))^T$$

  # 🛠️ Ejercicio de Práctica
*   *Problema:* "Busacar la matriz inversa"
*   *Dificultad percibida:* Baja

Paso a Paso del Ejercicio

### 1. Buscar el Determinante $|A|$
Dada la matriz:

$$A = \begin{pmatrix} 
2 & -2 & 2 
\\ 2 & 1 & 0 
\\ 3 & -2 & 2 \end{pmatrix}$$

*Cálculo (Regla de Sarrus):*
$|A| = (4 + 0 - 8) - (6 + 0 - 8)$
$|A| = -4 - (-2)$
$|A| = -4 + 2 = -2$

> *Nota:* Como $|A| = -2 \neq 0$, la matriz tiene inversa.

---

### 2. Buscar la Matriz Transpuesta $A^t$
Intercambiamos filas por columnas:

$$A^t = \begin{pmatrix} 2 & 2 & 3 \\ -2 & 1 & -2 \\ 2 & 0 & 2 \end{pmatrix}$$

---

### 3. Hallar la Matriz Adjunta de la Transpuesta $Adj(A^t)$
Aplicamos la matriz de signos y calculamos los menores:

* *Posición (1,1):*
*  $+\begin{vmatrix} 1 & -2 \\ 0 & 2 \end{vmatrix} = 2 - 0 = 2$
* 
* *Posición (1,2):*
* $-\begin{vmatrix} -2 & -2 \\ 2 & 2 \end{vmatrix} = -(-4 + 4) = 0$
* 
* *Posición (1,3):*
* $+\begin{vmatrix} -2 & 1 \\ 2 & 0 \end{vmatrix} = 0 - 2 = -2$
* 
* *Posición (2,1):*
*  $-\begin{vmatrix} 2 & 3 \\ 0 & 2 \end{vmatrix} = -(4 - 0) = -4$
* 
* *Posición (2,2):*
* 
* $+\begin{vmatrix} 2 & 3 \\ 2 & 2 \end{vmatrix} = 4 - 6 = -2$
* *Posición (2,3):*
*  $-\begin{vmatrix} 2 & 2 \\ 2 & 0 \end{vmatrix} = -(0 - 4) = 4$
* *Posición (3,1):*
* $+\begin{vmatrix} 2 & 3 \\ 1 & -2 \end{vmatrix} = -4 - 3 = -7$
* *Posición (3,2):*
* $-\begin{vmatrix} 2 & 3 \\ -2 & -2 \end{vmatrix} = -(-4 + 6) = -2$
* *Posición (3,3):*
* $+\begin{vmatrix} 2 & 2 \\ -2 & 1 \end{vmatrix} = 2 + 4 = 6$

*Matriz Resultante $Adj(A^t)$:*
$$Adj(A^t) = \begin{pmatrix} 2 & 0 & -2 \\ -4 & -2 & 4 \\ -7 & -2 & 6 \end{pmatrix}$$

---

### 4. Resolver la Fórmula Final
Dividimos cada término por el determinante $|A| = -2$:

$$A^{-1} = \frac{1}{-2} \begin{pmatrix} 2 & 0 & -2 \\ -4 & -2 & 4 \\ -7 & -2 & 6 \end{pmatrix}$$

*Resultado Final:*

 $A^{-1} = \begin{pmatrix} -1 & 0 & 1 \\ 2 & 1 & -2 \\ 7/2 & 1 & -3 \end{pmatrix}$
---

## 🧠 Reflexión de Aethel
"[Escribe aquí tu frase filosófica del día sobre este tema]"
