# A330 Expansion Add-on para GeoFS (samu12pp)

[Read in English](README.md)

El add-on del **A330-200 de samu12pp** en **GeoFS 4.0**: PFD, ND, ECAM, MCDU
y DCDU del A330, sistemas, sonidos, luces y mucho más. Solo funciona con ese
avión: con cualquier otro no hace nada.

## Qué necesitas

- Un ordenador con **Chrome**, **Edge** o **Firefox**.
- **GeoFS 4.0**: https://beta.geo-fs.com/geofs.php
- El **A330-200 (samu12pp)** de la lista de aviones de GeoFS (motores PW o
  GE: se pilotan igual).
- **Tampermonkey**, una extensión gratis del navegador:
  https://www.tampermonkey.net

## Instalar (un clic)

1. Instala Tampermonkey en el navegador.
2. Pulsa el enlace **Instalar** de la versión que quieras (tabla de abajo).
   Tampermonkey abre una página con el botón **Instalar**: púlsalo.
3. Abre o recarga GeoFS y elige el A330-200.

| Versión | Expert | Standard |
|---|---|---|
| Normal | [Instalar](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Expert.user.js) | [Instalar](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Standard.user.js) |
| MEDIUM (media: la mitad de trabajo) | [Instalar](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Expert_MEDIUM.user.js) | [Instalar](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Standard_MEDIUM.user.js) |
| LIGHT (ligera: ordenadores flojos) | [Instalar](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Expert_LIGHT.user.js) | [Instalar](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Standard_LIGHT.user.js) |

Opcional: la **tablet** (rendimiento de despegue y aterrizaje, mapa y plano
del avión): [Instalar](https://raw.githubusercontent.com/Samu12pp/GeoFS-A330-Expansion-Addon/main/A330_Tablet.user.js)

Solo **una** versión del add-on a la vez. Si instalas otra, apaga la anterior
en el panel de Tampermonkey.

Si al abrir el enlace solo ves mucho texto, Tampermonkey no está instalado o
está apagado.

Las actualizaciones llegan solas: Tampermonkey busca las versiones nuevas.

## Expert o Standard

- **Expert**: todo, como el avión real. Los sistemas dependen de los botones
  (arranque cold & dark de verdad), piloto automático propio, aterrizaje
  automático, Auto Approach, autofreno, capas de viento y terreno en el ND,
  FUEL REQUEST, página ARRIVAL, vaciado de combustible y autorizaciones del
  ATC que se aplican con WILCO.
- **Standard**: más sencilla, para empezar. Funciona aunque los botones estén
  apagados, usa el piloto automático de GeoFS y el aterrizaje lo haces tú,
  con la senda en el ND.

**Las dos traen:** PFD, ND, ECAM, MCDU y DCDU del A330, V1/VR/V2 y pista de
despegue, ATC de GeoFS en el DCDU, radar del tiempo, TCAS con voces, avisos
(WINDSHEAR, SPEED SPEED SPEED, metros de pista), sonidos GE y PW dentro y
fuera, y las luces.

**Rendimiento:** cada edición viene en tres versiones. **Normal** para
ordenadores normales, **MEDIUM** si va algo lento (gasta la mitad, pantallas
más lentas) y **LIGHT** para ordenadores flojos (pantallas cada 3 s,
persianas quietas y el PFD de GeoFS).

## Guías (PDF)

| Guía | Español | Inglés |
|---|---|---|
| Arranque cold & dark (incluye cómo instalar) | [PDF](guides/Guia_A330_arranque_cold_and_dark.pdf) | [PDF](guides/A330_Cold_and_dark_start_guide.pdf) |
| Guía completa para empezar | [PDF](guides/Guia_A330_completa_para_empezar.pdf) | [PDF](guides/A330_Complete_beginners_guide.pdf) |
| Guía del piloto, paso a paso | [PDF](guides/Guia_A330_piloto_paso_a_paso.pdf) | [PDF](guides/A330_Pilot_guide_step_by_step.pdf) |

En las guías, lo marcado (Expert) es solo de la Expert.

## Problemas

| Problema | Qué hacer |
|---|---|
| Las pantallas no enseñan nada | Mira que el icono de Tampermonkey enseña un número pequeño en la página de GeoFS. Si no, enciende el add-on en Tampermonkey y recarga la página. |
| Va lento | Usa la versión MEDIUM o LIGHT. |
| Dos versiones instaladas | Deja solo una encendida en Tampermonkey. |

## Créditos

- Avión, add-on y guías: **samu12pp**.
- Sonidos de los interruptores de la cabina: FlyingCarpet (con permiso).
- Tono de los mensajes CPDLC: basado en el tráiler del A340 de iniBuilds (con
  permiso).

## Licencia

(c) 2026 samu12pp. Todos los derechos reservados. Los scripts se pueden
instalar y usar gratis en GeoFS, pero el código no se puede copiar, cambiar,
redistribuir ni reutilizar. Ver [LICENSE.md](LICENSE.md).
