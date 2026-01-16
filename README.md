# Análisis del Comportamiento Caótico de las Ecuaciones de Lorenz

Este proyecto tiene como objetivo analizar el comportamiento dinámico de las
ecuaciones de Lorenz, un sistema de ecuaciones diferenciales ordinarias no lineales
que modela la convección térmica en fluidos.

Las ecuaciones de Lorenz, introducidas por Edward Lorenz en 1963 para el estudio
de sistemas meteorológicos, pueden presentar comportamiento caótico bajo ciertas
condiciones, siendo extremadamente sensibles a las condiciones iniciales.

El trabajo se centra en el análisis de los puntos críticos del sistema, su estabilidad
y la aparición de bifurcaciones para distintos valores del parámetro ρ.

---

## Formulación del Problema

El sistema de Lorenz está definido por un conjunto de ecuaciones diferenciales
ordinarias no lineales, cuya complejidad se debe a la presencia de términos no
lineales y al acoplamiento entre las variables.

Los parámetros del sistema tienen los siguientes significados físicos:

- **σ**: Número de Prandtl, relacionado con la viscosidad del fluido.  
  En este trabajo se mantiene constante con σ = 10.

- **ρ**: Número de Rayleigh, relacionado con la diferencia de temperatura entre
  las placas que generan la convección.

- **β**: Parámetro relacionado con las propiedades geométricas del sistema.  
  En este trabajo se mantiene constante con β = 8/3.

---

## Metodología y Desarrollo

El estudio se ha realizado analizando la estabilidad del sistema para dos valores
predeterminados del parámetro ρ:

- ρ = 28
- ρ = 1

### 1. Cálculo de Puntos Críticos

Para determinar los puntos críticos del sistema se resolvieron las ecuaciones
x′ = y′ = z′ = 0.

- Para ρ = 28 se obtienen tres puntos críticos:
  - P₀ = (0, 0, 0)
  - P₁ = (−6√2, −6√2, 27)
  - P₂ = (6√2, 6√2, 27)

- Para ρ = 1 se obtiene un único punto crítico:
  - P₀ = (0, 0, 0)

---

### 2. Análisis de Estabilidad

Dado que el sistema es no lineal, el análisis de estabilidad se realizó mediante
el método de linealización, calculando la matriz Jacobiana y estudiando sus
autovalores en cada punto crítico.

- Para ρ = 28:
  - El punto P₀ resulta ser inestable, siendo un punto de silla.
  - Los puntos P₁ y P₂ son inestables y corresponden a focos repulsores.

- Para ρ = 1:
  - El análisis mediante la Jacobiana no resulta concluyente.
  - Se recurrió al estudio mediante funciones de Lyapunov, sin poder determinar
    estabilidad definida.
  - Se analizó el comportamiento del sistema en los alrededores del punto,
    concluyendo que el origen presenta estabilidad neutra y es extremadamente
    sensible a las condiciones iniciales.

De este modo, se identifica ρ = 1 como un punto de transición del sistema.

---

### 3. Análisis Gráfico y Práctico

El sistema fue resuelto numéricamente utilizando el método `ode45` en MATLAB,
con el objetivo de analizar la evolución de las trayectorias del sistema.

- Intervalo de tiempo: t ∈ [0, 50]
- Condición inicial: (1, 1, 1)

Se estudiaron las trayectorias en tres dimensiones y en distintas proyecciones
bidimensionales.

- Para ρ = 28:
  - Existen tres puntos críticos, todos ellos inestables.
  - Las trayectorias no convergen a los puntos críticos y muestran un
    comportamiento altamente sensible, asociado a dinámicas caóticas.

- Para ρ = 1:
  - Existe un único punto crítico con estabilidad neutra.
  - Las trayectorias no divergen indefinidamente ni convergen al equilibrio,
    reflejando una alta sensibilidad a pequeñas perturbaciones.

---

## Bifurcación Estacionaria

Se observa una bifurcación estacionaria en ρ = 1, característica del sistema de
Lorenz, donde el sistema pasa de tener un único punto crítico a presentar tres
puntos críticos inestables.

Este fenómeno está asociado con la transición de una conducción térmica estable
a un régimen de convección inestable, relacionado con comportamientos
meteorológicos impredecibles.

---

## Implementación

El análisis y las simulaciones del sistema se han implementado en MATLAB,
utilizando métodos numéricos para la resolución de ecuaciones diferenciales
ordinarias.

El archivo principal del proyecto es:

- `lorenz_system_analysis.mlx`

---

## Conclusiones

Se ha analizado el comportamiento del sistema de Lorenz para distintos valores
del parámetro ρ, observando su influencia en la estabilidad de los puntos críticos
y en la aparición de comportamiento caótico.

Para ρ = 1, el sistema presenta estabilidad neutra y una elevada sensibilidad a
perturbaciones iniciales. Para ρ > 1, aparecen puntos críticos inestables asociados
a dinámicas caóticas.

El estudio pone de manifiesto la existencia de una bifurcación estacionaria en
ρ = 1, reflejando la transición entre distintos regímenes dinámicos del sistema.
