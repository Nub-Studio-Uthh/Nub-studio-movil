# Liberación y despliegue continuo — NUB Studio (app móvil)

Este documento explica cómo una versión de la app pasa del repositorio a Google Play: qué
herramientas se usan, qué hace cada archivo y secreto de configuración, cómo se relacionan los
entornos con los perfiles de EAS y las pistas de Play, y el paso a paso que se siguió en la
1.1.0. Issue #156.

Las pruebas de cada etapa del pipeline se explican en [pruebas/pipelines.md](./pruebas/pipelines.md);
las ramas y el versionado, en [branching-strategy.md](./branching-strategy.md).

---

## 1. Flujo de una versión

```
 feature/* · fix/* · docs/*
          │  PR + ci.yml (01 · 08 · 02 · Build) + 1 aprobación
          ▼
       develop ──────────────────────────────────────────────┐
          │  se crea release/x.y.z                            │
          ▼                                                   │
   release/x.y.z  (version en app.json y package.json,        │
          │        notas en CHANGELOG.md)                     │
          │  push ─> release.yml                              │
          │          04 Regresión ─┬─> 03 Integración         │
          │                        ├─> 05 Rendimiento         │
          │                        └─> 07 Aceptación (E2E)    │
          │                                 └─> 07 Build UAT ─┼─> EAS Build, perfil preview
          │                                                   │   APK en expo.dev (prueba manual)
          │  PR release/x.y.z ─> main  (ci.yml + 1 aprobación)│
          ▼                                                   │
         main ── tag vX.Y.Z                                   │
          │                                                   │
          │  push ─> release.yml: 04 · 03 · 05 · 07 en verde  │
          │  ─> job "Despliegue a Google Play" (#155)         │
          │     eas build --profile production --auto-submit  │
          │     AAB firmado, versionCode + 1                  │
          ▼                                                   │
   Google Play Console                                        │
     Prueba interna  (la sube EAS Submit, automático)         │
       └─> Prueba cerrada (alpha) ─> revisión ─> testers      │
             (a mano en Play Console)                         │
     Producción (1.1.0 publicada el 30/11/2026, a mano)       │
                                                              │
   PR release/x.y.z ─> develop  (cierra el release) ◀─────────┘
```

