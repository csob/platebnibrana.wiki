### Iniciální integrace na eAPI, ověření podpisu

Pro napojení e-shopu na eAPI proveďte nejprve provolání operace `echo`. Otestujete si tak podepsání požadavku i ověření podpisu v odpovědi od platební brány. Provolání je možné naimplementovat jak přes `GET`, tak přes `POST` HTTP method. 

|Metoda|Popis
|---|---
|[echo](Základní-metody#echo-operation)|Operace pro ověření dostupnosti platební brány, případně pro ověření podpisu zprávy pro snazší integraci.

### Základní integrace e-shopu na platební bránu

Pro základní integraci e-shopu na platební bránu slouží operace `payment/init` a `payment/process`:

|Metoda|Popis
|---|---
|[payment/init](Základní-metody#payment-init-operation)|Založení platby na platební bráně.
|[payment/process](Základní-metody#payment-process-operation)|Přesměrování na platební bránu po předchozí inicializaci platby.

Dále je nutné naimplementovat volání následujících operací, pomocí kterých je možné řídit životní cyklus platby:

|Metoda|Popis
|---|---
|[payment/status](Základní-metody#payment-status-operation)|Zjištění stavu platby.
|[payment/reverse](Základní-metody#payment-reverse-operation)|Operace reverzuje (zruší před odesláním do zúčtování) již autorizovanou platbu.
|[payment/close](Základní-metody#payment-close-operation)|Operace zařadí autorizovanou nezaúčtovanou platbu do zúčtování.
|[payment/refund](Základní-metody#payment-refund-operation)|Operace zažádá o plný nebo částečný návrat prostředků nazpět plátci.

### Integrace metod pro OneClick platbu (oneclick@shop)

Pokud obchodník bude využívat *OneClick platbu*, musí naimplementovat následující operace `oneclick/init` a `oneclick/process`. Pomocí operace `oneclick/echo` si obchodník může ověřit stav OneClick šablony, například v případě, kdy uživateli zobrazuje stav jeho "registrovaných karet".

|Metoda| Popis
|---|---
|[oneclick/echo](Metody-pro-OneClick-platbu#oneclick-echo-operation)|Ověření stavu OneClick šablony.
|[oneclick/init](Metody-pro-OneClick-platbu#oneclick-init-operation)|Založení OneClick platby na platební bráně.
|[oneclick/process](Metody-pro-OneClick-platbu#oneclick-process-operation)|Spuštění zpracování OneClick platby.

### Integrace metod pro Apple Pay platbu (applepay@shop)

Pro platební metodu Apple Pay je potřeba, aby obchodník implementoval následující operace:

|Metoda| Popis
|---|---
|[applepay/echo](Metody-pro-Apple-Pay#applepay-echo-operation)|Získání parametrů pro inicializaci Apple Pay.
|[applepay/init](Metody-pro-Apple-Pay#applepay-init-operation)|Založení Apple Pay platby pro applepay@shop.
|[applepay/process](Metody-pro-Apple-Pay#applepay-process-operation)|Spuštění zpracování Apple Pay platby.

### Integrace metod pro Google Pay platbu (googlepay@shop)

Pro platební metodu Google Pay je potřeba, aby obchodník implementoval následující operace:

|Metoda| Popis
|---|---
|[googlepay/echo](Metody-pro-Google-Pay#googlepay-echo-operation)|Získání parametrů pro inicializaci Google Pay.
|[googlepay/init](Metody-pro-Google-Pay#googlepay-init-operation)|Založení Google Pay platby pro googlepay@shop.
|[googlepay/process](Metody-pro-Google-Pay#googlepay-process-operation)|Spuštění zpracování Google Pay platby.

### Integrace platebního tlačítka ČSOB (pt@shop)

Pro integraci platebního tlačítka pro platbu převodem z účtů ČSOB je nutné, aby obchodník naimplementoval metodu `button/init`:

|Metoda| Popis
|---|---
|[button/init](Metody-pro-platební-tlačítko#button-init-operation)|Založení platby pro platební tlačítko (pt@shop).

### Integrace metod pro mallpay platbu (mallpay@shop)

Platební metoda mallpay se od předchozích způsobů platby poněkud liší: obchodník sice nejprve založí platbu pomocí `mallpay/init` a zjišťuje její stav pomocí `payment/status`, další průběh zpracování je ale odlišný - obchodník může platbu zrušit (`mallpay/cancel`). Dále poté, co doručil nebo odeslal zboží zákazníkovi, předává na platební bránu logistický stav (`mallpay/logistics`) a odlišně se provádí i vrácení (`mallpay/refund`).

|Metoda| Popis
|---|---
|[mallpay/init](Metody-pro-platbu-mallpay#mallpay-init-operation)|Založení Odložené platby na platební bráně pro mallpay@shop.
|[mallpay/logistics](Metody-pro-platbu-mallpay#mallpay-logistics-operation)|Pomocí této operace obchodník předá údaje o doručení nebo odeslání zboží zákazníkovi, případně údaje o zrušených položkách objednávky.
|[mallpay/cancel](Metody-pro-platbu-mallpay#mallpay-cancel-operation)|Pomocí této operace může obchodník zrušit Odloženou platbu.
|[mallpay/refund](Metody-pro-platbu-mallpay#mallpay-refund-operation)|Provedení vratky u mallpay platby.

### Integrace metod pro NEJsplátku (loan@shop)

NEJsplátka je podobně jako metoda mallpay odlišná: obchodník sice nejprve založí platbu pomocí `loan/init` a zjišťuje její stav pomocí `payment/status`, další průběh zpracování je ale odlišný - obchodník může platbu zrušit (`loan/cancel`). Dále poté, co doručil nebo odeslal zboží zákazníkovi, předává na platební bránu logistický stav (`loan/logistics`) a odlišně se provádí i vrácení (`loan/refund`).

|Metoda| Popis
|---|---
|[loan/init](Metody-pro-NEJsplátku#loan-init-operation)|Založení platby typu NEJsplátka.
|[loan/logistics](Metody-pro-NEJsplátku#loan-logistics-operation)|Pomocí této operace obchodník předá údaje o doručení nebo odeslání zboží zákazníkovi.
|[loan/cancel](Metody-pro-NEJsplátku#loan-cancel-operation)|Pomocí této operace může obchodník zrušit NEJsplátku.
|[loan/refund](Metody-pro-NEJsplátku#loan-refund-operation)|Provedení vratky NEJsplátky.


### Pomocné metody

Následující operace jsou volitelné: 

|Metoda| Popis
|---|---
|[echo/customer](Základní-metody#echo-customer-operation)|Operace pro zjištění informace o uloženém zákazníkovi.





