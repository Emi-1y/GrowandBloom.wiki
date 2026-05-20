## Architecture Diagram 
<img width="1200" height="1000" alt="Diagrama Arquitectura" src="https://github.com/user-attachments/assets/916386f9-582a-470f-bd51-fa2e0d836ca7" />

https://lucid.app/lucidchart/d5173e37-382c-4eed-a4e5-304a6ced8a16/edit?viewport_loc=-3437%2C-550%2C2689%2C1622%2C0_0&invitationId=inv_4efbcff2-a496-4fd1-b4c7-4d268173ec83

## Class Diagram 
<img width="1200" alt="Clase UML" src="https://github.com/user-attachments/assets/3ba12f23-175d-4546-8733-64c37f388373" />

https://lucid.app/lucidchart/597d6a37-faea-4b69-b8b4-b09a11ad2bdc/edit?viewport_loc=10%2C16%2C2028%2C824%2CHWEp-vi-RSFO&invitationId=inv_43c174f0-1f60-4f1f-a68d-b1072b071856

## APIs
  ---
  APIs — Grow and Bloom

  ---
  1. API consumida — Orelia (comercio aliado)

  ┌───────────────┬────────────────────────────────┐
  │     Campo     │            Detalle             │
  ├───────────────┼────────────────────────────────┤
  │ URL           │ http://34.67.107.26/api/pieces │
  ├───────────────┼────────────────────────────────┤
  │ Método        │ GET                            │
  ├───────────────┼────────────────────────────────┤

  Descripción: API proporcionada por el equipo de Orelia, tienda de joyería aliada. Devuelve un listado de piezas de joyería disponibles en su
  catálogo. Grow and Bloom la consume para mostrar los productos de Orelia en la sección "De nuestra tienda aliada", donde cada producto redirige al
   sitio de Orelia al hacer clic en "Ver producto".

  Campos que retorna por producto: id, name, description, price, type, image_url, stock, size, weight, view_url, collection

  ---
  2. API pública consumida — Tipo de cambio COP → USD

  ┌───────────────┬──────────────────────────────────────────────────────────────────────────────────────┐
  │     Campo     │                                       Detalle                                        │
  ├───────────────┼──────────────────────────────────────────────────────────────────────────────────────┤
  │ URL           │ https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/cop.json │
  ├───────────────┼──────────────────────────────────────────────────────────────────────────────────────┤
  │ Método        │ GET                                                                                  │
  ├───────────────┼──────────────────────────────────────────────────────────────────────────────────────┤
  │ Autenticación │ Ninguna — API abierta                                                                │
  ├───────────────┼──────────────────────────────────────────────────────────────────────────────────────┤
  │ Proveedor     │ @fawazahmed0 (vía JSDelivr CDN)                                                      │
  └───────────────┴──────────────────────────────────────────────────────────────────────────────────────┘

  Descripción: API pública y gratuita que retorna las tasas de cambio del peso colombiano (COP) frente a todas las divisas del mundo. Grow and Bloom
   la usa para mostrar el precio aproximado en dólares (USD) debajo del precio en COP en las páginas de plantas. El resultado se cachea por 6 horas
  para evitar llamadas repetidas.

  Campo usado: cop.usd (tasa de conversión COP → USD)


