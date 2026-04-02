**POZOR: tyto karty jsou určeny pouze pro použití na integračním prostředí platební brány (autorizace oproti simulátoru). V případě, že se použije číslo karty, které není v seznamu testovacích karet, je autorizace zamítnuta.**

Hledáte-li způsob, jak provést testovací transakce vyžadované bankou po uzavření smlouvy pro aktivaci plateb ve vašem e-shopu, použijte prosím [tento postup testovacího scénáře](Přechod-do-produkčního-prostředí) a pro něj vyhrazené karty.  

***

V rámci integračního prostředí provádí platební brána u testovacích karet ověření a následnou autorizaci platby oproti simulátoru. 

Výsledek ověření závisí na zvoleném čísle testovací karty. V případě, že je pro příslušnou testovací kartu vyžadováno i potvrzení platby, je zobrazena ověřovací obrazovka a zákazník zadává číselný (OTP) kód. Podle zadané hodnoty vrací simulátor výsledek ověření platby. Pokud ověření proběhne úspěšně, je následná autorizace platby závislá pouze na zadaném CVC/CVV kódu.


## Testovací karty

Následující testovací karty jsou určeny pro otestování ověření platby **prováděné z prohlížeče zákazníka**. 

| Číslo karty | Popis
|:-:|---
|**4000007000010006**|Simulace **úspěšného** ověření bez nutnosti provádět potvrzení platby zákazníkem. Pro danou kartu je vyžadováno provedení otisku prohlížeče. Pokračuje se do autorizace.
|**4000007000020005**|Simulace **neúspěšného** ověření (bez nutnosti provádět potvrzení platby zákazníkem). Pro danou kartu je vyžadováno provedení otisku prohlížeče. Nepokračuje se do autorizace.
|**4000007000030004**|Simulace ověření platby **včetně potvrzení platby** zákazníkem. Pro danou kartu je vyžadováno provedení otisku prohlížeče. Zákazníkovi se zobrazí ověřovací obrazovka pro zadání OTP kódu. V závislosti na zadané hodnotě se simuluje výsledek ověření:<br/>`1234` = úspěšné ověření (pokračuje se do autorizace)<br/>jakýkoliv jiný kód = ověření zamítnuto, nepokračuje se do autorizace.

Následující testovací karty jsou určeny pro otestování ověření platby **prováděné z mobilní aplikace s integrovaným 3DS SDK**. 

| Číslo karty | Popis
|:-:|---
|**4000007000050002**|Simulace **úspěšného** ověření bez nutnosti provádět potvrzení platby zákazníkem. Pokračuje se do autorizace.
|**4000007000060001**|Simulace **neúspěšného** ověření (bez nutnosti provádět potvrzení platby zákazníkem). Nepokračuje se do autorizace.
|**4000007000070000**|Simulace ověření platby **včetně potvrzení platby** zákazníkem. Zákazníkovi se zobrazí ověřovací obrazovka pro zadání OTP kódu. V závislosti na zadané hodnotě se simuluje výsledek ověření:<br/>`1234` = úspěšné ověření (pokračuje se do autorizace)<br/>jakýkoliv jiný kód = ověření zamítnuto, nepokračuje se do autorizace.


## Testování OneClick plateb na integračním prostředí

Pro provedení úvodní OneClick platby, při které se založí šablona platby, použijte na platební bráně kartu `4000007000030004`, zadejte libovolnou expiraci, CVC `100` a v rámci potvrzení platby zadejte OTP kód `1234`. 

