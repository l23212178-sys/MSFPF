
[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=l23212178-sys/MSFPF)

# Proyecto Final — Modelado y control del sistema musculoesquelético (Osteoporosis)

Repositorio académico de la asignatura **Modelado de Sistemas Fisiológicos (IBF-1020)**, correspondiente al programa de **Ingeniería Biomédica** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana.

El proyecto integra el modelado matemático, las analogías eléctricas de sistemas fisiológicos, el análisis de estabilidad, el diseño de controladores PID y la simulación computacional mediante MATLAB, Simulink y Python.

**Docente:** Dr. Paul Antonio Valle Trujillo  
**Correo:** paul.valle@tectijuana.edu.mx  
**Departamento:** Ingeniería Eléctrica y Electrónica  
**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana  
**Asignatura:** Modelado de Sistemas Fisiológicos  
**Programa:** Ingeniería Biomédica  

### Integrantes del equipo

| Estudiante | Número de control |
|---|---|
| Osmar Ediel Armenta Medina | 23212178 |
| Mariant Reyes Zamudio | 23212228 |
| Javier Vazquez Gomez | 23212242 |

**Repositorio de la asignatura:** https://github.com/DrPaulValle/MSF-IBF1020

**Sede:** Blvd. Alberto Limón Padilla s/n, Tijuana, C. P. 22454, B. C., México.

---

<a id="contenido"></a>
## Contenido

