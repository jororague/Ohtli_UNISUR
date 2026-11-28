# Control de versiones del expediente

Versión vigente de cada documento y dónde se registran sus cambios. Las versiones anteriores se conservan en el historial de Git del repositorio y en las entregas de la plataforma.

| Carpeta | Documento | Versión vigente | Cambios importantes y dónde se registran |
|---|---|---|---|
| 1.1 | Fundamentación (P1, protocolo de investigación) | 2.0 | Atiende las observaciones del asesor a la versión 1.0 (13/11/2026); tabla de control de cambios al inicio del documento. Calificación final 15/15 |
| 1.2 | Matriz bibliográfica | V1 | Hojas «Matriz bibliográfica» y «Protocolo de búsqueda» |
| 2.1 | Especificación de requerimientos (P2) | 4 (23/11/2026) | Atiende la segunda retroalimentación del asesor; control de cambios en el Anexo H del PDF. Word, PDF unido de 46 páginas y libro de anexos B a E |
| 2.2 | Instrumentos de recolección (Anexo A) | 1.0 | Sin cambios desde P2 |
| 2.3 y 2.4 | Datos anonimizados y matriz de trazabilidad | Igual que P2 V4 | Hojas tomadas sin cambios del libro de anexos de P2 V4 |
| 3.1 | Documento de diseño (P3) | 3 | Agrega D08a y D08b; ajustes respecto a P2 V4 en [`control-de-cambios-P3.md`](3_Diseno_del_sistema/3.3_Decisiones_arquitectonicas/control-de-cambios-P3.md) (CC-01 a CC-14) |
| 3.3 | Registros de decisiones (ADR) | ADR-01 a ADR-06, aceptados | Un ADR aceptado no se edita; si una decisión cambia, se escribe uno nuevo (ADR-06 cambia RNF-07) |
| 4.1 | Prototipo navegable | v0.2 | v0.1 (etiqueta `v0.1-pruebas`) es la versión probada; v0.2 corrige INC-01 (observación obligatoria en cada cambio de estado) e INC-02 (el informe lista las sesiones con sus asistentes) |
| 4.2 | Protocolo de pruebas | 1.0 (26/11/2026) | Sin cambios; la desviación en la ejecución se documenta en el registro y en el informe |
| 4.2 | Registro de ejecución | v2 | Sustituye al registro v1 del 26/11/2026; agrega la corrida automatizada sobre v0.1 y la regresión sobre v0.2 |
| 4.3 | Informe de validación | 1.1 (28/11/2026) | 1.0: primera versión; compila el protocolo, el registro y las evidencias. 1.1: agrega los enlaces al repositorio en GitHub y al video de la exposición |
| 5 | Artículo científico | V4.1 | V2: corrige una referencia cruzada (Tabla III), agrega el DOI de Slade y Prinsloo y aclara el conteo de elementos verificados. V3: agrega la referencia de Caulfield sobre Course Signals, la justificación del ambiente y el lenguaje del prototipo, el párrafo «Alcance de la evaluación», la Tabla VII y las instrucciones de ejecución. V4 (equipo): mejora la distribución, sustituye «Tabla VI de P2» por «tabla de transiciones de P2 [2]» y amplía el pie de la Fig. 1. V4.1: sustituye la tabla de autores por una línea por autor con correo, ORCID y CVU-TecNM, y deja rutas del repositorio válidas en cualquier estructura. El PDF se generó a partir del Word |

Datos: todos los datos de prueba son sintéticos (prefijo SIN, semilla 20261118) y están etiquetados como tales. Las respuestas del cuestionario son anónimas. Los documentos con datos personales de los integrantes (CURP, RFC, fecha de nacimiento) no forman parte del expediente.
