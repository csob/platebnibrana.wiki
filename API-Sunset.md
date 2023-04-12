Platební brána umožňuje obchodníkům zakládat transakce pomocí eAPI rozhraní, které je historicky dostupné v několika verzích (Legacy API, eAPI 1.0, 1.5, 1.6, 1.7, 1.8, 1.9). 

Vzhledem k požadavkům na ověřování transakcí, které vyplývají z regulatorik (např. PSD2) a z požadavků kartových schémat (především Mastercard a VISA), budou starší verze eAPI, které neumožňují provést plnohodnotné ověření transakce, postupně ukončovány. Z tohoto důvodu doporučujeme co nejdříve zmigrovat na nejnovější dostupnou verzi [eAPI 1.9](https://github.com/csob/platebnibrana/wiki).

Ukončení se bude týkat nejprve vybraných platebních metod v rámci starších verzí eAPI, následně však i celých verzí eAPI. 

V případě ukončení platební metody se v rámci volání eAPI vrátí odpověď:

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "resultCode": 170,
  "resultMessage": "Payment method unavailable, see https://github.com/csob/paymentgateway/wiki/API-Sunset"
}
``` 

V případě ukončení celé starší verze eAPI se vrátí odpověď:

```
HTTP/1.1 410 Gone
Content-Type: application/json

{
  "resultCode": 170,
  "resultMessage": "Payment method unavailable, see https://github.com/csob/paymentgateway/wiki/API-Sunset"
}
``` 


Ukončení je naplánováno podle následujícího harmonogramu:

**1.2.2023**

- Ukončení OneClick plateb pro eAPI 1.8 a nižší (všechny OneClick šablony vytvořené ve starších verzích eAPI lze použít v eAPI 1.9)
- Ukončení platební metody Apple Pay integrované přímo do e-shopu obchodníka (applepay@shop) pro eAPI 1.8 a nižší

**1.3.2023**

- Ukončení eAPI 1.0

**1.4.2023**

- Ukončení LegacyAPI, které bylo možné použít v rámci migrace z GP Webpay
- Ukončení eAPI 1.5
- Ukončení eAPI 1.6

**1.5.2023**

- Ukončení eAPI 1.7


Verze eAPI 1.8 prozatím nemá stanoveno datum ukončení. Nicméně v blízké době můžete očekávat i ohlášení termínu pro ukončení této verze. 
