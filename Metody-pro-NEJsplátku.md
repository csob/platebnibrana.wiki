### Životní cyklus platby NEJsplátka 

Platba NEJsplátka prochází stejnými stavy, jako běžná platba kartou na platební bráně. Význam stavů se jen mírně liší v souvislosti se zpracováním potvrzení o doručení zboží. 

Po založení platby NEJsplátka (pomocí funkce [`loan/init`](Metody-pro-NEJsplátku#loan-init-operation)) je platba ve stavu 2 (Platba probíhá). Zákazník si vybírá z nabídky půjček a prochází úvěrovou žádostí. Pokud se nepodaří úvěr získat, platba přejde do stavu 3 (Platba zrušena) nebo 6 (Platba zamítnuta). Pro e-shop jsou významy stejné - objednávka nebude uhrazena platbou NEJsplátka. Stav 3 (Platba zrušena) reprezentuje situaci, kdy zákazník sám ukončil úvěrový proces. Stav 6 (Platba zamítnuta) pak shrnuje situace, ve kterých došlo k zamítnutí, nebo zákazník opustil proces platby.

Schválením úvěrové žádosti se stav mění na 4 (Platba potvrzena). Typicky nastává u online půjček do třiceti minut. Technická lhůta na pozadí je 30 dní. Pro e-shop je přechod do stavu 4 (Platba potvrzena) signálem, aby dodal zboží zákazníkovi. O stavu zpracování objednávky je možné platební bránu průběžně informovat pomocí funkce [`loan/logistics`](Metody-pro-NEJsplátku#loan-logistics-operation) a událostí "ready for pickup" (osobní odběr - připraveno k vyzvednutí") a "dispatched" (doručení na adresu - odesláno).

Pokud se ještě před schválením úvěrové žádosti stane cokoli, co vyústí ke zrušení nákupu, zrušte prosím platbu pomocí funkce `loan/cancel`. Platba tak přejde do stavu 3 (Platba zrušena). Zrušení je možné provést kdykoliv během doby, ve které je platba ve stavu 2 (Platba probíhá) a 4 (Platba potvrzena). Zrušení e-shopem pro platbu ve stavu 4 by mělo být výjimečné, protože zákazník má v ten moment již schválený úvěr a čeká na dodání zboží. Možnost zrušit platbu v tento moment je dostupná spíše pro řešení mimořádností, nedostupnosti zboží, nebo žádostí zákazníků o změnu nákupu.

Po odeslání informace o doručení zboží zákazníkovi (pomocí funkce [`loan/logistics`](Metody-pro-NEJsplátku#loan-logistics-operation)) z e-shopu na platební bránu se stav mění na 8 (Platba zúčtována). Pozor, že pouze události "picked_up" (osobní odběr - vyzvednuto), "delivered" (doručení na adresu - doručeno) způsobují změnu stavu na 8. Události "ready_for_pickup" a "dispatched" jsou pouze informační.

Platba ve stavu 8 (Platba zúčtována) bude proplacena následující pracovní den. Pokud informaci o doručení platební bráně nepředáte do 14 dní, platba bude zrušena. 

Stavy 1, 5 a 7 se pro platbu NEJsplátka nepoužívají. V průběhu platby zjišťujte její aktuální stav pomocí funkce `payments/status`. Zajímá-li vás přesnější stav získávání úvěru, nebo důvod zrušení či zamítnutí platby, můžete zpracovávat i [mikrostavy](Metody-pro-NEJsplátku#status-detail) transakce.

***

### Stručný přehled API metod

|Metoda| Popis
|---|---
|[loan/init](Metody-pro-NEJsplátku#loan-init-operation)|Založení platby typu NEJsplátka.
|[loan/logistics](Metody-pro-NEJsplátku#loan-logistics-operation)|Pomocí této operace obchodník předá údaje o doručení nebo odeslání zboží zákazníkovi.
|[loan/cancel](Metody-pro-NEJsplátku#loan-cancel-operation)|Pomocí této operace může obchodník zrušit platbu typu NEJsplátka.
|[loan/refund](Metody-pro-NEJsplátku#loan-refund-operation)|Provedení vratky pro platbu typu NEJsplátka.

**Tučně** uvedené parametry jsou pro volání povinné.

--------
### <i class="icon-refresh"></i>Metoda `loan/init` <a name="loan-init-operation">&nbsp;</a>

```POST https://api.platebnibrana.csob.cz/api/v1.9/loan/init```

Operace založí NEJsplátku (loan@shop). 

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**orderNo**	|*String*|Referenční číslo objednávky využívané pro párování plateb, které bude uvedeno také na výpisu z banky. Numerická hodnota, maximální délka je 10 číslic.
|**purchaseId**	|*String*|Identifikace objednávky zákazníka, například identifikace košíku u obchodníka. Platební brána kontroluje jedinečnost u plateb typu NEJsplátka pro daného obchodníka, tj. není možné inicializovat dvě NEJsplátky se stejným `purchaseId` pro jeden košík. Je nicméně možné pro jeden košík zaplatit jinou platební metodou (např. po zamítnutí NEJsplátky). Maximální délka je 50 znaků.
|**dttm**|String|Datum a čas odeslání požadavku ve formátu `YYYYMMDDHHMMSS`.
|**clientIp**|String|IP adresa zákazníka (jeho browseru) přistupujícího na e-shop obchodníka, formát ipv4 nebo ipv6.
|**totalAmount**|*Number*|Celková cena v setinách základní měny. Tato hodnota bude zobrazena na platební bráně jako celková částka k zaplacení.
|**currency**	|*String*|Kód měny. Povolené hodnoty: `CZK`.
|**returnUrl**	|*String*|URL adresa, na kterou bude klient přesměrován zpět do e-shopu v případě zrušení platby zákazníkem. Maximální délka je 300 znaků. Při přesměrování zpět na e-shop se předává stejná [sada parametrů](Základní-metody#eshop-return-params) jako v případě návratu z platební brány při platbě kartou.
|**returnMethod**	|*String*|Metoda návratu na URL adresu e-shopu. Povolené hodnoty `POST`, `GET`. Doporučená metoda je `POST`.
|customer	|*Object*	|Údaje o zákazníkovi, které budou použity pro vyřízení NEJsplátky u finanční instituce. Popis parametrů [viz níže](Metody-pro-NEJsplátku#customer).
|merchantData	|*String*|Libovolná pomocná data, která budou vrácena ve zpětném redirectu z platební brány na stránku obchodníka. Mohou sloužit např. pro udržení kontinuity procesu na e-shopu, musí být kódována v BASE64. Maximální délka po zakódování je 255 znaků.
|**language**	|*String*|Preferovaná jazyková mutace, která se zobrazí zákazníkovi na platební bráně (platební brána se zobrazuje v případě, že zákazník zrušil srovnání a je přesměrován zpět k obchodníkovi). Povolené hodnoty: `cs`,`en`,`de`,`fr`,`hu`,`it`,`ja`,`pl`,`pt`,`ro`,`ru`,`sk`,`es`,`tr`,`vi`,`hr`,`sl`,`sv`.
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

-----
>#### **customer** - údaje o zákazníkovi <a name="customer">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|firstName|*String*|Křestní jméno zákazníka, max. délka 20 znaků.
|lastName|*String*|Příjmení zákazníka, max. délka 20 znaků.
|email|*String*|Emailová adresa, max. délka 20 znaků.
|phone|*String*|Telefon zákazníka, max. délka 16 znaků.
|billingAddress|*String*|Fakturační adresa zákazníka, popis parametrů [viz níže](Metody-pro-NEJsplátku#address).
|shippingAddress|*String*|Doručovací adresa zákazníka, popis parametrů [viz níže](Metody-pro-NEJsplátku#address).

-----
>#### **address** - adresa zákazníka <a name="address">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|address1|*String*|První řádek adresy, max. délka 25 znaků.
|address2|*String*|Druhý řádek adresy, max. délka 25 znaků.
|city|*String*|Město, max. délka 20 znaků.
|zip|*String*|PSČ, max. délka 10 znaků.
|country|*String*|Země, max. délka 20 znaků.

------

***Příklad požadavku (bez údajů o zákazníkovi):***
```JSON
{
  "merchantId":"M1MIPS0000",
  "orderNo":"51966",
  "purchaseId":"ZA0019S51966-1",
  "dttm":"20220125131559",
  "clientIp":"192.0.2.2",
  "totalAmount":1789600,
  "currency":"CZK",
  "returnUrl":"https://shop.example.com/return",
  "returnMethod":"POST",
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"cs",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

***Příklad požadavku (včetně údajů o zákazníkovi):***
```JSON
{
  "merchantId":"M1MIPS0000",
  "orderNo":"51966",
  "purchaseId":"ZA0019S51966-1",
  "dttm":"20220125131559",
  "clientIp":"2001:db8:1:2:3:4:5:6",
  "totalAmount":1789600,
  "currency":"CZK",
  "returnUrl":"https://shop.example.com/return",
  "returnMethod":"POST",
  "customer": {
      "firstName": "Adam",
      "lastName": "Nový",
      "email": "adam@example.com",
      "phone": "+420800300300",
      "billingAddress": {
        "address1":"Radlická 333",
        "city":"Praha 5",
        "zip":"15000",
        "country":"CZ"
      }
  },
  "merchantData":"some-base64-encoded-merchant-data",
  "language":"cs",
  "signature":"base64-encoded-signature-of-payment-request"
}
```

#### Návratové hodnoty <a name="loan-init-return-values">&nbsp;</a>

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init, obsahuje 15ti znakový řetězec).
|**dttm**|*String*|Datum a čas odpovědi ve formátu `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code).
|**resultMessage**|*String*|Textový popis výsledku operace.
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle).
|comparisonUrl|*String*|URL pro přesměrování zákazníka na srovnání, vyplněno v případě, že `resultCode` je `0`. 
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64.

***Příklad návratových hodnot pro loan/init -- úspěšně založená platba:***
```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131601",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "comparisonUrl": "https://www.usetreno.cz/...",
  "signature":"base64-encoded-response-signature"
 }
```

V případě nevalidního požadavku vrací platební brána odpověď obsahující popis chyby. Detailní popis je uveden na stránce [Volání rozhraní eAPI](Volání-rozhraní-eAPI).

--------
### <i class="icon-refresh"></i>Metoda `loan/logistics` <a name="loan-logistics-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.9/loan/logistics```

Pomocí této operace obchodník předá údaje o doručení nebo odeslání zboží zákazníkovi.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**payId**		|*String*|payID platby.
|**event**		|*String*|způsob předání zboží, povolené hodnoty: `delivered`, `picked_up`, `dispatched`, `ready_for_pickup`.
|**dttm**		|*String*|datum a čas odeslání požadavku ve formátu `YYYYMMDDHHMMSS`.
|**signature**	|*String*|podpis požadavku, kódováno v BASE64.

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"cae6684c199e@HA",
  "event":"delivered",
  "dttm":"20220125131610",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci `loan/init`, obsahuje 15-znakový řetězec).
|**dttm**|*String*|Datum a čas odpovědi ve formátu `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code).
|**resultMessage**|*String*|Textový popis výsledku operace.
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle).
|statusDetail|*String*|Detailní stav platby (tzv. [mikrostav](Průběh-platby#status-detail), obsahuje například důvod zamítnutí platby, možné hodnoty viz [číselník](Metody-pro-NEJsplátku#status-detail).
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64.

***Příklad návratových hodnot pro loan/logistics***

```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131612",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 7,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>Metoda `loan/cancel` <a name="loan-cancel-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.9/loan/cancel```

Pomocí této operace provede obchodník zrušení NEJsplátky, ve vstupních parametrech uvádí důvod zrušení.

| Položka | Typ | Popis
|---|---|---
|**merchantId** |*String*|ID obchodníka přiřazené platební bránou.
|**payId**    |*String*|PayID platby.
|**reason**   |*String*|Důvod zrušení platby obchodníkem, povolené hodnoty:<br/> `aborted` pro zrušenou objednávku zákazníkem<br/>`other_payment` pro situaci, kdy se zákazník rozhodl změnit způsob platby<br/>`undeliverable` pro případ, že objednávka byla zrušena z důvodu nedoručitelnosti (např. nevyzvednutý balík)<br/>`unavailable` pro případ zrušení objednávky z důvodu nedostupnosti zboží<br/> `abandoned` pro případ nedokončení objednávky zákazníkem (pouze pokud e-shop vyžaduje další kroky k dokončení objednávky po potvrzení NEJsplátky)<br/>`changed` pro případ, že zákazník změnil objednávku a ta z toho důvodu zanikla<br/>`unprocessed` pro ostatní důvody na straně e-shopu, které vedly k nemožnosti dokončit/naplnit objednávku.
|**dttm**   |*String*|Datum a čas odeslání požadavku ve formátu `YYYYMMDDHHMMSS`.
|**signature**  |*String*|Podpis požadavku, kódováno v BASE64.

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"cae6684c199e@HA",
  "reason":"aborted",
  "dttm":"20220125131630",
  "signature":"base64-encoded-request-signature"
}
```

#### Návratové hodnoty

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci `loan/init`, obsahuje 15-znakový řetězec).
|**dttm**|*String*|Datum a čas odpovědi ve formátu `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code).
|**resultMessage**|*String*|Textový popis výsledku operace.
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle).
|statusDetail|*String*|Detailní stav platby (tzv. [mikrostav](Průběh-platby#status-detail), obsahuje například důvod zamítnutí platby, možné hodnoty viz [číselník](Metody-pro-NEJsplátku#status-detail).
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64.

***Příklad návratových hodnot pro loan/cancel***

```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131633",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 3,
  "signature":"base64-encoded-response-signature"
 }
```


--------
### <i class="icon-refresh"></i>Metoda `loan/refund` <a name="loan-refund-operation">&nbsp;</a>

```PUT https://api.platebnibrana.csob.cz/api/v1.9/loan/refund```

Voláním operace je zažádáno o návrat prostředků nazpět plátci. Aplikuje se na již zaúčtované platby. Lze provést i tzv. částečnou vratku vyplněním nepovinného parametru `amount`. Částečnou vratku lze provádět opakovaně, přičemž platí, že částka v parametru `amount` musí být menší než rozdíl původní autorizované částky a sumy doposud provedených (schválených) částečných vratek.

| Položka | Typ | Popis
|---|---|---
|**merchantId**	|*String*|ID obchodníka přiřazené platební bránou.
|**payId**		|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci init).
|**dttm**		|*String*|Datum a čas odeslání požadavku ve formátu `YYYYMMDDHHMMSS`.
|amount		|*Number*|Požadovaná částka pro částečnou vratku v setinách základní měny. Pro úplnou vratku nepovinné.
|**reason**		|*String*|Důvod obchodnické vratky, povolené hodnoty:<br/>`law_partial` - odstoupení od smlouvy v zákonné lhůtě, část nákupu<br/>`law_full` - odstoupení od smlouvy v zákonné lhůtě, celý nákup<br/>`partial` - zákazník vrátil část nákupu<br/>`full` - klient vrátil celý nákup, zánik kupní smlouvy.
|**date**		|*String*|Datum provedení vratky se zákazníkem, formát `YYYYMMDD`.
|**signature**	|*String*|Podpis požadavku, kódováno v BASE64.

------

***Příklad požadavku:***
```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131715",
  "reason":"law_partial",
  "date":"20190830",
  "signature":"base64-encoded-request-signature"
}
```


#### Návratové hodnoty

| Položka | Typ | Popis
|---|---|---
|**payId**|*String*|Jednoznačné ID platby (přidělené platební bránou v operaci `loan/init`, obsahuje 15-znakový řetězec).
|**dttm**|*String*|Datum a čas odpovědi ve formátu `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|Výsledek operace, [viz výčet](Volání-rozhraní-eAPI#operation-return-code).
|**resultMessage**|*String*|Textový popis výsledku operace.
|paymentStatus|*Number*|Stav platby, viz [životní cyklus transakce](Průběh-platby#trx-life-cycle).
|statusDetail|*String*|Detailní stav platby (tzv. [mikrostav](Průběh-platby#status-detail), obsahuje například důvod zamítnutí platby, možné hodnoty viz [číselník](Metody-pro-NEJsplátku#status-detail).
|**signature**|*String*|Podpis odpovědi, kódováno v BASE64.


Zpracování u této operace je asynchronní, parametr `paymentStatus` v návratových hodnotách proto obsahuje aktuální stav platebního požadavku (*Platba zúčtována*), stav platebního požadavku je možné sledovat přes `payment/status`.

***Příklad návratových hodnot pro loan/refund:***

```JSON
{
  "payId":"cae6684c199e@HA",
  "dttm":"20220125131718",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 8,
  "signature":"base64-encoded-response-signature"
 }
```


## Mikrostavy platební metody NEJsplátka <a name="status-detail">&nbsp;</a>

Platební metoda NEJsplátka podporuje [mikrostavy](Průběh-platby#status-detail) pouze ve stavech 2, 3, 6 a 10.

### Mikrostavy NEJsplátka | stav 2 "platba probíhá"

Pro platby ve stavu `2 - Platba probíhá` rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`processing.initiated#loan`|platba zahájena, plátce nepřesměrován do Ušetřeno.cz
|`processing.initiating#loan`|plátce přesměrován do Ušetřeno.cz
|`processing.comparing#loan`|probíhá srovnání
|`processing.declined#loan`|plátce je zpět v Ušetřeno.cz z důvodu zamítnutí ve finanční instituci
|`processing.expired#loan`|plátce je zpět v Ušetřeno.cz z důvodu expirace žádosti ve finanční instituci
|`processing.cancelled#loan`|plátce je zpět v Ušetřeno.cz z důvodu zrušení plátcem ve finanční instituci
|`processing.provider_selected#loan`|plátce je ve finanční instituci
|`processing.contracting#loan`|plátce je v úvěrové žádosti
|`processing.scoring-in-progress#loan`|probíhá scoring
|`processing.approved#loan`|úvěr je schválen
|`processing.signed#loan`|smlouva podepsána

### Mikrostavy NEJsplátka | stav 3 "platba zrušena"

Pro platby zrušené obchodníkem (poté, co zavolal operaci [`loan/cancel`](Metody-pro-NEJsplátku#loan-cancel-operation)) rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`canceled.back-to-shop#loan`|zákazník v Ušetřeno.cz kliknul “zrušit žádost a vrátit se do e-shopu”
|`canceled.aborted#loan`|zrušení obchodníkem - plátce zrušil objednávku
|`canceled.other_payment#loan`|zrušení obchodníkem - plátce chce zaplatit objednávku jinak
|`canceled.undeliverable#loan`|zrušení obchodníkem - plátce nevyzvednul zboží / nedoručitelné
|`canceled.unavailable#loan`|zrušení obchodníkem - zboží nedostupné
|`canceled.abandoned#loan`|zrušeno obchodníkem - klient nedokončil objednávku
|`canceled.changed#loan`|zrušeno obchodníkem - klient změnil objednávku
|`canceled.unprocessed#loan`|zrušeno obchodníkem - objednávku není možné vyřídit

### Mikrostavy Mall Pay | stav 6 "platba zamítnuta"

Pro zamítnuté platby rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`declined.not_started#loan`|plátce nepřešel z e-shopu na první krok v Ušetřeno.cz
|`declined.abandoned#loan`|plátce opustil v Ušetřeno.cz
|`declined.comparison#loan`|zamítnuto v Ušetřeno.cz
|`declined.expired#loan`|expirace žádosti v Ušetřeno.cz
|`declined.not_guaranteed#loan`|finanční instituce neposkyta garanci platby v limitu (timeout)
|`declined.undelivered#loan`|obchodník nedoručil zboží v limitu (timeout)

### Mikrostavy NEJsplátka | stav 10 "platba vrácena"

Pro platby, u nichž došlo k vratce, rozlišuje platební brána následující mikrostavy:

| statusDetail | popis
|---|---
|`refunded.full#loan`|provedena plná vratka (jedna nebo více částečných)
|`refunded.partial#loan`|provedena částečná vratka (jedna nebo více částečných, přičemž nebyla dosažena suma původní platby)
