# Numerical Integration Methods: Theory & Implementation

This repository provides a comprehensive visual and practical guide to fundamental **Numerical Integration** techniques. It includes an animated/illustrated presentation explaining the mathematical derivations and error analysis, alongside a Python implementation demonstrating these methods on special mathematical functions and standard integrals.

---

## 📂 Repository Contents

* **`Final.pptx`**: A visual, step-by-step presentation covering the geometric intuition, mathematical derivations, and error bounds of key numerical integration rules.
* **`Numerical_Integration.ipynb`** *(Update with your exact `.ipynb` filename)*: A Jupyter Notebook implementing these algorithms in Python from scratch using `NumPy`, comparing their accuracy against exact analytical values.

---

## 📖 Theoretical Overview (Presentation Highlights)

The presentation (`Final.pptx`) breaks down the core concepts of approximating definite integrals $I = \int_a^b f(t)\,dt$ into four main sections:

1. **Composite Trapezoidal Rule**
   * Geometric intuition: Approximating the area under the curve using $n$ trapezoids of width $h = \frac{b-a}{n}$.
   * Formula derivation: $\text{Area} \approx \frac{h}{2} \left(y_0 + 2y_1 + 2y_2 + \dots + 2y_{n-1} + y_n\right)$.

2. **Trapezoidal Rule Error Analysis**
   * Step-by-step derivation using Taylor series expansion to explain where the $-\frac{1}{12}$ coefficient comes from.
   * Global error formula: $\text{Error} = -\frac{b-a}{12} h^2 f''(\xi)$ for some $\xi \in (a, b)$.

3. **Recursive Trapezoidal Method**
   * Optimizing computation by doubling the number of slices ($2^n$) while reusing previous function evaluations.
   * Evaluating only the new midpoints at odd multiples of $h$: $(2k-1)h$.
   * General recurrence relation: 
     $$R(n,0) = \frac{1}{2}R(n-1,0) + h \sum_{k=1}^{2^{n-1}} f\left(a + (2k-1)h\right)$$

4. **Simpson's 1/3 Rule**
   * Fitting quadratic polynomials (parabolas) across pairs of subintervals (requires an even number of intervals $n$).
   * Formula derivation: $\text{Area} \approx \frac{h}{3} \left(y_0 + 4y_1 + 2y_2 + 4y_3 + \dots + 4y_{n-1} + y_n\right)$.

---

## 💻 Code Implementation (Jupyter Notebook)

The Python notebook applies these numerical methods to approximate complex integrals and compares the results with exact values from Python's `math` and `scipy.special` libraries:

* **Gamma Function $\Gamma(z) = \int_0^\infty t^{z-1} e^{-t}\,dt$**
  * Implemented using both **Trapezoidal** (`gamma_trapezoidal`) and **Simpson's 1/3** (`gamma_simpson`) rules.
  * Includes singularity handling near $t = 0$ for $0 < z < 1$ using a small offset $\epsilon$.
* **Beta Function $B(x, y) = \int_0^1 t^{x-1}(1-t)^{y-1}\,dt$**
  * Implemented using both **Trapezoidal** (`beta_trapezoidal`) and **Simpson's 1/3** (`beta_simpson`) rules.
  * Handles boundary singularities when $x < 1$ or $y < 1$.
* **Adaptive Recursive Trapezoidal Integration**
  * Implemented via `recursive_trapezoid(f, a, b, tol)` which iteratively halves the step size $h$ until the difference $|R(n,0) - R(n-1,0)|$ meets a specified error tolerance (`tol`).

---

## 🚀 Getting Started

### Prerequisites

To run the Jupyter Notebook locally, ensure you have Python 3 installed along with the following libraries:

```bash
pip install numpy scipy jupyter
```

### Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/your-repository-name.git
   cd your-repository-name
   ```
2. Open the presentation `Final.pptx` to review the mathematical derivations.
3. Launch Jupyter Notebook to explore and run the code:
   ```bash
   jupyter notebook
   ```

---

## 📊 Sample Output

Running the `recursive_trapezoid` function on $\int_0^1 e^x\,dx$ with a tolerance of `0.01` produces the following convergence table:

```text
n   h        new points             R(n,0)       |R(n,0)-R(n-1,0)|    < tol?
----------------------------------------------------------------------------------
0   1        0, 1                   1.859141     -                    -
1   0.5      0.5                    1.753931     0.105210             no
2   0.25     0.25, 0.75             1.727222     0.026709             no
3   0.125    0.125, ..., 0.875      1.720519     0.006703             yes: stop
```