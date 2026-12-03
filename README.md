# Simulador Hidráulico de Arena — Vaca Muerta

Simulador interactivo para el análisis técnico y operativo del transporte hidráulico de arena en pulpa (slurry) para operaciones de fractura hidráulica en Vaca Muerta, con interfaz web de tema claro (`index.html`) y motor de cálculo en Python (`backend.py`).

**Autor:** Maximiliano Esteban Maidana

---

## Características principales

* **Arquitectura Backend ↔ Frontend:** Motor de simulación en FastAPI (`/api/simular`) consumido desde la interfaz web con cálculo local de respaldo cuando se abre directamente en el navegador.
* **Modelado de pulpa y densidad real:** Diferencia entre densidad real del grano ($\rho_s$), densidad aparente para acopios/bateas ($\rho_{\text{ap}}$), densidad de pulpa ($\rho_{\text{pulpa}}$) y concentración másica (`% m/m`).
* **Dimensionamiento de tolvas y pulmones:** Cálculo de capacidad útil en toneladas (`t`) y metros cúbicos (`m³`), minutos de autonomía real según nivel de carga y niveles visuales en **Tolva Ruta**, **Tolva Media** y **Tolva Pozo**[cite: 3].
* **Comparador de diámetros y barrido de demanda:** Evaluación de diámetros de envío (`150, 200, 250, 300 y 350 mm`), selección automática recomendada y barrido por rango de demanda mínima a máxima (`t/h`)[cite: 3].
* **Física hidráulica y transitorios:** Cálculo de fricción lineal ($\Delta P_{\text{fricción}}$), pérdidas por accesorios/válvulas/curvas ($\Delta P_{\text{accesorios}}$), carga estática por cotas (`msnm`), **NPSH disponible** y estimación de golpe de ariete por cierre de válvulas o parada de bombas[cite: 3].
* **Circuito de retorno y perfil solar horario:** Dimensionamiento de retorno (`P-R1`), balance de agua recuperada/reposición y curva de radiación solar según hora del día (`0–24 h`) con aporte a red y respaldo[cite: 3].
* **Impacto logístico y alarmas operativas:** Estimación de bateas evitadas por día, kilómetros recorridos menos, $\text{CO}_2$ evitado, abrasión/vida útil de curvas y sirena de alerta en estado crítico[cite: 3].

---

## Estructura del proyecto

```text
.
├── backend.py    # API FastAPI y modelo hidráulico / energético / de tolvas
└── index.html    # Interfaz esquemática interactiva en tema claro (SVG + JS)
