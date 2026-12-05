# GA-TL-04 —SUM— Diseño y Documentación del API REST con OpenAPI 3

- **Asignatura:** Aplicaciones Distribuidas (ISR-701) — Paralelo B · SPA 2026–2027
- **Actividad:** GA-TL-04 —SUM— Taller de diseño y documentación del API REST con OpenAPI 3 (Modalidad Individual)
- **Estudiante:** César Abrahan Macías Vásquez (`@CesarMacias007`)
- **Proyecto Fin de Curso (PFC):** **SGIRI Distribuido** — Sistema de Gestión de Incidencias Técnicas ([repositorio base del PFC](https://github.com/Amendozab5/sgiri-distribuido))

## Objetivo de la actividad

Diseñar, validar y documentar el contrato OpenAPI 3.0 del microservicio principal de **SGIRI Distribuido**, junto con su colección de pruebas en Postman y la justificación técnica breve en LaTeX, como preparación para la implementación en **PE-U2 (GA-SUM-03)** y la segunda entrega del proyecto (**TA-PFC-E2**).

## Microservicio documentado

- **`svc-incidencias` (`servicio-incidencias`)**: microservicio central de SGIRI Distribuido encargado del ciclo de vida de los tickets de incidencias técnicas (listado paginado con filtros, registro con idempotencia, consulta por identificador con resumen de técnico, actualización, asignación/reasignación y control de transiciones de estado). Se expone detrás del API Gateway (`GW-01`) sobre `/api/v1/tickets` con autenticación Bearer JWT (`RNF-05`) y formato único de errores `ErrorResponse`.

## Estructura del repositorio

```text
Tarea-GA-TL-04-SUM/
├── .gitignore
├── README.md
└── docs/
    ├── GA-TL-04-diseno-api.tex                    # Documento breve (1-2 páginas) con diseño, trazabilidad, aportes e IA
    ├── GA-TL-04-diseno-api.pdf                    # PDF compilado (2 páginas)
    ├── api/
    │   ├── openapi.yaml                           # Contrato OpenAPI 3.0.3 validado en Swagger Editor
    │   ├── sgiri-tickets.postman_collection.json  # Colección Postman v2.1 con ejemplos sincronizados 1:1
    │   ├── sgiri-local.postman_environment.json   # Variables de entorno: base_url y token
    │   └── evidencias/
    │       └── validacion-swagger-editor.jpg      # Captura de validación en Swagger Editor con fecha y hora
    └── sga/
        ├── sga-entrega.tex                        # Portada institucional UTEQ para el SGA
        ├── sga-entrega.pdf                        # PDF de 1 sola página con URL en una línea para el SGA
        ├── logo-uteq.png
        └── logo-facultad.png
```

## Validación y compilación reproducible

### 1. Validación del contrato OpenAPI 3.0
1. Abrir [Swagger Editor](https://editor.swagger.io/).
2. Importar o pegar `docs/api/openapi.yaml` y verificar que no existan errores ni advertencias.
3. En Postman, importar `docs/api/sgiri-tickets.postman_collection.json` y `docs/api/sgiri-local.postman_environment.json` (variables `base_url` y `token`).

### 2. Compilación de los documentos LaTeX (desde un clon limpio)

Requiere `pdflatex` (MiKTeX o TeX Live) con soporte para español (`babel`), `lmodern`, `microtype`, `booktabs`, `tabularx`, `float`, `enumitem`, `titlesec`, `tikz`, `mathptmx` y `hyperref`.

**Documento técnico breve (`docs/GA-TL-04-diseno-api.pdf`):**

```bash
cd docs
pdflatex -interaction=nonstopmode GA-TL-04-diseno-api.tex
pdflatex -interaction=nonstopmode GA-TL-04-diseno-api.tex
```

**Portada de 1 página para el SGA (`docs/sga/sga-entrega.pdf`):**

```bash
cd docs/sga
pdflatex -interaction=nonstopmode sga-entrega.tex
pdflatex -interaction=nonstopmode sga-entrega.tex
```
