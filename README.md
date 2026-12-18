# Análisis de datos de una planta de procesamiento minero

Proyecto personal de análisis de datos aplicado a una planta de flotación de cobre.
A partir de datos de producción, detenciones de equipos y consumo de reactivos,
calcula indicadores operacionales (KPIs) por turno usando SQL y Python.

## Objetivo

Transformar datos operacionales de planta en indicadores que apoyen la toma de
decisiones: cuánto cobre se recupera, cuánto se pierde, cuánto reactivo se consume
y cómo afectan las detenciones a la producción.

## Datos

El modelo de datos tiene tres tablas principales:

| Tabla | Contenido |
| Producción | Tonelaje procesado por turno, leyes de cobre de alimentación, concentrado y relave |
| Detenciones | Equipo detenido, causa, inicio, término y duración |
| Reactivos | Consumo de reactivos de flotación por turno (por ejemplo, colector) |

## Indicadores calculados

- **Cobre fino producido:** toneladas × ley de cobre.
- **Cobre fino perdido:** cobre que se va en el relave.
- **Recuperación metalúrgica ponderada:** la recuperación por turno ponderada por
  el tonelaje procesado.
- **Consumo de colector (g/t):** gramos de colector por tonelada procesada.
- **Impacto de las detenciones:** tonelaje dejado de procesar por tiempo detenido.

### ¿Por qué ponderar la recuperación?

La recuperación no se puede promediar directamente entre turnos, porque cada turno
procesa un tonelaje distinto. Un turno que procesó poco pesaría lo mismo que uno que
procesó mucho. Por eso se pondera:

Recuperación ponderada = Σ (recuperación del turno × toneladas del turno) / Σ toneladas

## Tecnologías

- **SQL:** JOIN, CTE y funciones de ventana (SUM OVER, LAG, RANK)
- **Python** con **pandas** para limpieza y transformación de datos
- [Base de datos: SQLite / PostgreSQL]


## Autora

Samanta Luna — Ingeniera Civil en Computación e Informática
[LinkedIn](https://www.linkedin.com/in/samantalunat)
