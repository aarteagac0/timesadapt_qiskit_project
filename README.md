# Replicación y Extensión de TIMES-ADAPT en Qiskit

Implementación computacional, replicación de resultados y análisis de ruido NISQ del algoritmo variacional de evolución temporal en subespacios de baja energía **TIMES-ADAPT** (*Sambasivam et al., arXiv:2603.02305, 2026*), aplicado al modelo antiferromagnético de Heisenberg XXZ ($J_z = 1.5$).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aarteagac0/timesadapt_qiskit_project/blob/main/QC_Proyecto_Times_Adapt.ipynb)

---

## Estructura del repositorio

* `QC_Proyecto_Times_Adapt.ipynb`: Cuaderno principal autocontenido que ejecuta de principio a fin las cuatro etapas del proyecto con semilla fija (`SEED = 42`):
  1. **Parte 1 — Espectro y dinámica exacta ($N_s = 6$):** Diagonalización de $H_{\text{XXZ}}(1.5)$ y validación inicial de la Figura 3(c).
  2. **Parte 2 — Implementación mínima en Qiskit Aer ($N_s = 4, m = 4$):** Entrenamiento variacional **TEPID-ADAPT** con pool QEB, diagrama del circuito unitario $V_A(\vec{\theta}^*)$, histograma de conteos ($5000$ disparos) y fidelidad temporal.
  3. **Parte 3 — Replicación completa ($N_s = 6$):** Reproducción de los cuatro paneles de la **Figura 3 (`3a`–`3d`)**, escalamiento de circuitos cuánticos en `AerSimulator` ($m = 6$, $N_a = 3$), conteo de compuertas `CNOT` frente a cotas teóricas y tabla comparativa con el artículo.
  4. **Parte 4 — Base computacional y aporte propio:** Dinámica desde estados de la base computacional ($\vert{}0010\rangle$ y $\vert{}000100\rangle$), análisis de **fidelidad frente a profundidad** (`CNOT`) contra Trotterización de primer orden y simulación por matriz de densidad bajo ruido depolarizante NISQ ($p_{\text{cx}} \in [0, 0.02]$).
* `requirements.txt`: Dependencias de Python necesarias para ejecución en entorno local.

---

## Cómo ejecutar el proyecto desde cero

### Opción 1: Google Colab (recomendada, sin instalación local)
1. Haz clic en el botón **Open in Colab** al inicio de este documento.
2. En el menú superior selecciona **Entorno de ejecución → Ejecutar todo**.
3. La primera celda instala automáticamente las dependencias (`qiskit`, `qiskit-aer`, `scipy`, `matplotlib`, `pylatexenc`) y ejecuta todas las secciones en menos de 1 minuto.

### Opción 2: Ejecución local (Jupyter Lab / VS Code)
1. Clona el repositorio e instala las dependencias en un entorno virtual de Python ($\ge 3.10$):
   ```bash
   git clone [https://github.com/aarteagac0/timesadapt_qiskit_project.git](https://github.com/aarteagac0/timesadapt_qiskit_project.git)
   cd timesadapt_qiskit_project
   pip install -r requirements.txt
   ```
2. Abre `QC_Proyecto_Times_Adapt.ipynb` y selecciona **Run All Cells** (*Ejecutar todo*).

---

## Reproducibilidad y resultados principales

Todas las simulaciones estocásticas, transpilaciones y muestreos en `AerSimulator` emplean una semilla global fija (`SEED = 42`).

| Régimen ($H_{\text{XXZ}}, J_z = 1.5$) | Método | Compuertas `CNOT` | Fidelidad $F(t=10)$ |
| :--- | :--- | :---: | :---: |
| **Ideal** ($N_s = 6$, base computacional $\|000100\rangle$) | TIMES-ADAPT-I | `34` | `1.000000` |
| **Ideal** ($N_s = 6$, base computacional $\|000100\rangle$) | TIMES-ADAPT-II | `450` | `1.000000` |
| **Ideal** ($N_s = 6$, base computacional $\|000100\rangle$) | Trotter orden 1 ($N_t = 60$) | `900` | `0.999748` |
| **Ruido NISQ** ($N_s = 4$, $p_{\text{cx}} = 0.005$, $\|0010\rangle$) | TIMES-ADAPT-I | `14` | `0.9333` |
| **Ruido NISQ** ($N_s = 4$, $p_{\text{cx}} = 0.005$, $\|0010\rangle$) | TIMES-ADAPT-II | `87` | `0.6683` |
| **Ruido NISQ** ($N_s = 4$, $p_{\text{cx}} = 0.005$, $\|0010\rangle$) | Óptimo Trotter ($N_t = 8$) | `72` | `0.7279` |

---

## Referencia del artículo original
* B. Sambasivam, K. Sherbert, K. Shirali, N. J. Mayhall, S. E. Economou, *TIMES-ADAPT: Variational Quantum Time Evolution in Low-Energy Subspaces with Fixed-Depth Circuits*, `arXiv:2603.02305` (2026).
