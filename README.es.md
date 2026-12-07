# Student Buddy — App móvil

[English](README.md) · **Español**

**Student Buddy** es una app de estudio pensada para Android: pegas un tema, lees una explicación sencilla generada por IA, haces un quiz de 5 preguntas tipo test y consultas tu historial y tus notas. Está hecha con Expo y React Native. La API está en [BackendStudentBuddy](https://github.com/Dage10/BackendStudentBuddy).

## Descargar APK
Prueba Student Buddy en tu dispositivo Android:
[Descargar APK](https://drive.google.com/drive/folders/1diT5K60Yppi5LTLNGEF3HpW372JCMUoz?usp=sharing)

## Capturas de pantalla

<p align="center">
  <a href="screenshots/landing.jpg"><img src="screenshots/landing.jpg" width="160" alt="Landing screen"></a>
  <a href="screenshots/Home.jpg"><img src="screenshots/Home.jpg" width="160" alt="Home screen"></a>
  <a href="screenshots/SignIn.jpg"><img src="screenshots/SignIn.jpg" width="160" alt="Sign-in screen"></a>
  <a href="screenshots/SignIn_Error.jpg"><img src="screenshots/SignIn_Error.jpg" width="160" alt="Sign-in error"></a><br>
  <a href="screenshots/SignUp.jpg"><img src="screenshots/SignUp.jpg" width="160" alt="Sign-up screen"></a>
  <a href="screenshots/SignUp_Error.jpg"><img src="screenshots/SignUp_Error.jpg" width="160" alt="Sign-up error"></a>
  <a href="screenshots/Study.jpg"><img src="screenshots/Study.jpg" width="160" alt="Study screen"></a>
  <a href="screenshots/History.jpg"><img src="screenshots/History.jpg" width="160" alt="History screen"></a><br>
  <a href="screenshots/History_No_Sessions.jpg"><img src="screenshots/History_No_Sessions.jpg" width="160" alt="Empty history"></a>
  <a href="screenshots/HistoryDetail.jpg"><img src="screenshots/HistoryDetail.jpg" width="160" alt="History detail"></a>
  <a href="screenshots/History_Detail_Completed_Quiz.jpg"><img src="screenshots/History_Detail_Completed_Quiz.jpg" width="160" alt="Completed quiz detail"></a>
  <a href="screenshots/History_Finished_Quiz.jpg"><img src="screenshots/History_Finished_Quiz.jpg" width="160" alt="Finished quiz"></a><br>
  <a href="screenshots/Quiz_Correct_Answer.jpg"><img src="screenshots/Quiz_Correct_Answer.jpg" width="160" alt="Correct answer"></a>
  <a href="screenshots/Quiz_Wrong_Answer.jpg"><img src="screenshots/Quiz_Wrong_Answer.jpg" width="160" alt="Wrong answer"></a>
  <a href="screenshots/QuizResult.jpg"><img src="screenshots/QuizResult.jpg" width="160" alt="Quiz result"></a>
  <a href="screenshots/DeleteAccount.jpg"><img src="screenshots/DeleteAccount.jpg" width="160" alt="Delete account"></a><br>
  <a href="screenshots/DeleteAccount_Incorrect_password.jpg"><img src="screenshots/DeleteAccount_Incorrect_password.jpg" width="160" alt="Incorrect password while deleting account"></a>
</p>

## Funcionalidades

- Registro, inicio y cierre de sesión, con la sesión guardada en el dispositivo.
- Pantalla de estudio: pegas un tema (hasta 2000 caracteres) y recibes una explicación.
- Quiz de una pregunta cada vez. El servidor revela la respuesta correcta solo después de contestar, y cada pregunta se contesta una vez.
- Historial con fechas y notas; puedes reabrir una sesión o continuar un quiz sin terminar.
- Borrado de la cuenta y de todos tus datos, confirmado con tu contraseña.

## Stack

| Área | Elección |
|---|---|
| Framework | Expo SDK 58, React Native 0.88, React 19, TypeScript |
| Navegación | Expo Router (por archivos, `Stack.Protected` para pantallas privadas) |
| Almacenamiento de la sesión | `expo-secure-store` (Keychain / Keystore) |
| Interfaz | Componentes base de React Native, `expo-linear-gradient`, `react-native-svg`, `react-native-safe-area-context` |
| Compilación | EAS Build (APK de Android) |

## Arquitectura

```
src/
├── app/                       solo pantallas y rutas
│   ├── _layout.tsx            layout raíz: SessionProvider y protección de rutas
│   ├── index.tsx              landing (Sign In / Sign Up)
│   ├── (auth)/                login y register (comparten AuthForm)
│   ├── (tabs)/                home, study, history (solo con sesión)
│   ├── quiz/[id].tsx          quiz y resultados
│   ├── history-detail/[id].tsx
│   └── delete-account.tsx
├── components/                interfaz reutilizable (AuthForm, Button, Card, Screen, iconos)
├── constants/layout.ts
└── lib/
    ├── api.ts                 una función request(), mensajes de error y llamadas a la API
    └── session.tsx            estado de sesión sobre SecureStore
```

Las pantallas dibujan la interfaz, `lib/` habla con el servidor y guarda la sesión, y `components/` reúne las piezas reutilizables. El servidor es la fuente de verdad para validar, calificar y comprobar permisos; la app nunca calcula nada que un usuario pudiera manipular.

## Primeros pasos

### Requisitos

- Node.js (LTS actual) y npm
- [Expo Go](https://expo.dev/go) en tu móvil, o un emulador de Android
- El backend en local o desplegado (mira su README)

### Instalar y ejecutar

```bash
npm ci
```

Crea un archivo `.env` (en `.gitignore`):

```bash
EXPO_PUBLIC_API_URL=http://<IP-local-de-tu-ordenador>:3001
```

Usa la IP de tu ordenador en la red local, no `localhost`: desde el móvil, `localhost` es el propio móvil. El móvil y el ordenador deben estar en la misma wifi.

```bash
npx expo start
```

Escanea el código QR con Expo Go. Comprueba que las dependencias encajan con el SDK con `npx expo-doctor` y corrige las diferencias con `npx expo install --fix`.

### Variables de entorno

| Variable | Descripción |
|---|---|
| `EXPO_PUBLIC_API_URL` | URL base del backend. Todo lo que empieza por `EXPO_PUBLIC_` queda dentro de la app y lo puede ver cualquiera, así que **nunca pongas secretos aquí**. En producción usa `https://` |

## Generar el APK de Android

```bash
npm install -g eas-cli
eas login
eas build --platform android --profile production
```

- El perfil `production` de `eas.json` genera un **APK** (`buildType: "apk"`) en lugar de un AAB, así que lo puedes instalar directamente.
- Haz que `EXPO_PUBLIC_API_URL` llegue al build (como variable de entorno de EAS) con la URL pública `https://` del backend. Un APK de release no admite `http://` sin cifrar.
- Descarga el APK desde la página del build de EAS e instálalo en tu móvil.

## Seguridad

- El token de sesión solo se guarda en `expo-secure-store`; los campos de contraseña van ocultos.
- La app no contiene credenciales del backend. La URL de la API y la configuración del cliente, incluido el ID del proyecto de EAS, son datos públicos.
- No hay `console.log` de tokens, contraseñas ni del texto del usuario.
- Las pantallas privadas se protegen con `Stack.Protected`. Es una comodidad de interfaz, no seguridad: el servidor comprueba cada petición.
- Cualquier `401` con token cierra la sesión en un solo sitio (`lib/api.ts`).
- Nunca se muestran errores del servidor; la app traduce los códigos de estado a sus propios mensajes.
- La pantalla de estudio avisa de que el texto se envía a Google (Gemini).
- Las dependencias se mantienen alineadas con el SDK de Expo y se revisan con `npm audit`.

## Privacidad

- El texto del tema se envía al backend, que lo manda a la API de Gemini de Google para generar el quiz. En el nivel gratuito, Google puede usarlo para mejorar sus productos.
- Tu cuenta y tus datos de estudio se guardan en el backend (Neon Postgres). Ve a **History → Delete account** para borrar tu cuenta, tus sesiones y tus resultados.
- Cerrar sesión borra el token del dispositivo pero no lo revoca en el servidor; caduca a los 7 días.

## Limitaciones conocidas

- Android es la plataforma probada; iOS y web no están probados.
- El backend funciona en un nivel gratuito: la primera petición tras un rato sin uso puede tardar.
- Pulsar «Finish» con preguntas sin contestar las cuenta como falladas.
- La app no tiene tests automáticos; los tests de seguridad están en el backend.

## Licencia

Este proyecto está bajo la [Licencia MIT](LICENSE).
