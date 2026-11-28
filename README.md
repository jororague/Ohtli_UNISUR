# OHTLI · Sistema Integral de Tutoría y Acompañamiento Estudiantil

*Acompañamos tu trayectoria universitaria.*

OHTLI es un sistema de información para el **seguimiento tutorial y la canalización** de estudiantes del Instituto Tecnológico Superior de Coatzacoalcos (ITESCO). Complementa, sin sustituirlo, al Sistema de Gestión Escolar Administrativa (SIGEA): el módulo de tutoría de SIGEA tiene nueve opciones, de las cuales solo dos están desarrolladas, y no contempla el seguimiento de las canalizaciones de los tutorados hacia el área de psicología y otras áreas de apoyo.

Expediente digital del proyecto integrador del **Seminario de Análisis y Diseño de Sistemas**, Doctorado en Sistemas Computacionales, Universidad del Sur (UNISUR).

| | |
|---|---|
| **Equipo** | Patricia Guadalupe Gamboa Rodríguez · José Roberto Ramírez Guerrero · Luis Alberto Robles Anastasio |
| **Asesor académico** | Dr. José Alejandro Concha Uicab |
| **Estado** | Proyecto final: expediente digital, artículo científico y video de la exposición |
| **Video** | [Exposición del proyecto (YouTube)](VIDEO.md) |

> **Alcance.** OHTLI se entrega como **diseño** (P3) y como **prototipo navegable** (P4). No es un sistema construido ni en operación. Todos los datos de prueba son **sintéticos** (números de control con prefijo `SIN`) y no corresponden a personas reales.

## Expediente digital

| Carpeta | Contenido |
|---|---|
| **[1. Fundamentación](1_Fundamentacion/)** | |
| 1.1 Protocolo de investigación | [P1, versión 2.0 (PDF)](1_Fundamentacion/1.1_Protocolo_de_investigacion/) |
| 1.2 Matriz bibliográfica | [Matriz y protocolo de búsqueda (Excel)](1_Fundamentacion/1.2_Matriz_bibliografica/) |
| **[2. Análisis de requerimientos](2_Analisis_de_requerimientos/)** | |
| 2.1 Especificación de requerimientos | [P2, versión 4: Word, PDF unido de 46 páginas y anexos B a E](2_Analisis_de_requerimientos/2.1_Especificacion_de_requerimientos/) |
| 2.2 Instrumentos de recolección | [Anexo A: consentimiento, guía de entrevista, cuestionario, ficha documental y registro de observación](2_Analisis_de_requerimientos/2.2_Instrumentos_de_recoleccion/) |
| 2.3 Datos anonimizados | [Cuestionario anónimo y conjunto sintético con resultados esperados](2_Analisis_de_requerimientos/2.3_Datos_anonimizados/) |
| 2.4 Matriz de trazabilidad | [Catálogo de requerimientos y matriz problema–objetivo–evidencia–requerimiento–caso de prueba](2_Analisis_de_requerimientos/2.4_Matriz_de_trazabilidad/) |
| **[3. Diseño del sistema](3_Diseno_del_sistema/)** | |
| 3.1 Documento de diseño | [P3, versión 3 (Word y PDF, formato IEEE)](3_Diseno_del_sistema/3.1_Documento_de_diseno/) |
| 3.2 Modelos editables | [PlantUML de D01 a D08b y diagramas exportados](3_Diseno_del_sistema/3.2_Modelos_editables/) |
| 3.3 Decisiones arquitectónicas | [ADR-01 a ADR-06 y control de cambios de P3](3_Diseno_del_sistema/3.3_Decisiones_arquitectonicas/) |
| **[4. Implementación y validación](4_Implementacion_y_validacion/)** | |
| 4.1 Código fuente | [Prototipo v0.2, versión probada v0.1 y script de pruebas](4_Implementacion_y_validacion/4.1_Codigo_fuente/) |
| 4.2 Evidencias de pruebas | [Protocolo, registro de ejecución, capturas, resultados y pruebas manuales](4_Implementacion_y_validacion/4.2_Evidencias_de_pruebas/) |
| 4.3 Informe de validación | [Informe v1.1 (Word y PDF)](4_Implementacion_y_validacion/4.3_Informe_de_validacion/) |
| 4.4 Documentación técnica | [Instalación, configuración, ejecución y mantenimiento](4_Implementacion_y_validacion/4.4_Documentacion_tecnica/README.md) |
| **[5. Artículo científico](5_Articulo_cientifico/)** | |
| 5.1 Artículo final (PDF) | [OHTLI_Articulo_cientifico_V4.1.pdf](5_Articulo_cientifico/5.1_Articulo_PDF/) |
| 5.2 Archivo fuente | [OHTLI_Articulo_cientifico_V4.1.docx](5_Articulo_cientifico/5.2_Archivo_fuente/) |
| 5.3 Referencias | [Lista IEEE y BibTeX](5_Articulo_cientifico/5.3_Referencias/) |

