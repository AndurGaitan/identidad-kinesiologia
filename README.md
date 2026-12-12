# Nuestra identidad, nuestro equipo

Taller de 30 minutos para co-crear la identidad del Servicio de Kinesiología.
Tres consignas en parejas (dirección visual, palabras y valores, todas con opciones para elegir), cada una con su puesta en común.

- `index.html`: **versión simple, sin base de datos.** Se proyecta en una sola pantalla. Cada consigna tiene un temporizador; después cada pareja cuenta su respuesta en voz alta y el facilitador la anota (votos para cada opción). Al final arma el resumen para el diseñador, que se puede copiar o descargar. Lo anotado queda guardado en ese navegador.
- `sorteo.html`: ruleta para sortear los premios entre los participantes; nadie gana dos veces.
- `celulares.html`: versión en la que cada pareja responde desde su celular (necesita Firebase, ver abajo).
- `config.js`: conexión con Firebase (para usar varios celulares).
- `database.rules.json`: reglas de seguridad para pegar en Firebase.
- `version-completa.html`: versión extendida de 45–60 minutos, en un solo dispositivo, con módulo de elección del logo.

## Versión con celulares (`celulares.html`)

**Varios celulares (con Firebase).** El facilitador abre la página en la computadora del proyector y toca *Crear sala para celulares*. Aparece un QR y un código. Cada pareja lo escanea, elige su número y responde desde su celular. La pantalla grande muestra cuántas parejas respondieron, sin mostrar las respuestas hasta la puesta en común.

**Un solo dispositivo (sin configurar nada).** Las parejas se pasan el dispositivo por turnos. Los datos quedan en ese navegador.

## Conectar Firebase (una sola vez, unos 10 minutos)

1. Entrá a https://console.firebase.google.com con una cuenta de Google y tocá **Crear un proyecto** (por ejemplo `taller-kinesiologia`). Google Analytics no hace falta.
2. En el menú: **Compilación → Realtime Database → Crear base de datos**. Elegí una ubicación (por ejemplo `us-central1`) y **modo bloqueado**.
3. En la pestaña **Reglas** de la base de datos, reemplazá todo por el contenido de `database.rules.json` y tocá **Publicar**.
4. Volvé a la página principal del proyecto, tocá el ícono **Web (</>)**, poné un nombre (por ejemplo `taller`) y **Registrar app**. No hace falta Firebase Hosting.
5. Firebase muestra un bloque `const firebaseConfig = { ... }`. Copiá esos datos dentro de `config.js`, así:

```js
window.KINE_FIREBASE = {
  apiKey: "…",
  authDomain: "…",
  databaseURL: "https://…firebaseio.com",
  projectId: "…",
  appId: "…"
};
```

Estos datos no son secretos: cualquier página web de Firebase los muestra. La protección está en las reglas: solo se puede leer y escribir dentro de una sala si se conoce su código de 6 caracteres.

Al terminar el taller, en la agenda está **Terminar sala → Borrar del servidor** para eliminar las respuestas de la base de datos.

## Probar sin Firebase

Agregá `?mock` a la dirección (por ejemplo `celulares.html?mock`) para simular la sala en varias pestañas del mismo navegador.

Los símbolos de los tableros son exploratorios: ninguno es un logo aprobado.
