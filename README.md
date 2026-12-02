# dependabot-demo

⚠️ **Repositorio de pruebas con dependencias vulnerables a propósito. NO USAR en ningún proyecto.**

Sirve únicamente para generar alertas de Dependabot y probar la API de triaje (`api-python`).

| Archivo | Para qué |
|---|---|
| `package.json` | Dependencias npm de producción (`lodash`, `minimist`) y de desarrollo (`handlebars`) → regla `DEV_DEPENDENCY` |
| `requirements.txt` | Dependencias Python de producción → positivos reales |
| `examples/requirements.txt` | Manifiesto fuera de producción → regla `NON_PRODUCTION_MANIFEST` |

