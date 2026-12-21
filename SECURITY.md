# Política de Seguridad y Verificación

## Modelo de Seguridad
**ClaveBit** está diseñado para ejecutarse 100 % en el lado del cliente (navegador) sin dependencias externas, sin analíticas y sin comunicación de red (`Content-Security-Policy: connect-src 'none'`).

### Estándares Criptográficos Implementados
* **Entropía:** `window.crypto.getRandomValues()` (CSPRNG nativo del navegador) con *rejection sampling* en el intervalo $[1, n-1]$.
* **Curva elíptica:** `secp256k1` sobre aritmética modular `BigInt`.
* **Funciones hash:** `SHA-256` nativo (`SubtleCrypto`) y `RIPEMD-160`.
* **Formatos y estándares:** WIF (`Base58Check`), Native SegWit P2WPKH (`Bech32` / BIP-173), carteras deterministas (`BIP-39` / `BIP-32` / `BIP-84`) y firma de transacciones SegWit (`BIP-143`).

## Buenas Prácticas Recomendadas
Para custodiar fondos reales:
1. Descarga el archivo `.html` desde el repositorio oficial y verifica su huella **SHA-256**.
2. Ejecútalo en un dispositivo **desconectado de Internet** (modo avión, sin Wi-Fi ni cable de red), preferiblemente en un entorno limpio o sistema operativo *live* (como Tails).
3. Anota la frase semilla o clave privada WIF a mano en papel o metal; nunca hagas capturas de pantalla ni fotos.

## Reportar una Vulnerabilidad
Si detectas cualquier fallo criptográfico, de implementación o de seguridad, por favor repórtalo de forma responsable escribiendo a:

* **Correo electrónico:** `info@clavebit.com`

Por favor, incluye una descripción clara del problema y los pasos para reproducirlo antes de divulgarlo públicamente.
