# OHTLI · Sistema Integral de Tutoría y Acompañamiento Estudiantil

*Acompañamos tu trayectoria universitaria.*

OHTLI es un sistema de información para el **seguimiento tutorial y la canalización** de estudiantes del Instituto Tecnológico Superior de Coatzacoalcos (ITESCO). Complementa, sin sustituirlo, al Sistema de Gestión Escolar Administrativa (SIGEA): el módulo de tutoría de SIGEA tiene nueve opciones, de las cuales solo dos están desarrolladas, y no contempla el seguimiento de las canalizaciones de los tutorados hacia el área de psicología y otras áreas de apoyo.

Proyecto integrador del **Seminario de Análisis y Diseño de Sistemas**, Doctorado en Sistemas Computacionales, Universidad del Sur (UNISUR).

| | |
|---|---|
| **Equipo** | Patricia Guadalupe Gamboa Rodríguez · José Roberto Ramírez Guerrero · Luis Alberto Robles Anastasio |
| **Asesor académico** | Dr. José Alejandro Concha Uicab |
| **Estado** | P1, P2 y P3 entregados · P4 (prototipo v0.2, pruebas y artículo científico) entregado como Actividad 4 |

> **Alcance.** OHTLI se entrega como **diseño** (P3) y como **prototipo navegable** (P4). No es un sistema construido ni en operación. Todos los datos del repositorio son **sintéticos** (números de control con prefijo `SIN`) y no corresponden a personas reales.

## Entregables

| Etapa | Contenido | Ubicación |
|---|---|---|
| P1 | Fundamentación y delimitación del problema (versión 2) | Se integra con el expediente del proyecto final |
| P2 | Especificación de requerimientos, versión 4: 15 RF, 9 RNF, 5 restricciones y 9 reglas de negocio | [`docs/P2/`](docs/P2/) |
| P3 | Diseño integral de la solución, en formato IEEE | [`docs/P3/`](docs/P3/) |
| P4 | Implementación, validación y artículo científico (Actividad 4) | [`prototipo/`](prototipo/), [`pruebas/`](pruebas/), [`docs/P4/`](docs/P4/) |

## Actividad 4: dónde está cada punto de P4

