Využíváte-li již nyní platební bránu ČSOB GP Webpay, můžete si vybrat ze dvou způsobů přechodu na novou bránu. Zde popsaný migrační scénář je jednodušší - pro většinu obchodníků neznamená žádný vývoj, ale jen parametrizaci existující integrace platební brány v e-shopu. Mějte však, prosím, na paměti, že nové funkce již nebudou na tomto rozhraní platební brány podporovány. Pokud by ve Vašem e-shopu i zde popsaný scénář znamenal větší vývoj, doporučujeme přejít rovnou na nové eAPI platební brány, které je nyní [dostupné již ve verzi v1.9](https://github.com/csob/paymentgateway/wiki) a podporuje nejen platby kartou, ale i platby pomocí Google Pay, Apple Pay, Skip Pay a platební tlačítko ČSOB.

Oba migrační přístupy můžete samozřejmě kombinovat. Přejít na novou platební bránu změnou parametrů můžete ihned dle tohoto návodu. Následně můžete vyvinout integraci [nového eAPI](https://github.com/csob/paymentgateway/wiki) a po otestování přejít na nové rozhraní, které i pro vás bude základem pro nové, pohodlnější, způsoby placení pro vaše klienty.

Pokud ve vašem e-shopu používáte SOAP rozhraní původní platební brány GP Webpay pro zjišťování stavů objednávek, implementujte, prosím, rovnou nové eAPI, protože Legacy API tuto funkci nemá.

Přechod z brány GP Webpay je velice jednoduchý. Stačí následovat tyto tři kroky:

### 1. Vygenerujte si nové klíče a zaveďte je do vašeho systému 

Nejdříve vyměňte veřejný klíč platební brány. Nový si [stáhněte zde z Gitu](https://github.com/csob/paymentgateway/tree/master/). 

Svou vlastní dvojici klíčů si vygenerujte na [https://platebnibrana.csob.cz/keygen/](https://platebnibrana.csob.cz/keygen/). Jako e-mail zadejte technický kontakt, který jste uvedli při podpisu dodatku ke smlouvě. Jako merchantID uveďte ID, které vidíte v přehledu platebních bran systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) v prvním sloupci zleva (začíná vždy M1E3CB a následují 4 číslice). Privátní klíč se uloží do souboru na vašem počítači, veřejný klíč se odešle zabezpečeným kanálem na platební bránu. Privátní klíč zaveďte do svého systému, nový veřejný klíč potvrďte v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) pomocí jednorázového kódu, který vám přijde na kontaktní e-mail.

### 2. Změňte nastavení volání platební brány (endpoint) a ID obchodníka (merchantID)

Platební bránu nově volejte na `https://platebnibrana.csob.cz/pay/entry/merchant`

*Poznámka: platební brána podporuje zpracování požadavků jak pomocí metody GET, tak pomocí POST. V případě, že je použita metoda GET, do výsledné URL se doplní parametry, např.* 

```
https://platebnibrana.csob.cz/pay/entry/merchant?AMOUNT=12300&MERCHANTNUMBER=...
```

*V případě, že je použita metoda POST, posílají se parametry v těle požadavku jako "form-url-encoded" hodnoty. Zvolená metoda závisí na zvoleném řešení/pluginu použitém pro napojení e-shopu na GP Webpay.*

ID obchodníka (merchantID) nahraďte za ID, které jste používali již při generování klíčů (začíná vždy M1E3CB a následují 4 číslice). Pozor! Se starým číslem obchodníka nebudou platby fungovat!

Pokud jsou tato nastavení ve vašem systému parametrizovatelna, nebudete muset nic programovat.

### 3. Nahrajte do nové platební brány logo vašeho e-shopu nebo aplikace 

Do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) nahrajte logo, které se bude na nové platební bráně zobrazovat klientům. Celá platba tak pro ně bude důvěryhodnější a budou si jisti, že po přesměrování na platební bránu "jsou stále s vámi".

Pokud vlastní logo nenahrajete, bude brána při transakcích zobrazovat výchozí logo stylizující nákupní košík.

Požadavky na soubor loga naleznete v kapitole [Logo obchodníka](Logo-obchodníka). Logo podléhá schválení bankou, které zpravidla proběhne do následujícího pracovního dne. Doporučujeme proto logo vložit do systému co nejdříve. 

_A to je vše. Teď si ještě vyzkoušejte platbu a pokud vše funguje, nic vám nebrání v používání naší nové platební brány. Pokud se náhodou něco nezdařilo, podívejte se, prosím, do [Technických FAQ](Časté-technické-dotazy)._

### 4. Testovací prostředí - vyzkoušejte si vše nanečisto

Použijte generátor klíčů pro testovací prostředí [https://iplatebnibrana.csob.cz/keygen/](https://iplatebnibrana.csob.cz/keygen/). Vygenerovaný veřejný klíč je po odeslání do banky automaticky schválen. Nemusíte tedy nic potvrzovat.

Adresa platební brány pro testovací prostředí je `https://iplatebnibrana.csob.cz/pay/entry/merchant`