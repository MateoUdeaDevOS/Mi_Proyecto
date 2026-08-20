# Mi Proyecto - Expo

Proyecto React Native con Expo instalado y configurado.

## Instalación

Las dependencias ya han sido instaladas. Si necesitas reinstalar:

```bash
npm install
```

## Scripts Disponibles

### `npm start`
Inicia el servidor de desarrollo de Expo. Puedes:
- Abrir la app en un simulador de iOS (presiona `i`)
- Abrir la app en un emulador de Android (presiona `a`)
- Abrir la app en el navegador web (presiona `w`)

### `npm run android`
Inicia la app en un emulador de Android.

### `npm run ios`
Inicia la app en un simulador de iOS (solo en macOS).

### `npm run web`
Inicia la app en el navegador web.

## Estructura del Proyecto

- `App.js` - Componente raíz de la aplicación
- `app.json` - Configuración de Expo
- `package.json` - Dependencias y scripts

## Requerimientos

- Node.js 14.0 o superior
- npm o yarn

## Documentación

Para más información sobre Expo, visita: https://docs.expo.dev

## Solución de Problemas

Si encuentras problemas con las dependencias, intenta:

```bash
npm install --legacy-peer-deps
```

O limpia la caché de npm:

```bash
npm cache clean --force
npm install
```
