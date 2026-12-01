# Acta de aceptación final con el cliente (#50)

Presentación de la versión publicada de la app al cliente para que valide el flujo completo,
de principio a fin, en un celular. Es la última prueba de aceptación del proyecto: la
[acta de HU-01 a HU-10 (#57)](acta-aceptacion-hu01-hu10.md) aceptó cada historia por
separado con la 1.0.0; esta revisa la app como la usa una persona, con la versión que ya está
en Google Play.

Los pasos de cada criterio son los casos marcados con **(A)** en
[PLAN_DE_PRUEBAS.md](../PLAN_DE_PRUEBAS.md).

| Dato | Valor |
| --- | --- |
| Cliente | Samuel Trejo |
| Fecha | 28 de noviembre de 2026 |
| Presentó | SoraidaMedina, MishelGvea y Gustavo5B |
| App | **NUB Studio 1.1.0** (`versionCode` 4), instalada desde **Google Play (prueba cerrada)**. Es el mismo AAB que se publicó en producción el 30/11/2026 |
| Celular | Motorola moto g42 (Android 13) |
| Backend | Producción (Render) |
| Resultado | ✅ **El cliente acepta el flujo completo** |

## Por qué se usa la app de Google Play

- El día de la presentación la 1.1.0 estaba en la prueba cerrada de Google Play y en revisión
  para producción. Google la publicó en producción el 30/11/2026 (#53) con el mismo AAB, sin
  volver a compilarlo, así que lo que aceptó el cliente es exactamente la app que usan las
  personas.
- No se usa Expo Go: solo corre el JavaScript y no incluye la configuración nativa (R8 y los
  plugins de `app.json`), así que no muestra la app tal como se publica.
- La app de Google Play es una compilación **Release**, la única con la que se aprueban casos
  ([REPORTE_PRUEBAS.md](../REPORTE_PRUEBAS.md), sección 9).
- Los cambios que están en `develop` y no en la 1.1.0 (Certificate Pinning #159 y memoria de
  las imágenes #167) **no forman parte** de esta aceptación.

## Antes de la presentación

- [x] Instalar NUB Studio desde Play Store en el celular (desinstalar antes cualquier APK de
      prueba, porque tiene otra firma).
- [x] Confirmar en Ajustes → Apps → NUB Studio que la versión es **1.1.0**.
- [x] Abrir la app unos minutos antes para despertar el servidor de Render.
- [x] Tener a la mano la cuenta de prueba del equipo (con pedidos) y un correo nuevo propio
      para el registro y para eliminar la cuenta.
- [x] **No completar ningún pago** en Mercado Pago: el backend es el de producción.

---

## 1. Flujo completo

Se recorre en este orden, como lo haría un cliente nuevo. Cada paso remite a los criterios de
la sección 2.

| # | Paso | Criterios | ¿Funcionó? |
| :-: | --- | --- | :-: |
| 1 | Abrir la app y entrar sin cuenta | CP-01-01, CP-01-02 | ✅ Sí |
| 2 | Buscar en el catálogo y filtrar | CP-01-03 | ✅ Sí |
| 3 | Abrir una obra, ver sus imágenes e ir al perfil del artista | CP-02-01, CP-02-03, CP-03-01, CP-03-02 | ✅ Sí |
| 4 | Revisar colecciones y blog | CP-04-01, CP-04-02, CP-05-01, CP-05-02 | ✅ Sí |
| 5 | Intentar guardar en favoritos sin sesión: la app pide iniciar sesión | CP-07-01, CP-08-01 | ✅ Sí |
| 6 | Registrarse con un correo nuevo y verificarlo | CP-06-02 | ✅ Sí |
| 7 | Iniciar sesión con la cuenta de prueba y cerrar y abrir la app | CP-06-04, CP-06-06 | ✅ Sí |
| 8 | Agregar y quitar favoritos | CP-07-02, CP-07-03 | ✅ Sí |
| 9 | Agregar dos obras al carrito, quitar una y revisar el total | CP-08-02, CP-08-03 | ✅ Sí |
| 10 | Pagar hasta llegar a Mercado Pago, **sin pagar** | CP-09-01 | ✅ Sí |
| 11 | Revisar Mis pedidos y el detalle de uno | CP-10-01, CP-10-02 | ✅ Sí |
| 12 | Editar los datos personales (nuevo en la 1.1.0) | 1.1.0-01 | ✅ Sí |
| 13 | Abrir el aviso de privacidad y los términos | CP-GP-04 | ✅ Sí |
| 14 | Cerrar sesión | CP-06-10 | ✅ Sí |
| 15 | Iniciar sesión con la cuenta nueva del paso 6 y eliminarla | CP-GP-01 | ✅ Sí |

## 2. Criterios de aceptación

| Historia | Criterio de aceptación | Casos | ¿Lo acepta? | Observaciones |
| --- | --- | --- | :-: | --- |
| HU-01 Inicio y catálogo | Se puede navegar sin iniciar sesión | CP-01-01 | ✅ Sí | |
| HU-01 Inicio y catálogo | La pantalla de inicio muestra obras destacadas y da acceso al catálogo completo | CP-01-02 | ✅ Sí | |
| HU-01 Inicio y catálogo | Los filtros se pueden combinar y limpiar; si no hay resultados se muestra un mensaje claro | CP-01-03 | ✅ Sí | |
| HU-02 Detalle de obra | Se pueden ver todas las imágenes de la obra | CP-02-01 | ✅ Sí | |
| HU-02 Detalle de obra | Desde el detalle se puede ir al perfil del artista | CP-02-03 | ✅ Sí | |
| HU-03 Perfil de artista | Se muestra la información pública del artista | CP-03-01 | ✅ Sí | |
| HU-03 Perfil de artista | Se listan sus obras, cada una con enlace a su detalle | CP-03-02 | ✅ Sí | |
| HU-04 Colecciones | Se listan las colecciones disponibles | CP-04-01 | ✅ Sí | |
| HU-04 Colecciones | Cada colección muestra su descripción y sus obras, con enlace al detalle | CP-04-02 | ✅ Sí | |
| HU-05 Blog | Las publicaciones se listan de la más reciente a la más antigua | CP-05-01 | ✅ Sí | |
| HU-05 Blog | Cada publicación se abre en su propia pantalla, con imágenes y texto | CP-05-02 | ✅ Sí | |
| HU-06 Registro, sesión y cuenta | Se puede crear una cuenta y verificarla con el código del correo | CP-06-02 | ✅ Sí | |
| HU-06 Registro, sesión y cuenta | Las credenciales se validan contra el backend y se entra a Inicio | CP-06-04 | ✅ Sí | |
| HU-06 Registro, sesión y cuenta | La sesión se conserva al cerrar y volver a abrir la app | CP-06-06 | ✅ Sí | |
| HU-06 Registro, sesión y cuenta | Cerrar sesión elimina el token guardado | CP-06-10 | ✅ Sí | |
| HU-07 Favoritos | Desde el detalle de una obra se puede agregar o quitar de favoritos | CP-07-02 | ✅ Sí | |
| HU-07 Favoritos | Hay una pantalla con la lista de favoritos | CP-07-03 | ✅ Sí | |
| HU-07 Favoritos | Si se intenta guardar sin sesión, la app pide iniciar sesión | CP-07-01 | ✅ Sí | |
| HU-08 Carrito | Se muestra el total actualizado al agregar y quitar obras | CP-08-02, CP-08-03 | ✅ Sí | |
| HU-08 Carrito | Si se intenta agregar al carrito sin sesión, la app pide iniciar sesión | CP-08-01 | ✅ Sí | |
| HU-09 Finalizar compra | Al finalizar la compra se llega a Mercado Pago con el total correcto | CP-09-01 | ✅ Sí | Sin completar el pago |
| HU-10 Mis pedidos | Se listan los pedidos del cliente, incluidos los hechos en la web | CP-10-01 | ✅ Sí | |
| HU-10 Mis pedidos | Cada pedido muestra su estatus y su detalle | CP-10-02 | ✅ Sí | |

**23 de 23 criterios aceptados.**

### Requisitos de Google Play y funciones de la 1.1.0

| Caso | Qué se muestra | ¿Lo acepta? | Observaciones |
| --- | --- | :-: | --- |
| CP-GP-01 | Eliminar mi cuenta desde la app | ✅ Sí | Con la cuenta nueva, nunca la de prueba |
| CP-GP-04 | Aviso de privacidad y términos y condiciones | ✅ Sí | |
| 1.1.0-01 | Editar datos personales y la preferencia de marketing desde Cuenta (#127) | ✅ Sí | |

## 3. Observaciones e issues

No hubo observaciones del cliente ni se abrieron issues. Todos los pasos del flujo funcionaron
correctamente durante la presentación.

## 4. Conclusión

El cliente, **Samuel Trejo**, revisó la app **NUB Studio 1.1.0** instalada desde Google Play
y **aceptó el flujo completo**: 23 de 23 criterios de las historias HU-01 a HU-10 y 3 de 3
requisitos de Google Play y funciones de la 1.1.0. Con esta acta se cierran las pruebas de
aceptación del proyecto.
