## Architecture Diagram 
<img width="1200" height="1000" alt="Diagrama Arquitectura" src="https://github.com/user-attachments/assets/916386f9-582a-470f-bd51-fa2e0d836ca7" />

https://lucid.app/lucidchart/d5173e37-382c-4eed-a4e5-304a6ced8a16/edit?viewport_loc=-3437%2C-550%2C2689%2C1622%2C0_0&invitationId=inv_4efbcff2-a496-4fd1-b4c7-4d268173ec83

## Class Diagram 
<img width="1200" alt="Clase UML" src="https://github.com/user-attachments/assets/3ba12f23-175d-4546-8733-64c37f388373" />

https://lucid.app/lucidchart/597d6a37-faea-4b69-b8b4-b09a11ad2bdc/edit?viewport_loc=10%2C16%2C2028%2C824%2CHWEp-vi-RSFO&invitationId=inv_43c174f0-1f60-4f1f-a68d-b1072b071856

## APIs


  API consumida — Orelia (comercio aliado)

  URL: http://34.67.107.26/api/pieces
  Método: GET
  Autenticación: Ninguna

  Grow and Bloom consume la API del comercio aliado Orelia, una tienda de joyería. A través de esta integración se obtiene el catálogo completo de
  piezas disponibles y se muestra en la sección "De nuestra tienda aliada" dentro del sitio. Cada producto se presenta en una tarjeta con nombre,
  precio, stock y tipo de joya. Al hacer clic en "Ver producto" el usuario es redirigido directamente al sitio de Orelia donde puede completar la
  compra.

  Campos retornados por producto: id, name, description, price, type, image_url, stock, size, weight, view_url, collection.

  ---
  API pública consumida — Tipo de cambio COP → USD

  URL: https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/cop.json
  Método: GET
  Autenticación: Ninguna — API abierta y gratuita
  Proveedor: @fawazahmed0 vía JSDelivr CDN

  Grow and Bloom consume esta API para mostrar el precio aproximado en dólares estadounidenses (USD) junto al precio en pesos colombianos (COP) en
  las páginas de catálogo y detalle de plantas. El campo utilizado es cop.usd, que contiene la tasa de conversión vigente. Para evitar llamadas
  excesivas, el resultado se almacena en caché por 6 horas.

  ---