U následné OneClick platby bude simulace výsledku ověření závislá na celkové částce platby - nastavte parametr `totalAmount` v rámci [`oneclick/init`](Metody-pro-OneClick-platbu#oneclick-init-operation) na příslušnou hodnotu uvedenou v tabulce níže (jedná se o celkovou cenu platby v setinách základní měny, přičemž parametr `currency` lze zvolit libovolně). 

Níže uvedené varianty umožňují otestovat jak platby vyžadující provedení otisku prohlížeče (v response na `oneclick/init` volání se vrací struktura *actions.fingerprint.browserInit*) tak platby, u kterých otisk prohlížeče není vyžadován. Tyto testy jsou určeny pro OneClick platby, u kterých je přítomen zákazník (parametr `clientInitiated` je nastaven na `true`).

| totalAmount | Popis
|:-:|---
|**100 (1 Kč) nebo 10000 (100 Kč)**|Simulace **úspěšného** ověření bez nutnosti provádět potvrzení platby zákazníkem. Pro danou kartu **je vyžadováno** provedení otisku prohlížeče. Pokračuje se do autorizace, platba je potvrzena.
|**200 (2 Kč) nebo 20000 (200 Kč)**|Simulace **neúspěšného** ověření (bez nutnosti provádět potvrzení platby zákazníkem). Pro danou kartu **je vyžadováno** provedení otisku prohlížeče. Nepokračuje se do autorizace, platba je zamítnuta.
|**300 (3 Kč) nebo 30000 (300 Kč)**|Simulace **úspěšného** ověření bez nutnosti provádět potvrzení platby zákazníkem. Pro danou kartu **není vyžadováno** provedení otisku prohlížeče. Pokračuje se do autorizace, platba je potvrzena.
|**400 (4 Kč) nebo 40000 (400 Kč)**|Simulace **neúspěšného** ověření (bez nutnosti provádět potvrzení platby zákazníkem). Pro danou kartu **není vyžadováno** provedení otisku prohlížeče. Nepokračuje se do autorizace, platba je zamítnuta.
|**500 (5 Kč) nebo 50000 (500 Kč)**|Simulace ověření platby včetně potvrzení platby zákazníkem. Pro danou kartu **není vyžadováno** provedení otisku prohlížeče. Zákazníkovi se zobrazí ověřovací obrazovka pro zadání OTP kódu. V závislosti na zadané hodnotě se simuluje výsledek ověření:<br/>`1234` = úspěšné ověření (pokračuje se do autorizace, platba je potvrzena)<br/>jakýkoliv jiný kód = ověření zamítnuto, nepokračuje se do autorizace, platba je zamítnuta.
|**XXX**|Jakákoliv částka odlišná od výše uvedených simuluje ověření platby včetně potvrzení platby zákazníkem. Pro danou kartu **je vyžadováno** provedení otisku prohlížeče. Zákazníkovi se zobrazí ověřovací obrazovka pro zadání OTP kódu. V závislosti na zadané hodnotě se simuluje výsledek ověření:<br/>`1234` = úspěšné ověření (pokračuje se do autorizace, platba je potvrzena)<br/>jakýkoliv jiný kód = ověření zamítnuto, nepokračuje se do autorizace, platba je zamítnuta.


## Testování Apple Pay a Google Pay plateb na integračním prostředí

U Apple Pay a Google Pay plateb se na integračním prostředí nepoužívá opravdové číslo karty, provádí se nahrazení testovací kartou na základě celkové částky platby - nastavte parametr `totalAmount` v rámci [`applepay/init`](Metody-pro-Apple-Pay#applepay-init-operation) nebo [`googlepay/init`](Metody-pro-Google-Pay#googlepay-init-operation) na příslušnou hodnotu uvedenou v tabulce níže (jedná se o celkovou cenu platby v setinách základní měny, přičemž parametr `currency` lze zvolit libovolně).

Níže uvedené varianty umožňují otestovat jak platby vyžadující provedení otisku prohlížeče (v response na *init* volání se vrací struktura *actions.fingerprint.browserInit*) tak platby, u kterých otisk prohlížeče není vyžadován..

| totalAmount | Popis
|:-:|---
|**100 (1 Kč) nebo 10000 (100 Kč)**|Simulace **úspěšného** ověření bez nutnosti provádět potvrzení platby zákazníkem. Pro danou kartu **je vyžadováno** provedení otisku prohlížeče. Pokračuje se do autorizace, platba je potvrzena.
|**200 (2 Kč) nebo 20000 (200 Kč)**|Simulace **neúspěšného** ověření (bez nutnosti provádět potvrzení platby zákazníkem). Pro danou kartu **je vyžadováno** provedení otisku prohlížeče. Nepokračuje se do autorizace, platba je zamítnuta.
|**300 (3 Kč) nebo 30000 (300 Kč)**|Simulace **úspěšného** ověření bez nutnosti provádět potvrzení platby zákazníkem. Pro danou kartu **není vyžadováno** provedení otisku prohlížeče. Pokračuje se do autorizace, platba je potvrzena.
|**400 (4 Kč) nebo 40000 (400 Kč)**|Simulace **neúspěšného** ověření (bez nutnosti provádět potvrzení platby zákazníkem). Pro danou kartu **není vyžadováno** provedení otisku prohlížeče. Nepokračuje se do autorizace, platba je zamítnuta.
|**500 (5 Kč) nebo 50000 (500 Kč)**|Simulace ověření platby včetně potvrzení platby zákazníkem. Pro danou kartu **není vyžadováno** provedení otisku prohlížeče. Zákazníkovi se zobrazí ověřovací obrazovka pro zadání OTP kódu. V závislosti na zadané hodnotě se simuluje výsledek ověření:<br/>`1234` = úspěšné ověření (pokračuje se do autorizace, platba je potvrzena)<br/>jakýkoliv jiný kód = ověření zamítnuto, nepokračuje se do autorizace, platba je zamítnuta. Tento scénář je **aplikovatelný pouze pro Google Pay v případě platby z prohlížeče** (karta je uložena v Google account, tzn. mimo Google wallet). Pokud je karta uložena ve wallet (u Google Pay nebo u Apple Pay), k silnému ověření již nedochází (bylo to možné pouze historicky).
|**XXX**|Jakákoliv částka odlišná od výše uvedených simuluje ověření platby včetně potvrzení platby zákazníkem. Pro danou kartu **je vyžadováno** provedení otisku prohlížeče. Zákazníkovi se zobrazí ověřovací obrazovka pro zadání OTP kódu. V závislosti na zadané hodnotě se simuluje výsledek ověření:<br/>`1234` = úspěšné ověření (pokračuje se do autorizace, platba je potvrzena)<br/>jakýkoliv jiný kód = ověření zamítnuto, nepokračuje se do autorizace, platba je zamítnuta. Tento scénář je **aplikovatelný pouze pro Google Pay v případě platby z prohlížeče** (karta je uložena v Google account, tzn. mimo Google wallet). Pokud je karta uložena ve wallet (u Google Pay nebo u Apple Pay), k silnému ověření již nedochází (bylo to možné pouze historicky).


## Testovací karty dle regionů a vydavatelů


| Číslo karty | Popis
|:-:|---
|**4407520211155310**|Určeno pro test restrikce akceptace na ČSOB karty. Tuto kartu použijí při testování jen ti obchodníci, kteří chtějí akceptovat pouze karty ČSOB. Většiny obchodníků se proto tento test netýká. 
|**4550550001000207**|Určeno pro test restrikce karty vydané v České republice a na Slovensku. Tuto kartu použijí při testování pouze obchodníci, kteří chtějí akceptovat pouze karty vydané v ČR a SR. Karta simuluje kartu vydanou v jiné evropské zemi. 
|**4543320001000205**|Určeno pro test restrikce karty vydané mimo Evropu. Karta simuluje kartu vydanou v USA.


## Pravidla pro autorizace transakcí 

### Hodnota CVC/CVV

| CVC/CVV | Popis
|:-:|---
| 200|obecné zamítnutí
| 300|nedostatek prostředků
| 400|blokovaná karta
| 500|simulace technické chyby autorizace (zobrazení výsledku až po uplynutí timeoutu cca 30 sekund)
| xxx|jakákoli hodnota mimo výše uvedené znamená **úspěšnou autorizaci** v případě použití testovacích karet uvedených výše

### Hodnota expirace karty

Lze zadat jakoukoli platnou, neexpirovanou kombinaci MM/RR. Hodnota nemá vliv na autorizaci.
