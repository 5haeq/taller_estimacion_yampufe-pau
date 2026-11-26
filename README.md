# Taller de Estimación — SIGAU

**Curso:** SW505 – Construcción de Software I  
**Docente:** Mag. Juan Luis Herencia Guerra  
**Alumno:** Yampufe-Pau  
**Fecha:** 26/11/2026  
**Repositorio:** `taller_estimacion_yampufe-pau`

Estimación bottom-up del MVP del **Sistema de Gestión Académica Universitaria (SIGAU)**, desarrollada con el método visto en clase: descomposición WBS, horas-hombre, factores de ajuste, duración y diagrama de Gantt.

## Contenido

- `SW505_Taller_Estimacion_SIGAU.xlsx` — libro con las 5 hojas del taller.
- `README.md` — este documento.

## Resumen de la estimación

| Concepto | Valor |
|---|---|
| Tareas atómicas (WBS) | **33** |
| Horas base | **113.0 h** |
| Contingencia (15 %) | 16.95 h |
| Reuniones (10 %) | 11.30 h |
| Curva de aprendizaje (5 %) | 5.65 h |
| Factor total | **30 %** (33.90 h) |
| Horas ajustadas | **146.9 h** |
| Equipo | 4 desarrolladores × 15 h/semana |
| Capacidad | **60 h/semana** (12 h/día) |
| Duración teórica | **2.45 semanas** |
| Duración calendario | **3 semanas** (15 días hábiles) |
| Utilización | **81.6 %** |
| Holgura vs esfuerzo ajustado | 33.1 h |

> La utilización compara las 146.9 h ajustadas con las 180 h de capacidad total. La holgura de tareas frente a la capacidad semanal es 67.0 h (180 h − 113 h base).

## Distribución por bloque

| Bloque | Tareas | Horas base |
|---|---:|---:|
| 0. BD y setup | 5 | 14.0 |
| 1. Alumnos y docentes | 4 | 14.0 |
| 2. Cursos y secciones | 5 | 16.0 |
| 3. Matrícula | 4 | 16.0 |
| 4. Calificaciones | 3 | 11.0 |
| 5. Reportes | 4 | 13.0 |
| 6. Seguridad y roles | 4 | 13.0 |
| 7. Pruebas y cierre | 4 | 16.0 |
| **Total** | **33** | **113.0** |

## Hojas del libro

1. **Portada** — datos del taller, resumen ejecutivo, supuestos y método.
2. **WBS** — 33 tareas con bloque, descripción, tipo de esfuerzo, horas, predecesoras, inicio, fin y duración.
3. **Estimación** — resumen por bloque, factores de ajuste, esfuerzo total y distribución por tipo de esfuerzo (con gráficos).
4. **Cronograma** — equipo, capacidad, duración, carga semanal e hitos.
5. **Gantt** — 33 tareas distribuidas en 15 días hábiles, con carga diaria, capacidad, holgura, hitos y leyenda por bloque.

## Hitos

| Hito | Día | Entregable |
|---|---:|---|
| M1 — BD y setup | 3 | Modelo ER, script SQL, datos de prueba y proyecto base |
| M2 — Catálogos | 5 | ABM de alumnos, docentes, cursos y secciones |
| M3 — Matrícula y notas | 8 | Inscripción con vacantes y cruce de horarios; registro de notas |
| M4 — Reportes y seguridad | 11 | Constancia, acta, exportación PDF y roles |
| M5 — Pruebas y cierre | 13 | Unitarias, integración, documentación y demo |

## Supuestos

1. 1 h = 1 hora-persona de trabajo efectivo; no incluye tiempo muerto.
2. Semana de 5 días hábiles; cada desarrollador dedica 15 h/semana (3 h/día).
3. MVP web; no se incluye app móvil, migración de datos ni integraciones externas.
4. Exportación de constancias y actas a PDF con una librería del framework.
5. Datos de prueba locales; no se considera despliegue en producción.
6. El 30 % de ajuste es reserva de esfuerzo, no tareas adicionales.
7. La dependencia BD → Backend → Frontend → Pruebas se aplica por módulo, lo que permite paralelizar módulos.

## Cómo abrir

Abrir `SW505_Taller_Estimacion_SIGAU.xlsx` con Excel o LibreOffice Calc. El libro fuerza el recálculo al abrir; si algún visor muestra celdas vacías, presionar `F9` o activar el cálculo automático.