| Paso | Dónde | Automático | Resultado |
| --- | --- | --- | --- |
| Integrar cambios a `develop` | GitHub (PR) | `ci.yml` | Código revisado y probado |
| Crear `release/x.y.z` | Git | No | Versión congelada para probar |
| Pipeline de release | GitHub Actions (`release.yml`) | Sí, al subir la rama | Pruebas 04, 03, 05 y 07 en verde |
| Build UAT | EAS Build, perfil `preview` | Sí, job 07 del pipeline | APK en expo.dev para la prueba manual |
| Integrar a `main` y etiquetar | GitHub (PR) y Git | No | `main` = versión publicada; tag `vX.Y.Z` |
| Build de producción | EAS Build, perfil `production` | **Sí**, job "Despliegue a Google Play" al integrar a `main` (#155) | AAB firmado con `versionCode` nuevo |
| Envío a Play | EAS Submit | **Sí**, al terminar el build (#155) | Versión en la pista **Prueba interna** |
| Promover a prueba cerrada y producción | Play Console | No (decisión del equipo) | Versión para testers y, después, para el público |
| Regresar el release a `develop` | GitHub (PR) | No | `develop` con la versión y el CHANGELOG |

---

## 2. Herramientas y por qué se eligieron

| Herramienta | Para qué se usa | Por qué |
| --- | --- | --- |
| **EAS Build** (Expo Application Services) | Compilar el APK de prueba y el AAB de Play en la nube | Es la herramienta oficial de Expo SDK 57, el SDK de la app. Compila sin Android Studio ni Gradle local, siempre en una máquina limpia, y guarda la llave de firma (keystore) en Expo, así no vive en ninguna laptop ni en el repositorio. |
| **EAS Submit** | Enviar el AAB a Google Play | Viene con EAS y usa la API de Google Play con una cuenta de servicio. Sube el AAB a la prueba interna sin entrar a Play Console (#155). |
| **GitHub Actions** | Correr las pruebas y lanzar el build UAT | El repositorio ya vive en GitHub, las reglas de rama exigen sus checks y no requiere otro servicio. |
| **Google Play Console** | Distribuir la app a testers y, después, a producción | Es la tienda objetivo del proyecto. Con **Play App Signing**, Google vuelve a firmar el AAB con su propia llave; la llave de EAS solo sirve como llave de subida. |

Alternativas descartadas: compilar con Gradle en la laptop (depende de cada máquina y expone la
llave de firma), y servicios como Codemagic o Bitrise (otra cuenta y otra configuración para lo
mismo que EAS ya hace con Expo).

---

## 3. Elementos de configuración

### 3.1 Archivos del repositorio

| Elemento | Qué define | Relación con la liberación |
| --- | --- | --- |
| `eas.json` → `cli.appVersionSource: "remote"` | El `versionCode` de Android lo guarda EAS, no el repositorio | No hay que editar el `versionCode` a mano ni puede chocar entre ramas. |
| `eas.json` → perfil `preview` | Entorno `preview`, `distribution: internal`, `buildType: apk` | APK que se instala desde el enlace de expo.dev. Lo usa el build UAT. **No sube el `versionCode`**. |
| `eas.json` → perfil `production` | Entorno `production`, `autoIncrement: true`, salida AAB | Archivo que se sube a Play. Cada build suma 1 al `versionCode` (la 1.0.0 fue el 3 y la 1.1.0 el 4). |
| `eas.json` → `submit.production` | `track: internal`, `releaseStatus: completed` | Pista de Play a la que EAS Submit sube el AAB del perfil `production` (#155). Solo la ven los testers internos. |
| `app.json` → `expo.version` | `versionName` que ven los usuarios (por ejemplo 1.1.0) | Se cambia en cada `release/x.y.z`, siguiendo SemVer. |
| `app.json` → `android.package` | `com.nubstudio.movil` | Identifica la app en Play. **No se puede cambiar** después de publicada. |
| `app.json` → `android.blockedPermissions` | Permisos que se quitan del manifiesto | Play revisa los permisos; solo quedan internet y estado de red. |
| `app.json` → plugin `expo-build-properties` | R8 y reducción de recursos en Release (#140) | El AAB sale reducido y ofuscado. |
| `app.json` → plugin `./plugins/withCertificatePinning` | Pines de las autoridades del backend (#159, a partir de la 1.2.0) | Antes de cada release hay que revisar que la raíz de Render siga en la lista ([seguridad.md](./seguridad.md), sección 7). |
| `app.json` → `owner` y `extra.eas.projectId` | Organización `nub-studio-uthh` y proyecto de EAS | Une el repositorio con el proyecto `nub-studio` en expo.dev. |
| `app.config.js` | Permite HTTP solo si `PERMITIR_HTTP=true` | Solo para el APK de las pruebas E2E. Los builds de EAS no lo activan. |
| `package.json` → `version` | Igual que `expo.version` | Se actualiza junto con `app.json`. |
| `CHANGELOG.md` | Notas de cada versión | Base de las notas de la versión en Play Console. |
| `.github/workflows/ci.yml` | Checks de cada PR | `develop` y `main` exigen 01, 08, 02 y Build de Android. |
| `.github/workflows/release.yml` | Pipeline de release, job UAT y job de despliegue a Play | Corre al subir `release/**` y `main`, cada lunes sobre `develop` y a mano. El despliegue a Play solo corre en `main` o a mano con la opción `enviar_a_play`. |

### 3.2 Secretos y variables

| Elemento | Dónde vive | Para qué |
| --- | --- | --- |
| `EXPO_TOKEN` | GitHub → Settings → Secrets and variables → Actions | Token del robot `github-actions` (rol **Developer**) de la organización `nub-studio-uthh` en Expo. El job UAT y el job de despliegue lo usan para lanzar `eas build`. En los logs sale como `***`. Configurado en #154. |
| `EXPO_PUBLIC_API_URL` | EAS → Environment variables, entornos `preview` y `production` | URL del backend en Render que queda dentro de la app. Es pública: nunca lleva secretos. |
| Llave de firma (keystore) | EAS → Credentials (`Build Credentials ... (default)`) | Firma el AAB y el APK. No está en el repositorio ni en ninguna laptop. |
| Cuenta de servicio de Google Play (JSON) | EAS → proyecto `nub-studio` → Credentials → Android `com.nubstudio.movil` → *Google service account key for Expo Submit* | Cuenta `eas-submit@nub-studio-play.iam.gserviceaccount.com` del proyecto de Google Cloud `nub-studio-play`, con la Google Play Android Developer API habilitada. En Play Console solo tiene permisos de la app NUB Studio: ver la información (solo lectura) y lanzar a pistas de prueba; **no puede publicar en producción**. La llave no está en el repositorio, ni en GitHub, ni en ninguna laptop (#155). |

`EXPO_PUBLIC_WEB_URL` aparece en `.env.example` para desarrollo local, pero no está en EAS: la
define `src/constants/links.js` y ninguna pantalla la usa todavía.

### 3.3 Ramas, tags y versionado

- **Ramas:** Git Flow. Cada versión sale de una rama `release/x.y.z` que se integra a `main` y
  regresa a `develop`. Se mergea siempre con *merge commit* y las ramas no se borran.
- **Reglas de rama:** `develop` y `main` exigen los 4 checks de `ci.yml`, la rama al día y
  1 aprobación.
- **Tags:** uno anotado por versión publicada, `vX.Y.Z`, sobre el merge del release en `main`.
- **Versionado:** SemVer para el `versionName` (`app.json`); el `versionCode` lo sube EAS.

| Versión | `versionCode` | Tag | Pista de Play |
| --- | --- | --- | --- |
| 1.0.0 | 3 | `v1.0.0` | Prueba cerrada (alpha) |
| 1.1.0 | 4 | `v1.1.0` | Prueba cerrada (alpha) y Producción |

---

## 4. Entornos, perfiles y pistas de Play

| Entorno | Cómo se ejecuta | Backend | Perfil de EAS | Pista de Play | Quién lo usa |
| --- | --- | --- | --- | --- | --- |
| **Desarrollo** | `pnpm start` con Expo Go o build de desarrollo | Local (`.env`) | — | — | El equipo |
| **Pruebas automáticas** | GitHub Actions, entorno temporal | PostgreSQL y backend temporales | — (APK local con `PERMITIR_HTTP=true`) | — | Pipelines 03, 05, 06 y 07 |
| **Staging / UAT** | APK desde el enlace de expo.dev | Render | `preview` | — | Prueba manual del equipo y del cliente antes de publicar |
| **Prueba interna** | App instalada desde Play | Render | `production` | **Prueba interna** | El equipo; la llena EAS Submit (#155) |
| **Pre-producción** | App instalada desde Play | Render | `production` | **Prueba cerrada (alpha)** | 12+ testers inscritos |
| **Producción** | App instalada desde Play | Render | `production` | **Producción** | Público: 1.1.0 publicada el 30/11/2026 en México |

- El mismo AAB se **promueve** de prueba interna a prueba cerrada y de ahí a producción; no se
  compila otra vez.
- **Staging y producción comparten el backend de Render.** No hay un backend de staging aparte,
  así que en la prueba del APK no se deben hacer pagos reales ni borrar datos de otras cuentas.
- No se usan actualizaciones OTA (EAS Update): todo cambio de la app pasa por un build nuevo y
  por la revisión de Google.

### Estado en Google Play (01/12/2026)

| Pista | Estado |
| --- | --- |
| Prueba cerrada (alpha) | Activa con la **1.1.0** (`versionCode` 4), disponible para los testers desde el 14/11/2026 |
| Producción | **Publicada.** Acceso otorgado el 20/11/2026; la 1.1.0 se envió a revisión el 24/11/2026 y Google la publicó el 30/11/2026, al 100 % de los usuarios de México (#53) |

Cualquier persona en México la encuentra en Play Store:
[play.google.com/store/apps/details?id=com.nubstudio.movil](https://play.google.com/store/apps/details?id=com.nubstudio.movil).

<table>
  <tr>
    <td><img src="pruebas/img/play-console/ficha-play-store.jpg" width="260" alt="Ficha de NUB Studio en Play Store, vista desde una cuenta que no es tester"></td>
    <td><img src="pruebas/img/play-console/produccion-publicada.png" width="520" alt="Panel de Play Console: versión de producción publicada al 100 %"></td>
  </tr>
  <tr>
    <td align="center">Ficha en Play Store, desde una cuenta que no es tester</td>
    <td align="center">Play Console: "No tienes cambios no publicados" y producción al 100 %</td>
  </tr>
</table>

Antes de publicarse:

![Prueba cerrada con la 1.1.0](pruebas/img/play-console/prueba-cerrada-1.1.0.png)

![Panel de Play Console: acceso a producción](pruebas/img/play-console/acceso-produccion-panel.png)

![Correo de Google Play que confirma el acceso a producción](pruebas/img/play-console/acceso-produccion-correo.png)

La 1.1.0 no trae el Certificate Pinning (#159), que ya está en `develop`
(ver [seguridad.md](seguridad.md#11-revisión-del-apk-de-google-play-110)). Llega a los usuarios
con la siguiente versión, que se publica en producción como actualización.

---

## 5. Paso a paso de una versión

Así se liberó la 1.1.0 (noviembre de 2026). Desde #155, los pasos 7 y 8 los hace el pipeline;
quedan como respaldo por si EAS Submit falla.

1. **Crear la rama de release** desde `develop`: `release/x.y.z`.
2. **Preparar la versión** en un commit `chore: preparar la versión x.y.z`: `version` en
   `app.json` y `package.json`, y una sección nueva en `CHANGELOG.md`.
3. **Subir la rama.** `release.yml` corre solo; al final, el job UAT manda el build `preview` a
   EAS (`--no-wait`). La fila gratuita de EAS tarda de segundos a unos 45 minutos y compilar,
   unos 15 a 20.
4. **Abrir el PR `release/x.y.z` → `main`** con Mishel o Soraida de revisoras. La primera vez
   que se abre, GitHub pide "Update branch" para traer el merge del release anterior.
5. **Prueba manual del APK** (desde expo.dev): inicio, catálogo y detalle, registro, login de
   cliente, favoritos, carrito, datos personales, login de artista rechazado y finalizar compra
   hasta Mercado Pago, **sin pagar**. Si el teléfono tiene la versión de Play, hay que
   desinstalarla antes (otra firma); la inscripción como tester no se pierde.
6. **Merge a `main`** y **tag** sobre ese merge:
   ```bash
   git checkout main && git pull
   git tag -a vX.Y.Z -m "Versión X.Y.Z"
   git push origin vX.Y.Z
   ```
7. **Build de producción** desde `main`:
   ```bash
   npx eas-cli build --platform android --profile production
   ```
   El resultado debe decir `Version X.Y.Z (N)`, con `N` uno más que la versión anterior.
8. **Subir a Play Console**: NUB Studio → Probar y lanzar → Pruebas → Prueba cerrada → alpha →
   Crear versión nueva. Subir el `.aab`, **no incluir** la versión anterior, pegar las notas entre
   `<es-419>` y `</es-419>`, Guardar y luego **Enviar cambios a revisión** en "Descripción general
   de la publicación". La revisión de Google suele tardar unas horas.
9. **Cerrar el release**: PR `release/x.y.z` → `develop`.

---

## 6. Despliegue continuo a Google Play (#155)

El build de producción y la subida a Play ya no se hacen a mano. Al integrar una versión a
`main`, `release.yml` corre las pruebas y, si 03, 05 y 07 pasan, el job **Despliegue a Google
Play (prueba interna)**:

1. Revisa que exista `EXPO_TOKEN`; si falta, falla (no se omite en silencio como el UAT).
2. Ejecuta `eas build --platform android --profile production --auto-submit --non-interactive --no-wait`.
3. EAS compila el AAB con `versionCode` + 1 y, al terminar, **EAS Submit** lo sube a la pista
   **Prueba interna** con la cuenta de servicio guardada en EAS.

El job corre en el entorno de GitHub `produccion`, que guarda el historial de despliegues en la
pestaña *Deployments* del repositorio. Si se quiere que alguien apruebe antes de cada envío, se
agrega en Settings → Environments → `produccion` → *Required reviewers*.

**Qué sigue siendo manual (a propósito):** pasar la versión de prueba interna a prueba cerrada y
a producción en Play Console. La cuenta de servicio no tiene permiso de producción, así que una
falla del pipeline nunca puede llegar al público.

**Correrlo a mano** (por ejemplo, para comprobarlo sin sacar versión): Actions → Release → Run
workflow → elegir la rama → marcar `enviar_a_play` → Run workflow. Sube el `versionCode`, pero
la versión solo llega a la prueba interna.

**Dónde se ve el resultado:** expo.dev → `nub-studio` → Builds y Submissions; Play Console →
Probar y lanzar → Pruebas → Prueba interna.

| Configuración (01/12/2026) | Estado |
| --- | --- |
| Proyecto de Google Cloud `nub-studio-play` con la Google Play Android Developer API | Hecho |
| Cuenta de servicio `eas-submit@…` invitada en Play Console (solo NUB Studio, pistas de prueba) | Hecho |
| Llave JSON en EAS, asignada a Expo Submit (también quedó en FCM V1) | Hecho |
| `submit.production` en `eas.json` y job en `release.yml` | Hecho |

---

## 7. Problemas comunes

| Problema | Causa | Qué hacer |
| --- | --- | --- |
| La etapa 01 falla en todos los PR con `Patch version mismatches` | Expo publicó un parche nuevo y `expo-doctor` lo exige | Actualizar con `pnpm add expo@~X.Y.Z` en una rama `chore/`, esperando al menos 1 día desde su publicación (`minimumReleaseAge` de pnpm). Si después marca `duplicate dependencies`, correr `pnpm dedupe`. |
| El job UAT dice "Falta el secreto EXPO_TOKEN" | El secreto no existe o se borró | Crear un token para el robot `github-actions` en expo.dev y guardarlo como `EXPO_TOKEN`. El token nunca se pega en chats, issues ni commits; si se expone, se revoca y se crea otro. |
| "App no instalada" o "conflicto con un paquete existente" al instalar el APK | El teléfono tiene la versión de Play, firmada con la llave de Google | Desinstalar la versión de Play, instalar el APK y, al terminar, reinstalar desde Play. |
| Play rechaza el AAB por el `versionCode` | Se subió un número que ya existe | Volver a compilar con el perfil `production`; `autoIncrement` asigna uno nuevo. |
| La app no se conecta al backend después de una actualización | Render cambió a una autoridad que no está en los pines (a partir de la 1.2.0) | Revisar la cadena del certificado antes de cada release ([seguridad.md](./seguridad.md), sección 7). |
| El job "Despliegue a Google Play" falla con un error de permisos de Google | La cuenta de servicio perdió el permiso en Play Console o la llave se borró de EAS | Revisar en Play Console → Usuarios y permisos que `eas-submit@…` tenga "Lanzar apps a los segmentos de pruebas" para NUB Studio, y en EAS que la llave siga asignada a Expo Submit. |
| EAS Submit dice que el `versionCode` ya existe | Se subió ese número antes | Volver a correr el job: `autoIncrement` asigna el siguiente. |
| El pipeline de cada lunes genera un build en EAS | `release.yml` corre cada lunes sobre `develop` y el job UAT ya tiene `EXPO_TOKEN` | Es esperado. Cada build gasta del plan gratuito de EAS; si el plan se agota, el job UAT puede fallar, pero las demás etapas no se ven afectadas. |

---

## 8. Referencias

1. Expo. (2026). _EAS Build_. Expo Documentation. https://docs.expo.dev/build/introduction/
2. Expo. (2026). _App version management_ (`appVersionSource` y `autoIncrement`). Expo
   Documentation. https://docs.expo.dev/build-reference/app-versions/
3. Expo. (2026). _Submit to the Google Play Store_ (EAS Submit, base de #155). Expo
   Documentation. https://docs.expo.dev/submit/android/
4. Google. (2026). _Set up an open, closed, or internal test_. Ayuda de Play Console.
   https://support.google.com/googleplay/android-developer/answer/9845334
5. Google. (2026). _Use Play App Signing_. Ayuda de Play Console.
   https://support.google.com/googleplay/android-developer/answer/9842756
6. GitHub. (2026). _Using secrets in GitHub Actions_. GitHub Docs.
   https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets
7. Preston-Werner, T. (s. f.). _Versionado Semántico 2.0.0_. https://semver.org/lang/es/
