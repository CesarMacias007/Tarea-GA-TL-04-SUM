# GA-TL-04 —SUM— Diseño y Documentación del API REST con OpenAPI 3

- **Asignatura:** Aplicaciones Distribuidas (ISR-701) — Paralelo B · SPA 2026–2027
- **Actividad:** GA-TL-04 —SUM— Taller de diseño y documentación del API REST con OpenAPI 3 (Modalidad Individual)
- **Estudiante:** César Abraham Macías Vásquez (`@CesarMacias007`)
- **Proyecto Fin de Curso (PFC):** **SGIRI Distribuido** — Sistema de Gestión de Incidencias Técnicas ([repositorio base del PFC](https://github.com/Amendozab5/sgiri-distribuido))

## Objetivo de la actividad

Diseñar, validar y documentar el contrato OpenAPI 3.0 del microservicio principal de **SGIRI Distribuido**, junto con su colección de pruebas en Postman y la justificación técnica breve en LaTeX, como preparación para la implementación en **PE-U2 (GA-SUM-03)** y la segunda entrega del proyecto (**TA-PFC-E2**).

## Microservicio documentado

- **`servicio-incidencias` (`SVC-INC`)**: microservicio central de SGIRI Distribuido encargado del ciclo de vida de los tickets de incidencias técnicas de un proveedor de servicios de internet (alta de incidencia, consulta paginada y por número de ticket, asignación y reasignación a técnicos, actualización de estado con control de transiciones y seguimiento del SLA). Se expone detrás del API Gateway (`GW-01`) con autenticación Bearer JWT (`RNF-05`) y formato único de errores.

## Estructura del repositorio

```text
Tarea-GA-TL-04-SUM/
├── README.md
└── docs/                                      # Documento breve en LaTeX (1-2 páginas) y su PDF compilado
    ├── api/
    │   ├── openapi.yaml                       # Contrato OpenAPI 3.0 validado en Swagger Editor
    │   ├── *.postman_collection.json          # Colección Postman con variables y ejemplos sincronizados
    │   ├── *.postman_environment.json         # Variables de entorno (base_url y token)
    │   └── evidencias/                        # Captura de validación en Swagger Editor con fecha y hora
    └── sga/                                   # Documento PDF de 1 página para entrega en el SGA
```

## Validación y compilación

- **Contrato OpenAPI:** validar `docs/api/openapi.yaml` en [Swagger Editor](https://editor.swagger.io/).
- **Documento LaTeX:** las instrucciones exactas de compilación con `pdflatex` se añadirán al incorporar los archivos fuente en `docs/`.
