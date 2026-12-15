<p align="center">
  <img src="./assets/banner.svg" alt="OwnLog v1.2.19 — Finanzas personales offline-first para Android" width="100%" />
</p>

<p align="center">
  <a href="https://www.android.com"><img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" /></a>
  <a href="https://reactnative.dev"><img src="https://img.shields.io/badge/React_Native-0.81-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native 0.81" /></a>
  <a href="https://expo.dev"><img src="https://img.shields.io/badge/Expo-SDK_54-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo SDK 54" /></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" /></a>
  <a href="https://www.sqlite.org/wal.html"><img src="https://img.shields.io/badge/SQLite-WAL-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite WAL" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge" alt="MIT License" /></a>
</p>

**OwnLog v1.2.19** es una app de finanzas personales **100% offline-first** para Android, diseñada para funcionar fluida en dispositivos de gama baja. Todos tus datos viven en SQLite local: sin servidores, sin cuentas y sin internet requerida.

## Funcionalidades

- **Transacciones y montos exactos**: ingresos y gastos almacenados como `INTEGER` (sin errores de punto flotante) con soft delete e índice parcial.
- **Transacciones recurrentes**: programación automática (`RecurringScheduler` + `computeNext` en UTC) para gastos e ingresos periódicos.
- **Presupuestos y categorías**: límites mensuales por categoría, 10 categorías predeterminadas y soporte para categorías personalizadas.
- **Reportes**: resúmenes, gráficos y estadísticas mensuales locales.
- **Navegación y UX**: `FloatingDock` con gesto swipe-up, **Quick Actions** para registrar gastos frecuentes en 1 tap y 3 temas (Claro, Oscuro, Púrpura).
- **Seguridad local**: PIN almacenado de forma segura (`expo-secure-store`) con **lockout exponencial** ante intentos fallidos y protección de captura de pantalla.
- **Respaldo y exportación**: `LocalBackupService` para backup/restore atómico local y exportación a **XLSX** con carga diferida (*lazy load*).

## Arquitectura

<p align="center">
  <img src="./assets/architecture.svg" alt="Arquitectura de OwnLog v1.2.19" width="100%" />
</p>

| Capa | Tecnología |
|---|---|
| UI y Routing | React Native `0.81.5`, Expo SDK `54`, `expo-router` `6.0`, NativeWind, Reanimated `4`, `FlatList` |
| Estado | `zustand` `5` con slices, actualizaciones optimistas + rollback e hidratación paralela |
| Persistencia | `expo-sqlite` `16` en modo `WAL`, migraciones `v1 -> v4`, `integrity_check` e índice parcial `WHERE is_deleted = 0` |
| Seguridad y Export | `expo-crypto`, `expo-secure-store`, `expo-screen-capture`, `xlsx` (lazy) |

## Descargar APK

1. Descarga el APK desde [GitHub Releases](https://github.com/Hunther4/OwnLog/releases).
2. En Android habilita **Ajustes → Seguridad → Instalar apps desconocidas** para tu navegador.
3. Abre el `.apk` e instala. No requiere conexión a internet.

## Compilar desde código fuente

No requiere variables de entorno.

```bash
git clone https://github.com/Hunther4/OwnLog.git
cd OwnLog
npm install

# Desarrollo con hot-reload en Android
npx expo run:android

# APK release local
cd android && ./gradlew assembleRelease
```

## Tests y Lint

```bash
npm test
npm run lint
```

## Licencia

[MIT](LICENSE)
