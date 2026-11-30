# Instrucciones del proyecto de documentación

- Sitio Mintlify del **API de miPOS** (docs.mipos.co.cr). Páginas MDX con frontmatter; configuración en `docs.json`.
- Solo documenta **cómo usar el API** desde un sistema externo. No documentar el funcionamiento interno de miPOS,
  el servidor de autenticación por dentro, ni cómo verificar tokens.
- Español de Costa Rica, trato de **usted**, títulos en minúscula inicial (sentence case).
- Cada endpoint: ruta, parámetros (`ParamField`), ejemplo de petición (cURL, PHP, Node.js) y respuesta real.
  Antes de documentar una respuesta, verifíquela contra el código de `miPOS/v5.mipos.co.cr/api/`.
- El API no envía webhooks ni callbacks: el estado se consulta con `consultar/documento`.
- Términos: «comprobante» (factura, tiquete, nota), «emisor», «receptor», «clave» (50 dígitos), «instalación» (`{base}.mipos.co.cr`).
