# Nieves 2048

El juego 2048 con sabores de nieve de Dolores Hidalgo, de Vainilla hasta ¡Independencia!.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé "Nieves 2048", el 2048 de toda la vida pero con sabores de nieve de Dolores Hidalgo: la ficha 2 es Vainilla y la 2048 es "¡Independencia!". La lógica se armó con TDD, empezando por una sola fila (compactar, fusionar y mover), luego la cuadrícula de 4x4, los cuatro movimientos, las fichas nuevas al azar y la detección de victoria o de que ya no hay movimientos.

`MotorJuego` junta todo (puntaje, estado y fichas nuevas) y la pantalla solo dibuja y manda las direcciones, sin decidir qué pasa cuando dos fichas chocan. Cada sabor tiene su degradado y las fichas aparecen con animación. La app no usa paquetes externos.

## Estructura del proyecto

```text
nieves_2048/
  lib/
    main.dart
  lib/logica/
    direccion.dart  estado_juego.dart  grid.dart  grid.dart  grid.dart  grid.dart  grid.dart  grid.dart  motor_2048.dart  motor_2048.dart  motor_2048.dart  motor_juego.dart
  lib/presentation/
    juego_screen.dart
  test/
    grid_test.dart  grid_test.dart  grid_test.dart  grid_test.dart  grid_test.dart  grid_test.dart  motor_2048_test.dart  motor_2048_test.dart  motor_2048_test.dart  motor_juego_test.dart  motor_juego_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app. El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
flutter create .
flutter pub get
flutter test
flutter run
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

Esta app no usa plugins ni servicios externos, así que con la plataforma que genera `flutter create .` alcanza para correrla en el teléfono. No hace falta tocar el manifiesto.

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Tablero a mitad de partida" width="240">
<img src="capturas/app/app_2.jpg" alt="Fin de la partida" width="240">
<img src="capturas/app/app_3.jpg" alt="Partida recién iniciada" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 1. Compactar una fila (quitar los huecos)

**Código:** `lib/logica/motor_2048.dart`

**Pruebas:** `test/motor_2048_test.dart`

```bash
flutter test test/motor_2048_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 1 en rojo](capturas/fases/fase_01_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 1 en verde](capturas/fases/fase_01_verde.png)

### Ronda 2. Fusionar pares adyacentes iguales

**Código:** `lib/logica/motor_2048.dart`

**Pruebas:** `test/motor_2048_test.dart`

```bash
flutter test test/motor_2048_test.dart
```

### Ronda 3. Mover una fila completa hacia la izquierda

**Código:** `lib/logica/motor_2048.dart`

**Pruebas:** `test/motor_2048_test.dart`

```bash
flutter test test/motor_2048_test.dart
```

### Ronda 4. Mover la cuadrícula completa hacia la izquierda

**Código:** `lib/logica/grid.dart`

**Pruebas:** `test/grid_test.dart`

```bash
flutter test test/grid_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 4 en rojo](capturas/fases/fase_04_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 4 en verde](capturas/fases/fase_04_verde.png)

### Ronda 5. Mover hacia la derecha (reutilizando la lógica base)

**Código:** `lib/logica/grid.dart`

**Pruebas:** `test/grid_test.dart`

```bash
flutter test test/grid_test.dart
```

### Ronda 6. Mover arriba y abajo (transponer la cuadrícula)

**Código:** `lib/logica/grid.dart`

**Pruebas:** `test/grid_test.dart`

```bash
flutter test test/grid_test.dart
```

### Ronda 7. Agregar una ficha nueva al azar

**Código:** `lib/logica/grid.dart`

**Pruebas:** `test/grid_test.dart`

```bash
flutter test test/grid_test.dart
```

### Ronda 8. Detectar si ya no hay movimientos posibles

**Código:** `lib/logica/grid.dart`

**Pruebas:** `test/grid_test.dart`

```bash
flutter test test/grid_test.dart
```

### Ronda 9. Detectar la victoria

**Código:** `lib/logica/grid.dart`

**Pruebas:** `test/grid_test.dart`

```bash
flutter test test/grid_test.dart
```

### Ronda 10. MotorJuego: integrar todo (puntaje, turnos, victoria/derrota)

**Código:** `lib/logica/direccion.dart`, `lib/logica/estado_juego.dart`, `lib/logica/motor_juego.dart`

**Pruebas:** `test/motor_juego_test.dart`

```bash
flutter test test/motor_juego_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 10 en rojo](capturas/fases/fase_10_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 10 en verde](capturas/fases/fase_10_verde.png)

### Ronda 11. Prueba de integración: una partida completa

**Pruebas:** `test/motor_juego_test.dart`

```bash
flutter test test/motor_juego_test.dart
```

### Ronda 12. La interfaz gráfica: degradados de color y animaciones

**Código:** `lib/presentation/juego_screen.dart`, `lib/main.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Suite completa en verde

Al terminar todas las rondas corrí `flutter test` sobre el proyecto completo y pasaron todas las pruebas.

![Suite de pruebas completa en verde, con el nombre del autor](capturas/flutter_test_final.png)

![Todas las pruebas en verde, corridas con --concurrency=1](capturas/fases/fase_final_verde.png)

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
