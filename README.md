# Topo Chivato · descargas

App del **sistema LBT (Liquidity BOS Trader)**: mercados de criptomonedas y acciones en directo, el indicador entero dibujado en los gráficos, las señales del sistema con sus confirmaciones, el seguimiento de las operaciones que elijas, un simulador con dinero ficticio, análisis de bolsas, acciones, materias primas, divisas, geopolítica y Polymarket, notificaciones y alertas de precio. Opcionalmente, operar con tu cuenta de futuros de **Bitunix** (a mano o en automático).

## Descargar

Última versión: **[Releases → Latest](https://github.com/TopoMaster/topo-chivato-releases/releases/latest)**

| Plataforma | Archivo | Cómo instalar |
|---|---|---|
| Android | `TopoChivato-X.Y.Z.apk` | Ábrela en el móvil y pulsa **Instalar** (la primera vez Android pide permitir instalar desde el navegador o el gestor de archivos). Las versiones nuevas se instalan encima y conservas tu perfil, el simulador y las alertas. |
| Windows | `TopoChivato-Setup-X.Y.Z.exe` | Instalador. Windows SmartScreen puede avisar porque la app no está firmada: «Más información» → «Ejecutar de todas formas». |
| Windows (sin instalar) | `TopoChivato-X.Y.Z-portable.exe` | Se ejecuta directamente. |

## Actualizaciones

La app comprueba sola si hay versión nueva (al abrirla y cada 6 horas) leyendo [`latest.json`](latest.json):

- Si hay versión nueva, te avisa y la instalas con un toque: en Android se descarga dentro de la app, se comprueba que es la publicada (huella SHA-256) y se abre el instalador; en Windows (versión instalada) se descarga, se verifica y se instala al reiniciar.
- Si la versión trae cambios del sistema (configuración del indicador por moneda y temporalidad o monedas nuevas), la actualización es **obligatoria**: sin ella, las señales de tu app podrían no coincidir con las del indicador y las del bot de Telegram.

## Segundo plano

- **Android:** sigue vigilando con la app cerrada (notificación fija «Vigilando», que se puede detener) y arranca sola al encender el móvil. En Xiaomi / HyperOS activa «Inicio automático» y el ahorro de batería en «Sin restricciones».
- **Windows:** arranca con Windows en la bandeja y sigue avisando con la ventana cerrada.
- En segundo plano no mantiene la conexión en directo: repasa cada minuto lo que haga falta, así que gasta muy pocos datos.

## Operar en Bitunix (opcional)

Solo en la app de Windows y en la de Android (Ajustes → Bitunix).

- **Claves:** crea en Bitunix una clave API **solo con permiso de operar futuros**, sin retiradas ni transferencias, y a ser posible limitada a tu IP. La app la guarda cifrada en el dispositivo (Windows: cifrado del sistema; Android: almacén de claves de Android) y solo la usa para firmar las peticiones a Bitunix. La app bloquea además cualquier petición de retirada o transferencia.
- **A mano:** ticket de compra y venta, o una posición dibujada en el gráfico, siempre con una hoja de confirmación antes de enviar la orden.
- **Automático** (apagado por defecto, se activa escribiendo ACTIVAR): sigue las señales nuevas de los gráficos operables del sistema con orden límite, stop en Bitunix, TP parciales, stop al punto de entrada y cierre cuando el sistema cierra. Con límites configurables para toda la cuenta: margen por operación, apalancamiento máximo (cortas y largas), operaciones abiertas a la vez, operaciones nuevas al día, % del saldo en margen, pérdida máxima del día y saldo mínimo. No toca las posiciones que abras tú a mano. «Parar todo» lo apaga y cancela todas las órdenes, también las manuales (y, si quieres, cierra las posiciones).
- Actívalo en un solo aparato, y deja la app abierta o en segundo plano.

## Aviso

Las señales vienen de un sistema en prueba, con fines educativos. **No es asesoramiento financiero**: cada uno decide y opera bajo su responsabilidad. El simulador usa dinero ficticio. Operar con dinero real en Bitunix es decisión y riesgo de cada uno: puedes perder dinero. Tus datos (perfil, simulador, alertas y claves de Bitunix) se guardan solo en tu dispositivo.

Este repositorio solo contiene las descargas. Datos de mercado: Binance, CoinGecko, alternative.me, OKX, DefiLlama, Yahoo Finance, Nasdaq, FRED, Tesoro de EE. UU., Frankfurter (BCE), CFTC, Forex Factory y Polymarket. Titulares: Google News, BBC, El País, France 24, DW, Europa Press, ONU e Investing. Gráficos: [TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/) (Apache 2.0).
