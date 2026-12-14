# ConvertiFácil

Aplicación Android independiente para conversiones y cálculos cotidianos. Está hecha con React, TypeScript, Vite y Capacitor 8; el `applicationId` de Android es `mx.convertifacil.app`.

## Incluye

- Longitud, temperatura, peso y masa, volumen, velocidad, tiempo, monedas y superficie.
- Conversión inmediata, intercambio de unidades, copiar y compartir resultados.
- Historial local con favoritos y precisión configurable.
- Calculadoras de IVA, descuentos, propinas, porcentajes y regla de tres directa.
- Tipos de cambio manuales para MXN, USD, EUR, GBP, CAD y JPY, con fecha por tasa.

La tasa inicial de `1 USD = 18 MXN` es solo un ejemplo ilustrativo. Las demás tasas deben capturarse. ConvertiFácil no consulta cotizaciones, no usa API ni backend y no requiere cuenta. Los ajustes y el historial se guardan localmente.

La aplicación no muestra anuncios ni integra suscripciones o compras dentro de la app. El precio de lanzamiento propuesto es un pago único de $29 MXN en Google Play.

## Desarrollo web

Requiere Node.js 22 o posterior.

```sh
npm ci
npm run dev
```

`npm run build` compila TypeScript y crea la versión web de producción en `dist/`.

## Android

```sh
npm ci
npm run android:open
```

Sincroniza la app web con Android usando `npm run android:sync`. Para generar el AAB de publicación, configura una llave propia en `android/keystore.properties` a partir de `android/keystore.properties.example` y ejecuta:

```sh
npm run android:aab
```

Para generar los tres archivos en `artifacts/` en un solo paso, usa `npm run android:artifacts`. No se incluye una llave de firma en el repositorio. Conserva `android/app/convertifacil-upload.jks` y `android/keystore.properties` en un respaldo seguro: los necesitarás para publicar actualizaciones firmadas con esta misma identidad.
