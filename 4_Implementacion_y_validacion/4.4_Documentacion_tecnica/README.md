# Documentación técnica del prototipo OHTLI (v0.2)

## Qué es

Un prototipo navegable del **incremento mínimo** de OHTLI (seguimiento tutorial y canalización). Materializa los modelos D01 a D05 de P3: casos de uso, clases, máquina de estados (Tabla VI de P2), actividad y secuencia del cambio de estado. Verifica el **comportamiento** del diseño; no es el sistema construido con la tecnología objetivo (Django con PostgreSQL, ver [ADR-01](../../3_Diseno_del_sistema/3.3_Decisiones_arquitectonicas/ADR-01-tecnologia-django-postgresql.md)).

## Componentes y dependencias

| Componente | Ubicación | Dependencias |
|---|---|---|
| Prototipo v0.2 | [`4.1_Codigo_fuente/prototipo/index.html`](../4.1_Codigo_fuente/prototipo/index.html) | Ninguna. HTML y JavaScript en un solo archivo; las tipografías se cargan de Google Fonts y, sin conexión, se usan las del sistema |
| Versión probada v0.1 | [`4.1_Codigo_fuente/prototipo/versiones/`](../4.1_Codigo_fuente/prototipo/versiones/) y etiqueta [`v0.1-pruebas`](https://github.com/jororague/Ohtli_UNISUR/releases/tag/v0.1-pruebas) | Ninguna |
| Script de pruebas | [`4.1_Codigo_fuente/pruebas_automatizadas/e2e_ohtli.py`](../4.1_Codigo_fuente/pruebas_automatizadas/e2e_ohtli.py) | Python 3 y Playwright; Google Chrome o el Chromium de Playwright |

Dentro de `index.html`, la **lógica del dominio** (objeto `OHTLI`) está separada de la interfaz: la Tabla VI se guarda como datos (`TRANSICIONES`) y una sola función, `cambiarEstado()`, valida cada cambio y escribe el historial y la bitácora. Los datos sintéticos del Anexo E de P2 V4 están en la constante `DATA`.

## Instalación y ejecución

1. Descargar `index.html` y abrirlo en un navegador (se probó en Google Chrome, en computadora y en teléfono). No requiere instalación ni servidor.
2. En la pantalla de entrada, usar **Restablecer datos sintéticos** antes de cada recorrido.
3. Elegir una cuenta de prueba. Las cuentas no usan contraseña.

| Cuenta | Rol |
|---|---|
| T01, T02, T03 | Tutor (grupos ISC 1A, IIND 1B, IGE 1C) |
| APOYO-PSI | Área de apoyo: Psicología |
| APOYO-DA | Área de apoyo: Desarrollo Académico |
| JEF_CARRERA | Jefatura de carrera |
| COORD | Coordinación de tutoría |
| ADMIN | Administrador |

**Configuración.** La fecha simulada del sistema es el 18/11/2026 (`FECHA_REF`) y el umbral de alertas es N = 5 días hábiles (`N_ALERTA`, RN-07). Los datos se guardan en el almacenamiento local del navegador; cada navegador tiene los suyos. La sesión se cierra tras 15 minutos sin actividad.

## Pruebas automatizadas

Desde `4.1_Codigo_fuente/pruebas_automatizadas/`:

```bash
pip install playwright && python -m playwright install chromium
python e2e_ohtli.py ../prototipo/index.html salida v0.2
```

El script usa `/usr/bin/google-chrome`; para usar el Chromium de Playwright, quite el argumento `executable_path`. Guarda capturas y `resultados.json` en la carpeta de salida. Protocolo, registro y evidencias: [`4.2_Evidencias_de_pruebas`](../4.2_Evidencias_de_pruebas/README.md). Resultados e interpretación: [`4.3_Informe_de_validacion`](../4.3_Informe_de_validacion/).

## Mantenimiento

- Los cambios al prototipo se registran como versión nueva (v0.1 → v0.2) y se vuelven a probar con el script completo como regresión.
- Las reglas de transición se cambian solo en `TRANSICIONES`, y deben coincidir con la Tabla VI de P2 y con D03.
- Para restaurar el estado inicial basta el botón de restablecer; no hay base de datos que respaldar.

## Limitaciones conocidas

No implementa hash de contraseñas, HTTPS, seguridad por filas en la base de datos, rendimiento ni exportación a PDF: esos puntos dependen de la construcción con Django y PostgreSQL y se declaran en P3 y P4. Las funciones del segundo y tercer incremento se muestran, pero el prototipo las rechaza o las presenta solo para validar el diseño.
