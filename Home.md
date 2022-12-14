## Vítejte ve wiki platební brány ČSOB!

:arrow_right:  _Obsah a jednotlivé články ve wiki najdete v navigačním sloupci po pravé straně_ 

## Novinky ve verzi eAPI 1.9

### Ověřování transakcí pomocí 3D Secure 2

Základní podporu 3D Secure 2, funkční na platební bráně od roku 2020, jsme výrazně rozšířili. Platební brána nyní podporuje předávání [dodatečných dat o nákupu](Dodatečná-data-o-nákupu) pro vylepšení [ověření](Ověření-karetních-plateb). Tato dodatečná data doporučujeme předávat v co největším rozsahu, protože se tím výrazně zvyšuje pravděpodobnost [ověření bez potvrzení zákazníkem](Ověření-karetních-plateb#auth-frictionless), které činí platbu pohodlnější a rychlejší.

Zásadní změna přichází v oblasti [OneClick plateb](OneClick-platba), kde je nutné rozlišovat transakce s přítomností / bez přítomnosti zákazníka a technicky umět provést ověření zákazníka v prostředí e-shopu pomocí 3D Secure. 

Podle toho, které služby platební brány používáte, si prosím prostudujte změny.

**Platba na bráně**
1. Doporučujeme předávat [dodatečná data o platbě](Ověření-karetních-plateb#auth-additional-data-intro). Zvýšíte tím šanci na [ověření bez potvrzení zákazníkem](Ověření-karetních-plateb#auth-frictionless), které činí platbu pohodlnější a rychlejší.
1. Používání Apple Pay na platební bráně nevyžaduje žádné další úpravy.

**OneClick platba**
1. Je nutné začít [rozlišovat platby za přítomnosti zákazníka a bez přítomnosti zákazníka](OneClick-platba#auth-additional-data-intro). 
1. API metody pro OneClick platbu jsme významně změnili, abychom byli schopni obsloužit ověření OneClick platby (3D Secure) [přímo v e-shopu](OneClick-platba#oneclick-cit-authentication), bez přesměrování na bránu. Prostudujte si, prosím, pečlivě [API metody pro OneClick platbu](Metody-pro-OneClick-platbu) v nové podobě.

**Apple Pay v e-shopu**
1. Máte-li Apple Pay integrovanou přímo v e-shopu, je nutné přejít na nový způsob obsluhy Apple Pay, který pracuje s dodatečnými daty o platbě [při inicializaci](Metody-pro-Apple-Pay#applepay-init-operation) Apple Pay platby. Následná zpracování transakce je nově řešeno tak, že umí obsloužit ověření transakce pomocí 3D Secure pro případ, že si vydavatel ověření vyžádá. 
1. Změněné API metody využívají stejnou logiku a transakční flow jako OneClick, tj. doporučujeme implementovat Apple Pay a OneClick současně.

Změny v ověřování karetních plateb nemají žádný dopad do platebních metod [Skip Pay](Skip-Pay), [NEJsplátka](NEJsplátka) a [Platebního tlačítka ČSOB](Platební-tlačítko-ČSOB).

***

[[img/shared/apple-pay/apple-pay-logo.png | height=38px]]

Apple Pay jsme vylepšili o vyšší úroveň zabezpečení transakcí pro asociaci Mastercard tak, aby nemuselo docházet k dodatečnému ověření a platba Apple Pay zůstala stejně pohodlná jako dosud. Pro zákazníky se nic nezmění (ti budou nadále potvrzovat Apple Pay transakce pomocí Touch ID nebo Face ID), e-shop bude nově posílat stejná bezpečnostní data jako pro běžné karetní transakce a 3D Secure 2. S tím souvisí změny v inicializaci Apple Pay transakcí, které jsou [technicky popsány zde](Metody-pro-Apple-Pay). Se současným spuštěním Google Pay jsou nyní sjednoceny procesy komunikace mezi e-shopem a platební bránou při zpracování transakcí z peněženek Apple Pay a Google Pay. Doporučujeme proto jejich implementaci najednou.

***

[[img/shared/google-pay/google-pay-logo.png | height=30px]]

API platební brány nově podporuje možnost přímo integrovat [platbu peněženkou Google Pay](Google-Pay) do e-shopu, nebo mobilní aplikace. Vaši klienti tak mohou jednoduše zaplatit pomocí karet v Google Pay a to bez opuštění e-shopu. Podporujeme jak karty v Android telefonech, tak karty uložené v Google účtu. Platba z Androidu je velice podobná jako u Apple Pay (ověření uživatele proběhne pomocí biometrie telefonu), platba v prohlížeči pomocí karty uložené v Google účtu je bez ověření na straně zákazníka, a proto musí být ověřena pomocí 3D Secure 2. 
Více informací o možnostech, které nabízí Google Pay [najdete zde](Google-Pay), specifikaci technické integrace pak v [API metodách pro Google Pay](Metody-pro-Google-Pay).


### NEJsplátka – nechte Vaše zákazníky vybrat si úvěr

API platební brány nově podporuje novou platební metodu, která umožňuje zákazníkům vybrat si úvěr během platby v e-shopu. Pokud poskytovatel úvěru umí dokončit úvěrový proces online, získává obchodník potvrzení platby ihned a může doručit zboží. K proplacení transakce na účet obchodníka pak dojde po doručení zboží zákazníkovi. Více informací, jak funguje NEJsplátka, najdete [zde](NEJsplátka), popis API metod pro NEJsplátku je pak v [technické dokumentaci](Metody-pro-NEJsplátku).
NEJsplátka je poskytována ve spolupráci s [Ušetřeno.cz](www.usetreno.cz).

### Omezení podpory hlášení tržeb EET

V souladu s rozhodnutím vlády ČR o zrušení EET dojde v dohledné době k plnému omezení EET funkčnosti na naší platební bráně. Na eAPI verzi 1.9 již není EET rozšíření podporováno, na starších verzích eAPI (verze 1.6, 1.7, 1.8) podporu ukončíme po vydání finálního vládního rozhodnutí.
 
Na upřesnění termínu pracujeme – dle vládního vyjádření očekáváme, že služba bude odstavena k 31.12.2022.  

## Podporované verze API

Nové eAPI je současnost a zároveň budoucnost komunikace mezi obchodníkem a platební bránou. Než začnete bránu do vašeho e-shopu nebo mobilní aplikace eAPI integrovat, podívejte se, prosím, na kompletní dokumentaci k eAPI mezi e-shopem a bránou a návod, jak simulovat různé transakční stavy a jaké používat testovací karty.

V současné době jsou podporovány verze 1.0, 1.5, 1.6, 1.7, 1.8 a 1.9.

| Verze eAPI | Uvedeno | Nedoporučeno | Ukončeno| Nové funkce a změny
|:---:|:--:|:---:|:---:|:---
| 1.0 | 06/2015 | 10/2018 | n/a |Výchozí verze při spuštění nové platební brány do provozu.
| 1.5 | 10/2015 | 10/2019 | n/a |Přidává opakovanou platbu (registraci a její následné provedení), umožňuje provedení částečné vratky transakce.
| 1.6 | 04/2016 | 10/2019 | n/a |Přidává datum zaúčtování (extension), umožňuje nastavit životnost transakce na bráně a možnost multibrandingu na jednom merchantID (více barevných schémat, logotypů).
| 1.7 | 01/2017 | 10/2019 | n/a |Přidává podporu [platebního tlačítka ČSOB](Platební-tlačítko-ČSOB) (jako náhradu systému PaySec). Paralelně je spouštěna podpora EET, která je dostupná v eAPI 1.6, 1.7 a 1.8. API ve verzi 1.9 EET již nepodporuje.
| 1.8 | 10/2019 | 04/2022 | n/a |Přidává podporu Apple Pay, mallpay, Platby na míru, mění algoritmus podpisu na SHA-256 a přidává povinnost předávat klientskou IP adresu při OneClick platbě. V rámci operace [`payment/init`](Základní-metody#payment-init-operation) byl zrušen parametr `description` (mění se tím i výpočet podpisu).
| 1.9 | 04/2022 | n/a | n/a |Přidává podporu Google Pay, Platby na splátky, vylepšené ověřování pomocí 3D Secure 2 a vylepšené zabezpečení Apple Pay. Již nepodporuje rozšíření pro EET (nadále dostupné na nižších API verzích).

Při nové implementaci doporučujeme vždy zvolit nejnovější dostupnou verzi API. Zejména při výrazných vylepšeních funkcí budou starší verze omezovány, protože nové verze eAPI budou reagovat mimo jiné na změny v povinných pravidlech karetních asociací. 

| Funkce | Volání | 1.0 | 1.5 | 1.6 | 1.7 | 1.8 | 1.9
|:---|:--:|:---:|:---:|:---:|:---:|:---:|:---:
| Založení platby |`payment/init`|✔️ <sup>1</sup>|✔️ <sup>1</sup>|✔️|✔️|✔️|✔️
| Opakovaná platba |`payment/recurrent`|–|✔️|–|–|–|–
| Platba na klik |`oneclick/init`|–|–|✔️<sup>2</sup>|✔️<sup>2</sup>|✔️|✔️
| Apple Pay |`applepay/init`|–|–|–|–|✔️|✔️
| Google Pay |`googlepay/init`|–|–|–|–|–|✔️
| Platba na míru |`payment/init`|–|–|–|–|✔️|✔️
| NEJsplátka |`loan/init`|–|–|–|–|–|✔️
| mallpay (resp. Skip Pay) |`mallpay/init`|–|–|–|–|✔️|✔️
| Platební tlačítko ČSOB |`button/init`|–|–|–|✔️<sup>3</sup>|✔️|✔️
| Zjištění stavu platby |`payment/status`|✔️|✔️|✔️|✔️|✔️|✔️
| Odvolání transakce |`payment/reverse`|✔️|✔️|✔️|✔️|✔️|✔️
| Zařazení transakce do zúčtování |`payment/close`|✔️ <sup>4</sup>|✔️|✔️|✔️|✔️|✔️
| Žádost o vrácení transakce |`payment/refund`|✔️ <sup>5</sup>|✔️|✔️|✔️|✔️|✔️
| Kontrola brány |`echo`|✔️|✔️|✔️|✔️|✔️|✔️
| Kontrola zákazníka |`echo/customer`|✔️<sup>6</sup>|✔️<sup>6</sup>|✔️<sup>6</sup>|✔️<sup>6</sup>|✔️|✔️
| Hlášení tržby EET | rozšíření |–|–|✔️|✔️|✔️|–<sup>7</sup>

_1) neumožňuje nastavit životnost transakce (pouze default 30 min), nepodporuje multibranding_

_2) od [eAPI 1.8](Metody-pro-OneClick-platbu) byla operace `payment/oneclick/init` přejmenována na `oneclick/init`_

_3) od [eAPI 1.8](Metody-pro-platební-tlačítko) byla operace `payment/button` přejmenována na `button/init`_

_4) eAPI 1.0 umožňuje zaúčtování jen v plné výši, verze 1.5 a novější pak i [zaúčtování platby kartou na menší částku](Zaúčtování-platby-kartou-na-menší-částku)_

_5) eAPI 1.0 umožňuje zaúčtování jen návrat (refund) v plné výši, verze 1.5 a novější pak i částečnou vratku, resp. několik po sobě jdoucích částečných vratek až do výše původní transakce_

_6) od [eAPI 1.8](Základní-metody#echo-operation) byla operace `customer/info` přejmenována na `echo/customer`_

_7) EET rozšíření není od verze 1.9 podporována. Je možné ji nadále používat ve verzích 1.6, 1.7 a 1.8_

## Chcete si jen zkusit, jak brána funguje?

Pro integraci a otestování napojení e-shopu na eAPI platební brány je pro obchodníka k dispozici integrační prostředí (tzv. iBrána) bežící na adrese `https://iapi.iplatebnibrana.csob.cz`. **iBrána není nic jiného než pískoviště otevřené na hraní - bez smlouvy a komplikací.** Dokumentaci i nástroj pro generování šifrovacích klíčů najdete tady na Gitu a můžete si naši platební bránu vyzkoušet ihned. 

V tomto prostředí je 3DS autentizace a vlastní autorizace plateb prováděna oproti simulátoru (takže prosím používejte [tyto karty](Testovací-karty)), nicméně samotná funkcionalita platební brány včetně eAPI a uživatelského rozhraní je identická s produkčním prostředím. Můžete si tak otestovat nejenom vlastní přechod z e-shopu na platební bránu a zpět (předávání parametrů pomocí API) ale i finální vzhled platební brány - zobrazení loga obchodníka a jeho kontaktních údajů, zobrazení košíku a barevného schématu.