| Punto de la estructura obligatoria | Dónde está |
|---|---|
| 1. Implementación: código fuente, dependencias y componentes | [`prototipo/index.html`](prototipo/index.html): HTML y JavaScript, sin dependencias; la lógica del dominio es un módulo separado de la interfaz. Versión probada: [`prototipo/versiones/`](prototipo/versiones/) y etiqueta [`v0.1-pruebas`](https://github.com/jororague/Ohtli_UNISUR/releases/tag/v0.1-pruebas) |
| 2. Documentación de ejecución | Sección [Cómo ejecutar](#cómo-ejecutar) y [`prototipo/README.md`](prototipo/README.md) |
| 3. Pruebas: casos, condiciones, resultados esperados y observados | [`pruebas/OHTLI_P4_Protocolo_pruebas_v1.docx`](pruebas/) (32 pruebas en 5 bloques) y [`pruebas/OHTLI_P4_Registro_pruebas_v2.xlsx`](pruebas/) |
| 4. Evidencias reproducibles | [`pruebas/evidencias/`](pruebas/evidencias/): capturas y `resultados.json` de la corrida v0.1 y de la regresión v0.2, pruebas manuales y revisión previa; script [`pruebas/e2e_ohtli.py`](pruebas/e2e_ohtli.py) |
| 5. Evaluación frente a los requerimientos | Artículo, Tablas IV a VI |
| 6. Análisis crítico | Artículo, sección VI y Tabla VII |
| 7. Artículo científico con ORCID y CVU | [`docs/P4/OHTLI_Articulo_cientifico_V3.docx`](docs/P4/) |
| 8. Defensa académica | Video del equipo (entrega del proyecto final) |

### Resultados en breve

| | v0.1 | v0.2 (regresión) |
|---|---|---|
| Pruebas automatizadas | 26 de 28 (INC-01, INC-02) | 28 de 28 |
| Revisión documental (bloque E) | 3 de 3 | sin cambios |

Alertas: 4 de 4 con el oráculo · historial: 42 de 42 cambios con usuario y fecha · confidencialidad: ninguna fuga en 8 cuentas · 360 px sin desplazamiento horizontal · incremento mínimo: 19 de 25 elementos verificados. Tiempos de registro (RNF-05): pendiente, no se estima. Detalle en [`pruebas/README.md`](pruebas/README.md).

## Cómo ejecutar

**Prototipo.** Descargar [`prototipo/index.html`](prototipo/index.html) y abrirlo en un navegador (se probó en Google Chrome, en computadora y en teléfono). No requiere instalación ni servidor. Antes de cada recorrido, usar **Restablecer datos sintéticos**; la fecha simulada es el 18/11/2026.

**Pruebas automatizadas.** Desde la carpeta `pruebas/`:

```bash
pip install playwright && python -m playwright install chromium
python e2e_ohtli.py ../prototipo/index.html salida v0.2
```

## Estructura del repositorio

```
.
├── README.md
├── docs/
│   ├── P2/                    Requerimientos V4 y anexos B a E (Excel con datos sintéticos, oráculo y escenarios)
│   ├── P3/                    Documento de diseño (Word y PDF, formato IEEE)
│   ├── P4/                    Artículo científico (Word, formato IEEE)
│   └── control-de-cambios.md  Ajustes de P3 respecto a P2 V4 (CC-01 a CC-14)
├── diagramas/
│   ├── src/                   Código PlantUML (.puml) de D01 a D08b
│   └── export/                Diagramas exportados (se agregan con el expediente)
├── adr/                       Registros de decisiones arquitectónicas (ADR-01 a ADR-06)
├── prototipo/                 Prototipo navegable v0.2 (HTML autocontenido) y versión probada v0.1
└── pruebas/                   Protocolo, registro de ejecución, script y evidencias de P4
```

## Diagramas de diseño (P3)

| ID | Diagrama | Vista (modelo 4+1) |
|---|---|---|
| D01 | [Casos de uso](diagramas/src/D01_casos_de_uso.puml) | Escenarios |
| D02 | [Clases del dominio](diagramas/src/D02_clases_dominio.puml) | Lógica |
| D03 | [Máquina de estados de la canalización](diagramas/src/D03_estados_canalizacion.puml) | Lógica |
| D04 | [Actividad con carriles](diagramas/src/D04_actividad_canalizacion.puml) | Procesos |
| D05 | [Secuencia: cambio de estado](diagramas/src/D05_secuencia_cambio_estado.puml) | Procesos |
| D06 | [Componentes](diagramas/src/D06_componentes.puml) | Desarrollo |
| D07 | [Despliegue](diagramas/src/D07_despliegue.puml) | Física |
| D08 | [Modelo físico completo](diagramas/src/D08_modelo_fisico.puml) (referencia) | Física |
| D08a | [Modelo físico, parte 1: usuarios, grupos y seguimiento](diagramas/src/D08a_modelo_fisico_usuarios_seguimiento.puml) | Física |
| D08b | [Modelo físico, parte 2: canalización y auditoría](diagramas/src/D08b_modelo_fisico_canalizacion_auditoria.puml) | Física |

Los diagramas se compilan con [PlantUML](https://plantuml.com), en el servidor web o con la extensión PlantUML de VS Code (exportar a SVG).

## Decisiones arquitectónicas

Resumen en [`adr/README.md`](adr/README.md). La decisión principal (ADR-01) es construir OHTLI como **aplicación web adaptable con Django y PostgreSQL en un servidor institucional**, elegida entre seis alternativas con siete criterios ponderados (93 % del puntaje). Las reglas críticas se diseñaron para cumplirse en la base de datos además de en la aplicación: control de acceso por roles con seguridad por filas, transiciones validadas contra la tabla de estados y bitácora de solo inserción.

## Prototipo navegable

[`prototipo/index.html`](prototipo/index.html) es un modelo navegable construido a partir de D01 a D05, con los datos sintéticos del Anexo E de P2. Se abre en cualquier navegador; incluye ocho cuentas de prueba (tres tutores, dos áreas de apoyo, jefatura, coordinación y administrador) y un botón para restablecer los datos. Ver [`prototipo/README.md`](prototipo/README.md).

## Uso de inteligencia artificial

Se usó IA generativa como apoyo: Claude (Anthropic) en la redacción de borradores, el código de los diagramas, el prototipo y el script de pruebas; ChatGPT (OpenAI) en una revisión preliminar de la lógica del prototipo. Las decisiones, la validación y la responsabilidad del contenido son del equipo.
