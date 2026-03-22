# Patada Arcade

Juego arcade mobile de punteria y reflejos. Toca objetivos en movimiento, encadena combos y desbloquea skins.

## Probar en navegador (inmediato)

```bash
cd kick-arcade
npx serve www -p 8080
```

Abrir http://localhost:8080 en el cel (misma WiFi) o en Chrome con DevTools mobile.

## Compilar APK para Android

### Requisitos
- Node.js 18+
- Android Studio instalado (con SDK 33+)
- Java 17+

### Pasos

```bash
# 1. Instalar dependencias
npm install

# 2. Agregar plataforma Android
npx cap add android

# 3. Sincronizar
npx cap sync

# 4. Opcion A: Abrir en Android Studio y compilar desde ahi
npx cap open android

# 4. Opcion B: Compilar APK desde terminal
cd android
./gradlew assembleDebug
```

El APK queda en: `android/app/build/outputs/apk/debug/app-debug.apk`

### Instalar en celular

1. Copiar el APK al celular (cable USB, Drive, Telegram, etc.)
2. En el celular: Ajustes > Seguridad > Permitir instalar de fuentes desconocidas
3. Abrir el APK e instalar

## Gameplay

- **Rojo** = Normal (+100 pts)
- **Azul** = Rapido (+250 pts)
- **Dorado** = Bonus (+500 pts)
- **Rojo con X** = Falso (-300 pts, pierdes vida!)
- **Combos**: aciertos seguidos dan multiplicador
- **Power-ups**: camara lenta, precision perfecta, puntos x3
- **3 vidas** — no toques los falsos
- **Monedas** = puntaje/100, para comprar skins

## Stack

- Phaser 3 (rendering + game logic)
- Web Audio API (sonidos procedurales, sin archivos de audio)
- Assets procedurales (sin archivos de imagen)
- Capacitor (wrapper APK Android)