Versiones vigentes y registro de cambios: [`VERSIONES.md`](VERSIONES.md).

## Resultados en breve

| | v0.1 | v0.2 (regresión) |
|---|---|---|
| Pruebas automatizadas | 26 de 28 (INC-01, INC-02) | 28 de 28 |
| Revisión documental (bloque E) | 3 de 3 | sin cambios |

Alertas: 4 de 4 con el oráculo · historial: 42 de 42 cambios con usuario y fecha · confidencialidad: ninguna fuga en 8 cuentas · 360 px sin desplazamiento horizontal · incremento mínimo: 19 de 25 elementos verificados. Tiempos de registro (RNF-05): pendiente, no se estima. Detalle en el [informe de validación](4_Implementacion_y_validacion/4.3_Informe_de_validacion/).

## Cómo ejecutar

**Prototipo.** Descargar [`index.html`](4_Implementacion_y_validacion/4.1_Codigo_fuente/prototipo/index.html) y abrirlo en un navegador (se probó en Google Chrome, en computadora y en teléfono). No requiere instalación ni servidor. Antes de cada recorrido, usar **Restablecer datos sintéticos**; la fecha simulada es el 18/11/2026.

**Pruebas automatizadas.** Desde `4_Implementacion_y_validacion/4.1_Codigo_fuente/pruebas_automatizadas/`:

```bash
pip install playwright && python -m playwright install chromium
python e2e_ohtli.py ../prototipo/index.html salida v0.2
```

Más detalle en la [documentación técnica](4_Implementacion_y_validacion/4.4_Documentacion_tecnica/README.md).

## Decisiones arquitectónicas

La decisión principal ([ADR-01](3_Diseno_del_sistema/3.3_Decisiones_arquitectonicas/ADR-01-tecnologia-django-postgresql.md)) es construir OHTLI como **aplicación web adaptable con Django y PostgreSQL en un servidor institucional**, elegida entre seis alternativas con siete criterios ponderados (93 % del puntaje). Las reglas críticas se diseñaron para cumplirse en la base de datos además de en la aplicación: control de acceso por roles con seguridad por filas, transiciones validadas contra la tabla de estados y bitácora de solo inserción. Resumen en [`3.3_Decisiones_arquitectonicas`](3_Diseno_del_sistema/3.3_Decisiones_arquitectonicas/README.md).

## Protección de la información

Los datos de prueba son sintéticos y están etiquetados. El cuestionario a tutores fue anónimo y con consentimiento; las notas de la entrevista omiten el nombre de la informante. El expediente no incluye datos personales de estudiantes ni los documentos con datos personales de los integrantes.

## Uso de inteligencia artificial

Se usó IA generativa como apoyo: Claude (Anthropic) en la redacción de borradores, el código de los diagramas, el prototipo, el script de pruebas y la compilación del informe de validación; ChatGPT (OpenAI) en una revisión preliminar de la lógica del prototipo. Las decisiones, la validación y la responsabilidad del contenido son del equipo.
