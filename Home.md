## Versiones:

- Node Version: v4.9.1
- Cordova CLI: 6.5.0
- Ionic CLI Version: 1.3.22
- Xcode version: Xcode 10.3 Build version 10G8
- ios-sim version: Not installed
- ios-deploy version: Not installed


## Generar:

0. NPM 4
0. Instalar node gyp (npm install -g node-gyp@3.6.3)
1. Instalar ionic (npm install -g ionic@1.3.22)
2. Instalar cordova (npm install -g cordova@6.5.0)
3. npm install
4. Instalar gulp (npm install -g gulp@3.9.0) y ejecutar gulp (gulp)
5. ionic platform add ios  
 5.1. Si falla por cookie.js en el global cordova->cordova-lib->request (`/Users/mikelros/.nvm/versions/node/v4.9.1/lib/node_modules/cordova/node_modules/cordova-lib/node_modules/request`) copiar y pegar en node_modules/tough-cookie la versión 2.3.4 (probablemente tendrás la última).  
 5.2. Revisar que el `<meta>` de viewport tenga viewport-fit=cover
6. ionic build ios --prod --release  
 6.1 Si falla por toLowerCase cambiar `device.availability.toLowerCase().indexOf('unavailable') < 0` por `device.isAvailable` en `platforms/ios/cordova/lib/list-emulator-build-targets`
7. Desde xcode archivar y generar el proyecto (revisar que esté marcado como legacy)
8. Android   
 8.1 ionic build android --prod --release  
 8.2 jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore keystore_olmix.jks android-release-unsigned.apk Olmix  
 8.3 $ANDROID_HOME/build-tools/28.0.3/zipalign -v 4 android-release-unsigned.apk android.apk  
