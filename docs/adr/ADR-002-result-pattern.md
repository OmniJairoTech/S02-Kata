# ADR-002 — Result<T> para errores de validación de negocio

**Status:** Accepted
**Date:** 2026-05-23
**Deciders:** Jairo Ortega

## Contexto

Se requería estandarizar las salidas de error,
utilizando el patrón Result<T> para encapsular los resultados exitosos y los errores de validación.

## Decisión

Se realizó el auxiliar la clase Result con las propiedades IsSuccess, Value y Error

## Consecuencias

**Positivas:**
- Se mejora la legibilidad y mantenibilidad del código al tener un patrón uniforme para manejar errores.

**Negativas:**
- Se introduce complejidad extra al tener que manejar el tipo Result<T> en lugar de lanzar excepciones o retornar null.
