# Topo Chivato · descargas

App del **sistema LBT (Liquidity BOS Trader)**: mercados de criptomonedas y acciones en directo, el indicador entero dibujado en los gráficos, las señales del sistema, un simulador con dinero ficticio para unirte a sus operaciones, notificaciones y alertas de precio.

## Descargar

Última versión: **[Releases → Latest](https://github.com/TopoMaster/topo-chivato-releases/releases/latest)**

| Plataforma | Archivo | Cómo instalar |
|---|---|---|
| Android | `TopoChivato-X.Y.Z.apk` | Ábrela en el móvil y pulsa **Instalar** (la primera vez Android pide permitir instalar desde el navegador o el gestor de archivos). Las versiones nuevas se instalan encima y conservas tu perfil, el simulador y las alertas. |
| Windows | `TopoChivato-Setup-X.Y.Z.exe` | Instalador. Windows SmartScreen puede avisar porque la app no está firmada: «Más información» → «Ejecutar de todas formas». |
| Windows (sin instalar) | `TopoChivato-X.Y.Z-portable.exe` | Se ejecuta directamente. |

## Actualizaciones

La app comprueba sola si hay versión nueva (al abrirla y cada 6 horas) leyendo [`latest.json`](latest.json):

- Si hay versión nueva, te avisa y te deja descargarla.
- Si la versión trae cambios del sistema (configuración del indicador por moneda y temporalidad o monedas nuevas), la actualización es **obligatoria**: sin ella, las señales de tu app podrían no coincidir con las del indicador y las del bot de Telegram.

## Aviso

Las señales vienen de un sistema en prueba, con fines educativos. **No es asesoramiento financiero**: cada uno decide y opera bajo su responsabilidad. El simulador usa dinero ficticio. Tus datos (perfil, simulador, alertas) se guardan solo en tu dispositivo.

Este repositorio solo contiene las descargas. Datos de mercado: Binance, CoinGecko, alternative.me, OKX y DefiLlama. Gráficos: [TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/) (Apache 2.0).
