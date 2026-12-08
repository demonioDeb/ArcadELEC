# ArcadELEC

Un arcade para cajas Amlogic con CoreELEC: caminas entre maquinitas sobre las vigas, te paras
frente a una y a jugar.

**Página:** https://demoniodeb.github.io/ArcadELEC/es/ · [English](README.md) · [Português](README.pt.md)

> **La primera versión para descargar está en preparación.** Estas instrucciones explican cómo
> se va a usar.

## Lo que necesitas

- Una caja de TV Amlogic que funcione con CoreELEC.
- Una tarjeta microSD de 16 GB o más.
- Un control USB: gamepad o tablero arcade.
- Tus juegos (el arcade no trae juegos).

## 1. Descarga

Entra a [**Releases**](https://github.com/demonioDeb/ArcadELEC/releases) y baja la imagen para tu caja.

## 2. Grábala en la tarjeta

1. Instala [balenaEtcher](https://etcher.balena.io) en tu PC.
2. Elige la imagen que bajaste, elige la tarjeta y aprieta **Flash**.

## 3. Prende la caja

1. Con la caja apagada, mete la tarjeta y préndela.
2. El primer arranque tarda unos minutos. Al terminar aparece el arcade.

Si tu caja arranca en Android, revisa en [coreelec.org](https://coreelec.org) cómo arrancar
CoreELEC desde la tarjeta.

## 4. Configura tu control

Los controles de Xbox y PlayStation funcionan solos. Para cualquier otro:

1. Aprieta **START** para abrir el menú.
2. Entra a **AJUSTES › CONTROLES › CONFIGURAR CONTROL**.
3. Aprieta cada botón que te pida la pantalla.

El mismo control sirve para el arcade y para los juegos.

## 5. Agrega tus juegos

Copia tus archivos **.zip** (versión FinalBurn Neo) a la carpeta de su sistema dentro de `roms`,
por ejemplo `roms/cps2/` o `roms/neogeo/`. Después, en el menú: **APAGAR Y REINICIAR › REINICIAR
EL ARCADE**, y aparecen como maquinitas.

> Copiar los juegos desde la PC por red o con una memoria USB llega con la primera versión.

Usa solo juegos que tengas derecho a usar.

## Cómo se juega

| | |
|---|---|
| **Palanca** | Caminar y subir escaleras |
| **Arriba** frente a una maquinita | Abrir su cartel |
| **Botón 1** | Entrar al sistema / jugar |
| **Botón 2** | Cerrar el cartel o la lista |
| **Botón 3** | Lista de juegos (desde un cartel) |
| **Botón 4** | Mostrar los nombres (en la lista: favorito) |
| **START** | Menú |
| **La puerta** | Volver a la sala principal |

**Dentro de un juego:** MONEDA da créditos y START empieza. Para salir del juego, mantén
**START + MONEDA** apretados un segundo.

## Créditos

- **DKAFE**, de Jon Wilson (10yard): el frontend en el que está basado. https://github.com/10yard/dkafe
- **FinalBurn Neo**, del equipo de FBNeo: el emulador (uso personal, no comercial). https://github.com/finalburnneo/FBNeo
- **CoreELEC**: el sistema de la caja. https://coreelec.org
- **Arcade-History**: la historia de cada juego. https://www.arcade-history.com
- **pygame** y **SDL**. https://www.pygame.org · https://www.libsdl.org
- **Press Start 2P** (CodeMan38) y **tom-thumb** (Robey Pointer): las letras.

ArcadELEC no está afiliado a ninguno de estos proyectos. Avance: [CHANGELOG.es.md](CHANGELOG.es.md)
