# Mundo 4399KM — Android / Capacitor

## Compilación automática

El repositorio incluye `.github/workflows/apk.yml`. En GitHub abre **Actions → Build APK → Run workflow**. Al terminar, descarga el artefacto **Mundo-4399KM-APK**.

El workflow instala Three.js y Pako, genera copias locales en `vendor/`, prepara `www/` sin copiar una carpeta dentro de sí misma, sincroniza Capacitor y compila `app-debug.apk`.

## Compilación local

Requisitos: Node.js 22, Java 21 y Android SDK configurado.

```bash
npm install
npm run vendor
npm run check
rm -rf www
mkdir -p www/vendor
cp index.html www/
cp -a css js data www/
cp vendor/three.min.js vendor/pako.min.js www/vendor/
npx cap add android   # solo la primera vez
npx cap sync android
cd android
./gradlew assembleDebug
```

## Nota sobre el contenido

La base geográfica, los datos históricos, las ciudades y los sistemas existentes se mantienen. La ampliación naval añade identificación nominal de contactos y un panel de radar/flota que opera sobre los buques activos del mundo: reclutamiento y órdenes de seguir, escoltar, mantener posición y patrullar. Los buques reclutados consumen combustible y sus órdenes alteran su movimiento en el mundo.

La compilación de GitHub Actions demuestra que el APK se construyó; no equivale a una prueba en un dispositivo Android físico. Para validar el renderizado final en un teléfono hay que instalar el artefacto generado.
