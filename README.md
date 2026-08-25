# Liquidador de Morpho Blue

![Licencia](https://img.shields.io/badge/licencia-MIT-000000?style=flat-square)
![Red](https://img.shields.io/badge/red-Arbitrum_One-000000?style=flat-square)
![Stack](https://img.shields.io/badge/stack-TypeScript_|_Viem-000000?style=flat-square)

> Bot de liquidaciones para el protocolo Morpho Blue en Arbitrum. Hermano del
> [liquidador de Aave V3](https://github.com/tsmluky/Liquidator-Mev-Bot-Aave3), con el que
> comparte la idea y no el problema.

## Por qué existe

Liquidar una posición no tiene dificultad conceptual: miras si el health factor de alguien
ha bajado de 1 y, si es así, repagas parte de su deuda a cambio de su garantía con
descuento. La dificultad está en **llegar antes que los demás**, porque en cuanto la
posición es liquidable hay varios bots mirando lo mismo.

Aquí el cuello de botella no era pensar, era **leer la cadena**. Escanear cientos de
mercados haciendo una llamada RPC por dato es el problema N+1 de toda la vida, y con eso el
ciclo se iba a unos 50 segundos: una eternidad cuando los bloques van cada pocos cientos de
milisegundos.

## Cómo lo resuelve

**Lectura agrupada con Multicall.** En lugar de encadenar llamadas, agrupa toda la lectura en
dos tandas. La primera trae de golpe los datos de mercado, los precios del oráculo y las
posiciones de los usuarios. La segunda pide las rutas de intercambio al Quoter de Uniswap V3.
En mis mediciones el ciclo bajó de unos 50 segundos a menos de 10, que ya permite entrar en
bloque.

**Comprobación antes de firmar.** Antes de mandar nada a la red, simula la transacción exacta
contra el último estado con `eth_call` y vuelve a verificar el health factor del objetivo. Si
la posición ya no es liquidable, no se manda. Esto evita el coste más tonto de todos: pagar
gas por una transacción que iba a fallar.

**Gas dinámico.** La comisión de prioridad es configurable (`TX_PRIORITY_FEE_WEI`, por
defecto 5 gwei) y sobre el precio base aplica un multiplicador de 1,35 para no chocar con el
"transaction underpriced" cuando la red se congestiona.

**Sin capital propio.** El principal sale de un préstamo relámpago del Balancer Vault o del
pool de Aave. La transacción pide prestado, liquida, cambia la garantía, devuelve el
préstamo y se queda el resto. Solo hace falta saldo para el gas.

## Estado

Proyecto personal de enero de 2026. Funcionó sobre Arbitrum One. **Nadie lo ha auditado** y
no está mantenido.

## Puesta en marcha

Node.js 20 y una URL de RPC de Arbitrum con buen rendimiento (Alchemy, Infura o similar: con
un endpoint público gratuito no da el ritmo).

Configuración en `.env`:

```ini
CHAIN_ID=42161
ARB_RPC_URL=https://arb-mainnet.g.alchemy.com/v2/TU_API_KEY

PRIVATE_KEY=0x...                # nunca se versiona

MAX_MARKETS=300                  # cuántos mercados escanear
EXEC_PROX_THRESHOLD=1.0003       # umbral de disparo

TX_PRIORITY_FEE_WEI=5000000000   # 5 gwei de propina
GAS_PRICE_MULTIPLIER=1.35        # 35 % de margen sobre el precio base
```

Con panel en consola, que muestra métricas y el registro en vivo:

```bash
./scripts/run_visual.ps1
```

Sin panel, para dejarlo corriendo en un servidor:

```bash
npx tsx src/cli.ts cycle --loop
```

## Stack

TypeScript sobre Node.js, **Viem** para hablar con la cadena, contratos en Solidity con
Hardhat, y PowerShell para los scripts de operación.

## Aviso

Publicado con fines educativos y de investigación. Opera con dinero real: hay riesgo de fallo
en los contratos, de volatilidad del gas y de transacciones fallidas. Sin auditar y sin
garantías. Si lo ejecutas, es bajo tu responsabilidad.

Escrito por Francisco Iannicelli · [github.com/tsmluky](https://github.com/tsmluky)
