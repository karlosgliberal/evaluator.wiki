## Versiones:

- Node Version: v4.9.1
- Cordova CLI: 6.5.0
- Ionic CLI Version: 1.3.22
- Xcode version: Xcode 10.3 Build version 10G8
- ios-sim version: Not installed
- ios-deploy version: Not installed


## Generar:

0. NPM 4
1. Instalar node gyp (npm install -g node-gyp@3.6.3)
2. Instalar ionic (npm install -g ionic@1.3.22)
3. Instalar cordova (npm install -g cordova@6.5.0)
4. npm install
5. Instalar gulp (npm install -g gulp@3.9.0) y ejecutar gulp (gulp)
6. ionic platform add ios  
 6.1. Si falla por cookie.js en el global cordova->cordova-lib->request (`/Users/mikelros/.nvm/versions/node/v4.9.1/lib/node_modules/cordova/node_modules/cordova-lib/node_modules/request`) copiar y pegar en node_modules/tough-cookie la versión 2.3.4 (probablemente tendrás la última).  
 6.2. Revisar que el `<meta>` de viewport tenga viewport-fit=cover
7. ionic build ios --prod --release  
 7.1 Si falla por toLowerCase cambiar `device.availability.toLowerCase().indexOf('unavailable') < 0` por `device.isAvailable` en `platforms/ios/cordova/lib/list-emulator-build-targets`
8. Desde xcode archivar y generar el proyecto (revisar que esté marcado como legacy)
9. Android   
 9.1 ionic build android --prod --release  
 9.2 jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore keystore_olmix.jks android-release-unsigned.apk Olmix  
 9.3 $ANDROID_HOME/build-tools/28.0.3/zipalign -v 4 android-release-unsigned.apk android.apk  
