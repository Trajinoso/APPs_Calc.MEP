# Ficha de cálculo HVAC/TES

Mini-app HTML autocontenida para cálculos preliminares de mecánica de fluidos en instalaciones HVAC y almacenamiento térmico (TES, *Thermal Energy Storage*). Parte de la infografía «Essential Fluid Mechanics for HVAC & TES Professionals» (Farhan Juratli, HVAC Design Engineers), con sus ejemplos como valores por defecto y las simplificaciones corregidas.

> **Aviso.** Herramienta de cálculo preliminar. No sustituye la verificación de proyecto ni el criterio del técnico responsable. Los criterios y coeficientes por defecto son orientativos y deben confirmarse en cada proyecto.

## Contenido del repositorio

```
.
├── README.md
└── FichaCalc_HVAC_TES_v1.1.html   # aplicación (un solo archivo, sin dependencias)
```

## Uso

1. Abre `FichaCalc_HVAC_TES_v1.1.html` en cualquier navegador moderno. Funciona sin conexión y no instala nada.
2. Pestaña **Calculadora**: cambia cualquier dato y los resultados se actualizan al instante.
3. Pestaña **Teoría**: resumen teórico-práctico de cada módulo (teoría, ejemplo, aplicación y errores frecuentes).

## Módulos de cálculo

| # | Módulo | Ecuación | Salidas principales |
|---|---|---|---|
| 1 | Presión hidrostática | P = P_sup + ρ·g·h | kPa, bar(g), m.c.a. |
| 2 | Continuidad | Q = A·v | A, v, estado frente al criterio de velocidad |
| 3 | Venturi con Cd | ΔP = ρ/2·(Q/(Cd·A₂))²·(1−β⁴) | β, v₁, v₂, ΔP medida, ΔP ideal, pérdida permanente |
| 4 | Darcy-Weisbach con Colebrook | ΔP = (f·L/D + ΣK)·ρv²/2 | Re, f, ΔP, m.c.a., desviación frente a f fijo |
| 5 | Capacidad del TES | E = ρ·V·cp·ΔT/3600, E_útil = η·E | MWh y RT·h, teóricos y útiles |
| 6 | Froude densimétrico | Fr_d = v/√(g′·L), g′ = g·Δρ/ρ | g′, Fr_d, estado frente al criterio |

## Hipótesis y valores por defecto

Los valores de partida reproducen los ejemplos de la infografía salvo donde se indica. Los marcados como supuesto son decisiones de esta ficha, no datos de la fuente:

| Parámetro | Valor por defecto | Origen |
|---|---|---|
| ρ agua | 1000 kg/m³ | Infografía |
| g | 9,81 m/s² | Constante |
| Velocidad máxima de criterio | 2,5 m/s | Supuesto |
| Cd del Venturi | 0,98 | Supuesto (rango habitual 0,95–0,99) |
| Pérdida permanente del Venturi | 15 % de ΔP | Supuesto |
| Rugosidad ε | 0,045 mm (acero comercial) | Supuesto |
| Viscosidad μ | 1,3 mPa·s (agua a 10 °C) | Supuesto |
| Factor de fricción de la infografía | 0,020 | Infografía (se contrasta con Colebrook) |
| Rendimiento de almacenamiento η | 90 % | Supuesto (rango habitual 85–95 %) |
| Fr máximo de criterio | 1,0 | Supuesto |
| 1 RT·h | 3,517 kWh | Conversión |

Detalles de implementación:

- El factor de fricción se resuelve por iteración de Colebrook-White (50 iteraciones) con semilla de Swamee-Jain; en régimen laminar (Re < 2300) usa f = 64/Re.
- La densidad del agua para g′ se calcula con la correlación de Kell, válida para agua líquida a presión atmosférica.
- Cálculo en el navegador: no se envían datos y no se guarda nada.

## Limitaciones conocidas

- No valida rangos de validez, como el Re mínimo del Venturi o el límite de Re de entrada del difusor.
- Fluido: agua. Para mezclas con glicol hay que introducir ρ, μ y cp reales a mano (el módulo de Froude sí usa la correlación del agua pura).
- El Venturi supone Cd constante; en la práctica Cd depende de Re.
- La longitud característica del módulo 6 la elige el usuario. En difusores suele ser la altura de la abertura de entrada.
- El rendimiento η y los criterios de velocidad y Froude son decisiones de proyecto, no resultados.

## Verificación de los ejemplos

Con los valores de la infografía la ficha reproduce sus resultados:

| Ejemplo | Resultado |
|---|---|
| Presión de fondo (20 m) | 196,2 kPa ≈ 1,96 bar(g) |
| Velocidad (Q = 0,10 m³/s, D = 250 mm) | 2,04 m/s |
| Venturi ideal (v₁ = 1,5, v₂ = 3,0 m/s) | 3,4 kPa |
| Darcy con f = 0,020 | 26,7 kPa |
| TES (10.000 m³, ΔT = 9 K) | 104,7 MWh ≈ 29.760 RT·h |
| Froude (g′ = 0,0069 m/s²) | 0,78 |

Contraste incluido: con Colebrook (ε = 0,045 mm, μ = 1,3 mPa·s) el ejemplo de Darcy da f ≈ 0,0175 y ΔP ≈ 23,3 kPa (≈ 12 % menos que con f = 0,020).

## Trazabilidad

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-12-14 | Seis módulos de cálculo con Cd, Colebrook y rendimiento del TES |
| 1.1 | 2026-12-14 | Pestaña **Teoría** con el resumen teórico-práctico y este README |

Documentos relacionados: resumen teórico-práctico «Mecánica de fluidos para HVAC y TES» (Claude Doc) y análisis de la infografía original.

## Fuente

Infografía «Essential Fluid Mechanics for HVAC & TES Professionals», Farhan Juratli, HVAC Design Engineers (LinkedIn). La infografía y su autoría pertenecen a su autor; este repositorio contiene un desarrollo propio de cálculo y explicación a partir de sus ecuaciones.

## Licencia y autoría

Pendiente de definir por el autor del repositorio.
