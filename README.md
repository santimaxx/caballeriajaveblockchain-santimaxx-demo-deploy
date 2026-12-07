# Truway · Página de verificación KYC/KYB (demo en vivo)

**Equipo:** Juanda y Santi · **Reto:** KYC/KYB sobre Stellar

Página web de **solo lectura** que consulta en vivo el contrato `kyc-registry` en
**Stellar Testnet** y muestra si una donación está permitida:

- ✅ **Donación permitida**: el donante (KYC) y la fundación (KYB) están verificados y vigentes.
- ⛔ **Donación bloqueada**: falta verificar a una de las dos partes o su verificación fue revocada o venció.

No firma ni envía transacciones, no pide llaves y no muestra datos personales.
Solo estado, tipo y vigencia viven en la cadena; los documentos se quedan en el anchor.

## Demo

Sitio desplegado en Vercel: **(pega aquí la URL de Vercel)**

## Datos de la demo (testnet, ficticios y públicos)

| Elemento | Valor |
|---|---|
| Registro `kyc-registry` | `CD6KKQUGBQFIC7KDJFRDIFBW7OAJFG6QWJCFNE3DDO7DUDHYU4TVJ7AX` |
| Donante | `GCXQRS6LSSI2GDQM7O4PKTG6OTUWUW3I253G55CYLCR2GRDRGYZLIIJ6` |
| Fundación | `GDX52SDXRXJN5EQGAQKIF6Z3XR2DWBGJIXRFKHORBH5U2NXWTCRQSIPJ` |
| Red | Stellar Testnet (`https://soroban-testnet.stellar.org`) |

## Probarlo en local

```bash
python3 -m http.server 8080
```

Abre http://localhost:8080 (necesita internet).

## Ver el cambio de estado en vivo

1. Con la página en verde, revoca una verificación con `set_status` (ver `docs/kyc-testnet.md`
   en el repositorio principal).
2. Pulsa **Actualizar**: el banner pasa a rojo.
3. Reaprueba y vuelve a pulsar **Actualizar**: regresa a verde.

## Despliegue

Es un sitio estático: un solo `index.html`, sin build. En Vercel, usa el preset **Other**,
sin comando de build y sin directorio de salida.

## Repositorio principal

Contratos, SEP-10/SEP-12, pruebas y documentación:
https://github.com/santimaxx/CaballeriaJaveBlockchain

> Demostración en testnet con datos ficticios. No es un servicio de verificación de identidad en producción.
