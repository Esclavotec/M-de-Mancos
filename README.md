# M de Mancos

Guía interactiva, en español, de un server de Minecraft con 259 mods: recetas, monstruos, jefes, clases, estructuras y teclas.

**Ver la guía: https://esclavotec.github.io/M-de-Mancos/**

## Qué trae

- **Ruta:** 9 etapas para marcar lo que ya hicieron.
- **Recetas:** cada ítem dibujado en su mesa, con sus ingredientes enlazados.
- **Bestiario:** criaturas con vida, botín y consejos, muchas en 3D.
- **Clases:** 13, con armas, armaduras, hechizos y un camino paso a paso.
- **Guías, mods, estructuras y teclas:** con buscador general.
- **Upgrader:** calculadora de probabilidad.
- **Asistente:** responde preguntas con los datos de la guía, sin internet.

## Cómo usarla

- **En línea:** abran el enlace de arriba, en computadora o celular.
- **Sin internet:** descarguen [`index.html`](index.html) y ábranlo con el navegador. No hay que instalar nada.

El progreso se guarda en el navegador de cada persona y no se envía a ningún lado. Para pasarlo a otro dispositivo, vayan a **Ruta** y usen **Copiar código** y **Pegar código**.

## Cómo está armada

Todo va dentro de `index.html`: estilos, datos, imágenes, modelos 3D y código. No usa librerías externas.

```mermaid
flowchart LR
  U["Dirección<br/>#/item/12"] --> I["ir()<br/>lee la dirección"]
  I --> P["P<br/>una función por página"]
  D["#d: datos"] --> P
  IM["#im: imágenes"] --> P
  P --> V["#v<br/>la página en pantalla"]
  ME["#me: modelos 3D"] --> W["v3()<br/>visor WebGL"]
  W --> V
  V -->|marcar pasos| S["S: progreso"]
  S <--> L["localStorage<br/>clave mancos1"]
```

| Archivo | Para qué |
|---|---|
| `index.html` | La guía completa |
| `.nojekyll` | Hace que GitHub Pages publique el archivo sin procesarlo |
| `README.md` | Esta documentación |

## Cómo actualizarla

Reemplacen `index.html` por la versión nueva, con ese mismo nombre, y súbanla a la rama `main`. GitHub Pages se actualiza solo, normalmente en unos minutos.

## Límites

Las recetas y los números salen del código público de los mods (rama 1.21.1). El modpack puede cambiarlos: si algo no coincide, manda lo que diga EMI dentro del juego.

## Créditos

Los íconos y modelos originales de los mods son de sus autores. La lista y las fuentes están en la guía, en **Más > Acerca de**. Letra de títulos: GNU Unifont.

No es un producto oficial de Minecraft ni está aprobado por Mojang o Microsoft.