1. [Resumen](#resumen)
2. [Competencia y objetivos](#objetivos)
3. [Relación con el temario](#temario)
4. [Modelo fisiológico y BioRender](#biorender)
5. [Analogía eléctrica y parámetros](#analogia)
6. [Formulación matemática](#modelo)
7. [Análisis de error y estabilidad](#analisis)
8. [Señal de entrada](#senales)
9. [Implementación en MATLAB, Simulink y Simscape](#matlab)
10. [Control PID y lazo cerrado](#pid)
11. [Reproducción en Python](#python)
12. [Resultados y verificación cruzada](#resultados)
13. [Flujo de trabajo](#flujo)
14. [Estructura del repositorio](#estructura)
15. [Requisitos](#requisitos)
16. [Conclusiones](#conclusiones)
17. [Referencias](#referencias)
18. [Declaración del uso de LLM](#llm)

---

<a id="resumen"></a>
## Resumen

El presente proyecto tiene como propósito representar y analizar el comportamiento del sistema musculoesquelético, específicamente el proceso de mineralización ósea, mediante un circuito eléctrico RLC de segundo orden.

Se consideran dos condiciones fisiológicas: un individuo sano, denominado control, y un individuo con osteoporosis, denominado caso. Ambos sistemas conservan la misma topología eléctrica, modificando los valores de sus componentes para representar diferentes comportamientos dinámicos.

Se incorpora un controlador PID con retroalimentación negativa, cuya finalidad es aproximar la respuesta del caso a la respuesta del control sano. Las simulaciones se realizan mediante MATLAB, Simulink, Simscape Electrical y Python.

**Palabras clave:** sistema musculoesquelético; osteoporosis; mineralización ósea; circuito RLC; función de transferencia; controlador PID; MATLAB; Simulink; Simscape Electrical; Python; BioRender; simulación *in silico*.

[Volver al contenido](#contenido)

---

<a id="objetivos"></a>
## Competencia y objetivos

### Competencia a desarrollar

Aplicar los conocimientos de ingeniería de control, modelado matemático y electrónica analógica para representar, analizar y controlar el comportamiento de un sistema fisiológico en condiciones normales y patológicas.

### Objetivo general

Modelar el comportamiento del sistema musculoesquelético mediante un circuito eléctrico equivalente de segundo orden, comparando las respuestas de un individuo sano y un individuo con osteoporosis, e incorporando un controlador PID como representación matemática de una estrategia de tratamiento.

### Objetivos específicos

- Establecer una analogía entre el sistema musculoesquelético y un circuito eléctrico RLC.
- Identificar los parámetros correspondientes al control y al caso.
- Obtener las ecuaciones integro-diferenciales y funciones de transferencia del sistema.
- Analizar el error en estado estacionario y la estabilidad.
- Implementar el circuito equivalente mediante Simulink y Simscape Electrical.
- Sintonizar un controlador PID mediante PID Tuner.
- Comparar las respuestas obtenidas mediante MATLAB y Python.

[Volver al contenido](#contenido)

---

<a id="temario"></a>
## Relación con el temario

El proyecto integra los contenidos correspondientes a las tres unidades de la asignatura Modelado de Sistemas Fisiológicos.

| Unidad | Área | Contenidos aplicados |
|---|---|---|
| I | Sistemas de control retroalimentados | Respuesta temporal, análisis del error y estabilidad |
| II | Modelado matemático | Analogía eléctrica, leyes de Kirchhoff y funciones de transferencia |
| III | Controladores | Controlador PID, retroalimentación negativa y sintonización |

[Volver al contenido](#contenido)

---

<a id="biorender"></a>
## Modelo fisiológico y BioRender

El tejido óseo es un sistema dinámico que se encuentra en constante remodelación mediante dos procesos principales: la formación de tejido óseo por los osteoblastos y la resorción por los osteoclastos.

En condiciones normales existe un equilibrio entre estos procesos, permitiendo conservar la masa ósea y mantener las propiedades mecánicas del hueso.

La osteoporosis es una enfermedad caracterizada por la disminución de la resistencia ósea, la pérdida de masa mineral y el deterioro de la microarquitectura del tejido óseo, incrementando el riesgo de fracturas.

### Control: individuo sano

En el individuo sano existe un equilibrio entre la formación y la resorción ósea, permitiendo conservar una adecuada capacidad de almacenamiento mineral.

### Caso: individuo con osteoporosis

En el individuo con osteoporosis puede existir un desequilibrio entre la formación y la resorción ósea, favoreciendo la pérdida de masa mineral y el deterioro estructural.

### Representación fisiológica mediante BioRender

<p align="center">
  <img src="./Biorender%20PF.jpeg" alt="Modelo fisiológico del sistema musculoesquelético" width="850">
</p>

*Figura 1. Representación fisiológica del sistema musculoesquelético en condiciones de control y caso.*

[Volver al contenido](#contenido)

---

<a id="analogia"></a>
## Analogía eléctrica y parámetros

El sistema musculoesquelético se representa mediante un circuito eléctrico compuesto por tres resistencias, un capacitor y un inductor.

La resistencia R1 se encuentra en serie con la fuente de voltaje, mientras que R3, C1 y la combinación en serie de L y R2 forman tres ramas conectadas en paralelo.

| Elemento | Equivalente eléctrico | Interpretación fisiológica |
|---|---|---|
| $V_e(t)$ | Voltaje de entrada | Estímulo normalizado de nutrientes y señales reguladoras |
| $R_1$ | Resistencia de entrada | Oposición efectiva al aporte del estímulo |
| $R_2$ | Resistencia secundaria | Disipación y modulación de la respuesta transitoria |
| $R_3$ | Resistencia de fuga | Analogía de pérdidas por resorción ósea |
| $C_1$ | Capacitor | Capacidad dinámica de acumulación mineral |
| $L$ | Inductor | Inercia matemática de la respuesta |
| $V_S(t)$ | Voltaje de salida | Índice relativo de respuesta de mineralización |

### Parámetros del circuito eléctrico

| Componente | Control sano | Caso osteoporosis |
|---|---:|---:|
| $R_1$ | 1 kΩ | 4.7 kΩ |
| $R_2$ | 1 kΩ | 3.3 kΩ |
| $R_3$ | 10 kΩ | 2.2 kΩ |
| $C_1$ | 100 µF | 22 µF |
| $L$ | 100 mH | 220 mH |

Los valores de los componentes fueron seleccionados de manera heurística para generar diferentes respuestas entre el control y el caso.

La analogía eléctrica es de carácter fenomenológico y didáctico, por lo que los valores eléctricos no corresponden directamente a mediciones clínicas de densidad mineral ósea.

[Volver al contenido](#contenido)

---

<a id="modelo"></a>
## Formulación matemática

### 1. Ecuaciones integro-diferenciales

El desarrollo matemático correspondiente se encuentra en el siguiente documento:

[Análisis matemático del sistema musculoesquelético](./Osteoporosis%20Analisis%20Matem%C3%A1tico%20.pdf)

### 2. Función de transferencia general

La función de transferencia del sistema musculoesquelético se define como la relación entre el voltaje de salida y el voltaje de entrada, considerando condiciones iniciales nulas.

$$
G(s)=\frac{V_S(s)}{V_e(s)}
$$

La función de transferencia utilizada en el modelo es:

$$
G(s)=\frac{Ls+R_2}{LCR_1s^2+\left(\frac{LR_1}{R_3}+CR_1R_2+L\right)s+\frac{R_2R_1}{R_3}+R_1+R_2}
$$

El sistema es de segundo orden debido a la presencia de dos elementos independientes de almacenamiento de energía: el capacitor y el inductor.

### 3. Función de transferencia del control sano

<!-- Agregar la sustitución de parámetros y la función de transferencia del control obtenida por el equipo. -->

### 4. Función de transferencia del caso osteoporosis

<!-- Agregar la sustitución de parámetros y la función de transferencia del caso obtenida por el equipo. -->

### 5. Representación mediante ecuaciones diferenciales ordinarias

<!-- Agregar las ecuaciones diferenciales ordinarias desarrolladas por el equipo. -->

[Volver al contenido](#contenido)

---

<a id="analisis"></a>
## Análisis de error y estabilidad

### 1. Error en estado estacionario

Para analizar el comportamiento del sistema se considera una entrada escalón unitario.

$$
V_e(s)=\frac{1}{s}
$$

El valor estacionario de la salida puede determinarse mediante el teorema del valor final, siempre que se cumplan las condiciones de estabilidad.

Los valores estacionarios registrados en la bitácora son:

| Condición | Voltaje de salida |
|---|---:|
| Control sano | 0.4762 V |
| Caso osteoporosis | 0.2193 V |

<!-- Agregar el procedimiento del error en estado estacionario del control y del caso realizado por los integrantes. -->

### 2. Polos y estabilidad

La estabilidad del sistema se analiza mediante la ubicación de los polos de la función de transferencia en el plano complejo.

Un sistema lineal continuo es asintóticamente estable cuando todos sus polos tienen parte real negativa.

<!-- Agregar el cálculo de los polos del control y del caso, así como el análisis de estabilidad realizado por el equipo. -->

### 3. Error en lazo cerrado

<!-- Agregar el desarrollo del error en estado estacionario del sistema con controlador PID, considerando como referencia la respuesta del control sano. -->

[Volver al contenido](#contenido)

---

<a id="senales"></a>
## Señal de entrada y condiciones de simulación

Se seleccionó una señal escalón unitario debido a que permite representar un estímulo sostenido y analizar la respuesta transitoria y estacionaria del sistema.

$$
V_e(t)=1\cdot u(t)
$$

| Parámetro | Valor |
|---|---|
| Señal de entrada | Escalón unitario |
| Amplitud | 1 V |
| Tiempo inicial | 0 s |
| Tiempo final | 10 s |
| Paso máximo | 0.001 s |
| Solver | ode23s |

La señal permite comparar el comportamiento del control sano, el caso de osteoporosis y el tratamiento mediante el controlador PID.

El tiempo de simulación corresponde a la dinámica eléctrica del modelo y no representa directamente el tiempo fisiológico de remodelación ósea.

[Volver al contenido](#contenido)

---

<a id="matlab"></a>
## Implementación en MATLAB, Simulink y Simscape

El modelo del sistema musculoesquelético se implementó mediante herramientas de simulación computacional, considerando las condiciones de control, caso y tratamiento.

### Archivos de simulación

- [Cuadernillo de MATLAB](./ProyectoFinal.mlx)
- [Cuadernillo de MATLAB en PDF](./ProyectoFinal.pdf)
- [Modelo de Simulink](./SistemaProyectoFinal.slx)
- [Gráfica de resultados de MATLAB](./grafica_senales.pdf)

[Volver al contenido](#contenido)

---

<a id="pid"></a>
## Control PID y lazo cerrado

Se implementó un controlador proporcional-integral-derivativo con retroalimentación negativa, cuya finalidad es aproximar la respuesta del caso de osteoporosis al comportamiento del control sano.

La señal de referencia del controlador corresponde a la respuesta del individuo sano.

### Sintonización del controlador PID

La sintonización se realizó mediante la herramienta PID Tuner de MATLAB.

| Parámetro | Símbolo | Valor |
|---|---|---:|
| Ganancia proporcional | $K_P$ | 3273.0769 |
| Ganancia integral | $K_I$ | 2758768.5676 |
| Ganancia derivativa | $K_D$ | 0.62062 |
| Coeficiente del filtro | $N$ | 30273.7019 |

[Consultar sintonización del controlador PID](./Controlador%20ProyectoFinal.jpeg)

### Características de la respuesta del controlador

| Parámetro | Resultado |
|---|---:|
| Tiempo de subida | 0.000155 s |
| Tiempo de establecimiento | 0.00101 s |
| Sobreimpulso | 12.5 % |
| Valor máximo | 1.13 |
| Margen de ganancia | Infinito |
| Margen de fase | 90° |

Los valores anteriores corresponden a la prueba de seguimiento realizada mediante PID Tuner.

### Función de transferencia del controlador

<!-- Agregar el desarrollo matemático de la función de transferencia del controlador PID realizado por los integrantes. -->

### Función de transferencia en lazo cerrado

<!-- Agregar el desarrollo matemático de la función de transferencia en lazo cerrado realizado por los integrantes. -->

El controlador sintonizado en PID Tuner incluye un filtro derivativo. La implementación en Python utiliza una realización PID sin incorporar explícitamente el coeficiente N.

[Volver al contenido](#contenido)

---

<a id="python"></a>
## Reproducción en Python

Con la finalidad de comparar los resultados obtenidos mediante MATLAB y Simulink, se implementó el modelo matemático en Python utilizando las bibliotecas NumPy, Matplotlib y Python-Control.

La simulación permite visualizar cuatro señales:

- Señal de entrada.
- Respuesta del control sano.
- Respuesta del caso de osteoporosis.
- Respuesta del tratamiento mediante el controlador PID.

### Archivos de simulación y resultados

- [Programa de simulación en Python](./ProyectoFinal.py)
- [Resultados de Python en PDF](./Python.pdf)
- [Gráfica de Python](./Grafica%20python.pdf)

[Volver al contenido](#contenido)

---

<a id="resultados"></a>
## Resultados y verificación cruzada

Las simulaciones realizadas mediante MATLAB y Python permiten comparar el comportamiento dinámico del sistema musculoesquelético bajo las condiciones de control sano, caso de osteoporosis y tratamiento.

| Condición | Respuesta estacionaria aproximada |
|---|---:|
| Señal de entrada | 1.0000 V |
| Control sano | 0.4762 V |
| Caso osteoporosis | 0.2193 V |
| Tratamiento PID | 0.4762 V |

La respuesta del caso de osteoporosis presenta una disminución aproximada del 54 % respecto al control sano.

En las gráficas obtenidas mediante MATLAB y Python se observa que la respuesta del tratamiento se aproxima a la respuesta del control sano, mostrando una superposición visual de ambas señales en la escala temporal presentada.

### Comparación general

| Herramienta | Aplicación |
|---|---|
| MATLAB | Análisis matemático y simulación |
| Simulink | Implementación del sistema de control |
| Simscape Electrical | Representación del circuito eléctrico |
| PID Tuner | Sintonización del controlador PID |
| Python | Reproducción de las respuestas del sistema |
| BioRender | Representación de la analogía fisiológica |

La concordancia visual entre las simulaciones permite comparar las implementaciones computacionales del modelo. No constituye una validación clínica del tratamiento.

[Volver al contenido](#contenido)

---

<a id="flujo"></a>
## Flujo de trabajo

El desarrollo del proyecto final se organizó en diferentes etapas, desde la selección del sistema fisiológico hasta la implementación del controlador PID y la comparación de los resultados computacionales.

| Etapa | Actividad | Archivo correspondiente |
|---|---|---|
| 1 | Selección del sistema fisiológico y la enfermedad | Sistema musculoesquelético — Osteoporosis |
| 2 | Representación fisiológica y analogía eléctrica | [BioRender](./Biorender%20PF.jpeg) |
| 3 | Desarrollo matemático, funciones de transferencia, error y estabilidad | [Análisis matemático](./Osteoporosis%20Analisis%20Matem%C3%A1tico%20.pdf) |
| 4 | Implementación del circuito eléctrico equivalente | [Modelo de Simulink](./SistemaProyectoFinal.slx) |
| 5 | Desarrollo del cuadernillo computacional | [MATLAB Live Script](./ProyectoFinal.mlx) |
| 6 | Sintonización del controlador PID | [PID Tuner](./Controlador%20ProyectoFinal.jpeg) |
| 7 | Simulación del control, caso y tratamiento | [Resultados de MATLAB](./grafica_senales.pdf) |
| 8 | Reproducción del modelo mediante Python | [Programa en Python](./ProyectoFinal.py) |
| 9 | Comparación de resultados computacionales | [Gráfica de Python](./Grafica%20python.pdf) |
| 10 | Documentación y presentación de resultados | [Cuadernillo en PDF](./ProyectoFinal.pdf) |

### Diagrama de flujo

```mermaid
flowchart TD
    A["Selección del sistema fisiológico"] --> B["Sistema musculoesquelético: Osteoporosis"]
    B --> C["Analogía fisiológica y eléctrica"]
    C --> D["Representación mediante BioRender"]
    C --> E["Selección de parámetros del circuito"]
    E --> F["Control sano"]
    E --> G["Caso osteoporosis"]
    F --> H["Desarrollo matemático"]
    G --> H
    H --> I["Ecuaciones integro-diferenciales"]
    H --> J["Funciones de transferencia"]
    H --> K["Análisis del error y estabilidad"]
    I --> L["Implementación en MATLAB y Simulink"]
    J --> L
    K --> L
    L --> M["Sintonización del controlador PID"]
    M --> N["Simulación en lazo cerrado"]
    N --> O["Resultados mediante MATLAB"]
    N --> P["Reproducción mediante Python"]
    O --> Q["Comparación: Control, Caso y Tratamiento"]
    P --> Q
    Q --> R["Análisis de resultados y conclusiones"]
    R --> S["Documentación en GitHub"]
```

El flujo de trabajo permite establecer una relación entre el modelo fisiológico, su representación eléctrica, el desarrollo matemático y las simulaciones computacionales, con la finalidad de comparar la respuesta del caso de osteoporosis con la respuesta del control sano y evaluar el comportamiento del tratamiento mediante el controlador PID.

[Volver al contenido](#contenido)

---

<a id="estructura"></a>
## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| [README.md](./README.md) | Documentación general del proyecto |
| [Osteoporosis Analisis Matemático .pdf](./Osteoporosis%20Analisis%20Matem%C3%A1tico%20.pdf) | Documento de análisis matemático |
| [ProyectoFinal.mlx](./ProyectoFinal.mlx) | Cuadernillo computacional de MATLAB |
| [ProyectoFinal.pdf](./ProyectoFinal.pdf) | Documento del cuadernillo |
| [SistemaProyectoFinal.slx](./SistemaProyectoFinal.slx) | Modelo de Simulink |
| [ProyectoFinal.py](./ProyectoFinal.py) | Programa de simulación en Python |
| [grafica_senales.pdf](./grafica_senales.pdf) | Resultados obtenidos mediante MATLAB |
| [Python.pdf](./Python.pdf) | Resultados obtenidos mediante Python |
| [Grafica python.pdf](./Grafica%20python.pdf) | Gráfica adicional de Python |
| [Controlador ProyectoFinal.jpeg](./Controlador%20ProyectoFinal.jpeg) | Sintonización del controlador PID |
| [Biorender PF.jpeg](./Biorender%20PF.jpeg) | Representación fisiológica |
| [CITATION.cff](./CITATION.cff) | Información para citar el repositorio |
| [LICENSE](./LICENSE) | Licencia BSD-2-Clause del repositorio |

[Volver al contenido](#contenido)

---

<a id="requisitos"></a>
## Requisitos

### Software

- MATLAB.
- Simulink.
- Simscape Electrical.
- Control System Toolbox.
- Python.
- NumPy.
- Matplotlib.
- Python-Control.
- BioRender.

Para reproducir las simulaciones se requiere mantener los archivos correspondientes dentro del mismo directorio y verificar que el nombre del modelo de Simulink coincida con el utilizado en el cuadernillo de MATLAB.

[Volver al contenido](#contenido)

---

<a id="conclusiones"></a>
## Conclusiones

<!-- Agregar las conclusiones propias del equipo a partir de los resultados matemáticos y computacionales obtenidos. -->

El modelo desarrollado tiene un alcance académico y didáctico. La analogía eléctrica permite estudiar diferencias cualitativas entre las condiciones de control y caso, pero no permite establecer diagnósticos clínicos ni demostrar la eficacia de un tratamiento real contra la osteoporosis.

[Volver al contenido](#contenido)

---

<a id="referencias"></a>
## Referencias

Las siguientes referencias corresponden a la bibliografía registrada en la bitácora del proyecto y deberán confirmarse como consultadas y verificadas por los integrantes.

1. Cowin, S. C. (Ed.). (2001). *Bone mechanics handbook* (2nd ed.). CRC Press.

2. Enderle, J. D., & Bronzino, J. D. (2012). *Introduction to biomedical engineering* (3rd ed.). Academic Press.

3. Hall, J. E. (2016). *Guyton and Hall textbook of medical physiology* (13th ed.). Elsevier.

4. Osterhoff, G., et al. (2016). Bone mechanical properties and changes with osteoporosis. *Injury, 47*(Suppl. 2), S11–S20. https://doi.org/10.1016/S0020-1383(16)47003-8

5. Valle Trujillo, P. A. (2026). *Modelado de Sistemas Fisiológicos (IBF-1020)*. Tecnológico Nacional de México / Instituto Tecnológico de Tijuana.

[Volver al contenido](#contenido)

---

<a id="llm"></a>
## Declaración del uso de modelos de lenguaje de gran tamaño (LLM)

### 1. LLM utilizado

Se utilizó ChatGPT, desarrollado por OpenAI, empleando GPT-6.2 para la preparación del presente borrador de documentación.

### 2. Finalidad de su utilización

El modelo de lenguaje se utilizó como herramienta de apoyo académico, conceptual y documental para facilitar la comprensión del sistema fisiológico, justificar la analogía eléctrica y organizar la documentación del proyecto final.

### 3. Actividades en las que se empleó

- Descripción del sistema musculoesquelético y la osteoporosis.
- Justificación de la analogía entre los componentes eléctricos y los procesos fisiológicos.
- Selección y justificación de la señal de entrada.
- Identificación de posibles fuentes bibliográficas.
- Organización y redacción del archivo README.md.
- Organización del flujo de trabajo y elaboración del diagrama correspondiente.

### 4. Fuentes bibliográficas sugeridas, verificadas y utilizadas

<!-- Indicar únicamente las fuentes sugeridas por el LLM que los integrantes hayan consultado, verificado y utilizado efectivamente en el desarrollo del proyecto. -->

### 5. Declaración de autoría

<!-- Confirmar la siguiente declaración por todos los integrantes antes de publicar. -->

El desarrollo matemático, la obtención de las ecuaciones integro-diferenciales, las funciones de transferencia, el análisis de estabilidad, el cálculo del error, la implementación del controlador PID y el desarrollo del código de MATLAB y Python fueron realizados por los estudiantes integrantes del equipo.

El uso del modelo de lenguaje se limitó a las actividades de apoyo declaradas anteriormente. Cualquier asistencia adicional deberá indicarse de manera explícita y veraz.

[Volver al contenido](#contenido)

---

**Tecnológico Nacional de México**  
**Instituto Tecnológico de Tijuana**  
**Ingeniería Biomédica**  
**Modelado de Sistemas Fisiológicos**  
**2026**
