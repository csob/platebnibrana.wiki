### Můžeme přijímat platby v EUR?

Ano, příchozí platby budou připisovány na váš EUR účet, nebo konvertovány do CZK a připisovány na běžný korunový účet. Vše dle vašeho rozhodnutí. Měny a účty jsou nastaveny ve Smlouvě o akceptaci platebních karet. Chcete-li změnit smlouvu, nebo nastavení služeb, kontaktujte prosím akceptacekaret@csob.cz.

### V jakých měnách je možné přijímat platby?

Na platební bráně můžete momentálně přijímat platby v českých korunách (CZK), eurech (EUR), amerických dolarech (USD), britských librách (GBP), forintech (HUF), polských zlotých (PLN), rumunských nových lei (RON), norských korunách (NOK) a švédských korunách (SEK).
Měny a účty jsou nastaveny ve Smlouvě o akceptaci platebních karet. Chcete-li změnit smlouvu, nebo nastavení služeb, kontaktujte prosím akceptacekaret@csob.cz.

### Jak jsou online platby zabezpečeny?

Komunikace platební brány s klienty je zabezpečena protokolem https. Komunikace s obchodníky je podepisována pomocí elektronických klíčů, které zabezpečují důvěryhodnost komunikace. Platební brána si tak je jista, že komunikuje s obchodníkem a současně obchodník dostává potvrzení transakcí podepsané bankou. Samotné transakce kartou online jsou pak ověřovány technologií 3D-Secure. 

### Co je 3D-Secure?

3D-Secure je systém [ověřování](Ověření-karetních-plateb) online karetních transakcí. Splňuje požadavky regulace EU – Směrnice o platebních službách (známé zejména jako [PSD2](https://eur-lex.europa.eu/legal-content/CS/TXT/PDF/?uri=CELEX:32015L2366&from=EN)).

### Jak můžeme prohlížet transakce uskutečněné na našem e-shopu? 

Transakce uskutečněné na platební bráně i na platebních terminálech najdete po přihlášení do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) (přístupové údaje najdete ve vaší smlouvě s bankou).

### Klient neodebral celou objednávku, jak mu můžeme část platby vrátit?
Použijte, prosím, funkci [`payment/refund`](Základní-metody#payment-refund-operation) a proveďte částečnou vratku. 
Případně se přihlaste se do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/), vyhledejte původní transakci a zadejte částečnou vratku. 

### Musím mít veden účet v ČSOB, aby bylo možné přijímat platby online?

Ano, podmínkou poskytování služeb akceptace karet online je vedení běžného účtu u ČSOB. V našich balíčkách služeb pro internetové obchodníky vám rádi tento účet nabídneme za zvýhodněných podmínek. 

### Funguje platební brána na tabletech a smartphonech?

Samozřejmě. Jako obchodník nemusíte technicky nic řešit, brána se automaticky přizpůsobí zařízení klienta, ať se jedná o telefon, tablet, či počítač. 

### Kdy budou na můj účet připsány karetní platby?

Platby českými kartami jsou ve většině případů připsány na účet obchodníka následující pracovní den po provedení platby na platební bráně.

### Je třeba měnit technickou implementaci, když banka zprovozní vylepšenou verzi brány s novými službami?

Rozhraní platební brány je verzované, a proto není nutné okamžitě přecházet na novou verzi. V dlouhodobém horizontu mohou nicméně zastaralé služby a funkce být odstavovány. V takovém případě budete včas informováni o nutnosti přejít na novější verzi rozhraní platební brány. 

### Je možné výpisy karetních transakcí propojit do účetnictví?

Ano, většina účetních programů podporuje import karetních výpisů v XML formátu. 

### Je možné strhnout klientovi peníze z karty až při odeslání zboží a současně mít garanci platby již v okamžiku objednávky?

Jistě. U každé transakce můžete nastavit, zda se má transakce poslat do zúčtování automaticky na konci dne, nebo manuálně. V případě manuální uzávěrky jsou prostředky garantovány (blokovány) po dobu sedmi dnů, během kterých je nutné platbu uzavřít buď v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/), nebo pomocí API platební brány.

### Transakce platebním tlačítkem ČSOB je klientem z účtu zaplacena, v ČSOB POS Merchant ji vidím jako autorizovanou, ale v mém e-shopu je transakce zamítnutá. 

Transakce platebním tlačítkem má jedno specifikum v životním cyklu - autorizovaná transakce se okamžitě dostane do stavu 8. Je možné, že váš e-shop vyhodnocuje jako "zaplaceno" pouze stavy 4 a 7. Je tedy nutné provést drobný zásah do integrace v e-shopu.

### Klient si stěžuje, že nemůže zaplatit kartou - jak můžeme zjistit, kde je problém?

Ve většině případů je problémem nepovolení internetových transakcí na kartě klienta. V takovém případě se musí klient obrátit na svoji banku a nechat online platby povolit. 

### Je možné přijímat karty i na výdejně zboží?

Samozřejmě. Výdejnu zboží je možné vybavit platebním terminálem, který vám v balíčku s akceptací karet online rádi nabídneme za zvýhodněných podmínek. Transakce online i z terminálů pak můžete jednoduše spravovat v jednom administrátorském systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) (přístupové údaje najdete ve vaší smlouvě s bankou). 

### Jaká je minimální částka pro autorizační platbu?

Doporučujeme nastavit částku vyšší než 0,41 CZK (nebo příslušný ekvivalent v cizí měně, například 0,017 EUR).

### Oznámení o změně způsobu zpracování refundací

Vážení klienti,
na základě závazných pravidel karetních asociací dochází ke změně způsobu zpracování vrácení peněz (dále jen „refundace“).

Nově bude refundace online autorizována vydavatelem karty – podobně jako běžná platba, tedy při její iniciaci. Refundy byly doposud zpracovávány asynchronně, jako advice, a proto se nemohlo stát, že by byly vydavatelem karty zamítnuty. Odpověď na požadavek payment/refund nečekala na samotné zpracování refundace, obchodník se tedy informaci ohledně skutečného stavu refundace nedozvěděl.

Nově budou vydavatelé moci poskytnout držiteli karty potvrzení prostřednictvím internetového bankovnictví nebo jiných nástrojů o tom, že žádost o vrácení peněz byla přijata. To povede ke snížení počtu dotazů souvisejících s vrácením peněz, čímž se sníží počet telefonátů do call centra na straně vydavatele karty či obchodníka, a naopak se zvýší spokojenosti držitelů karet.

Po nasazení úpravy Vám (obchodníkovi) budeme schopni vracet informaci o skutečném stavu refundace. Pokud nebude refund úspěšný, budeme rozlišovat chybu technickou a obchodní.

Platící zákazníci díky této změně získají okamžitou informaci, zda jejich žádost o online refundaci byla schválena, nebo zamítnuta. 

Je možné, že platící zákazník iniciuje více požadavků na refundaci. V případě zamítnutí refundace z technických důvodů (např. dočasná nedostupnost služby, časový limit na zpracování online refundace, chyba v síťové komunikaci) je opakování požadavku opodstatněné. Pokud je refundace zamítnuta z obchodních důvodů, opakované zasílání požadavku nemá opodstatnění. Doporučujeme tedy, abyste v případě obchodní chyby provedli maximálně ještě jeden pokus, a pokud bude také zamítnut, bude nutné refundaci vyřešit mimo platební bránu.

Z pohledu obchodníka přináší okamžité rozhodnutí jasný přehled o stavu refundací, eliminuje zbytečné manuální kroky a snižuje riziko chyb. Tím se zlepšuje efektivita interních procesů a obchodník může rychleji uzavřít případné spory, což vede k lepšímu cash flow.

#### Jak to doposud fungovalo
Doposud jste byli zvyklí použít stávající metodu payment/refund a okamžitě dostat odpověď od platební brány (v řádu milisekund), že požadavek byl přijat a začal se zpracovávat. Stav refundu jste si mohli ověřit zasláním požadavku payment/status, a pokud se jednalo o první refund, stav se po úspěšném zpracování refundu změnil ze stavu 8 (zaúčtováno) na stav 10 (refundováno). Při druhém a dalším refundu jste si však nemohli ověřit možnost zpracování refundu (transakce již byla ve stavu 10 a nedocházelo tak ke změně stavu).

#### Co se mění
- Po zavolání metody payment/refund si na výsledek počkáte o něco déle – požadavek se zpracuje u vydavatele karty.
- Odpověď od brány bude stále rychlá, ale přibude zpoždění cca 3–7 sekund, než se vrátí finální výsledek. V krajních případech vytížení se může tato doba prodloužit maximálně na 32 sekund.

V případě HTTP response code pro eAPI v intervalu 500 až 599 a resultCode 900 se jedná o technickou chybu a má smysl opakovat požadavek na refund.
U technické chyby je možné, že došlo k chybě z důvodu nedostupnosti některého ze systémů, přerušení spojení apod. Zde je tedy předpoklad, že pokud bude refund zaslán s určitým časovým rozestupem znovu, bude zpracován úspěšně. Doporučujeme tedy, abyste po určitém čase (např. po 1 hodině) zaslali požadavek na payment/refund znovu.

V případě HTTP response code pro eAPI v intervalu 200 až 299 a resultCode 190 se jedná o obchodní chybu a nemá smysl požadavek na refund opakovat několikrát.
U obchodní chyby se převážně jedná o zamítnutí ze strany vydavatele. Z minulosti máme zkušenost, že pokud byl refund zamítnut ze strany vydavatele, byly i další opakované pokusy zamítnuty. Doporučujeme tedy, abyste v případě obchodní chyby provedli ještě jeden pokus, a pokud bude také zamítnut, bude nutné refundaci vyřešit mimo platební bránu.

#### Co se v rámci požadavků karetních asociací mění
Zpracování u této operace bude synchronní, parametr paymentStatus v návratových hodnotách obsahuje finální stav platebního požadavku (Platba vrácena) nebo chybový stav. Stav platebního požadavku je také možné sledovat přes payment/status. Doba zpracování platebního požadavku je stejná jako u zpracování platebních požadavků.

Po obdržení response code ze strany platební brány musíte počítat s tím, že může přijít zamítavá odpověď od vydavatele karty. Vaše systémová logika musí umět správně reagovat na zamítnutí refundace. Tato změna se Vás nedotkne, pokud máte správně podle dokumentace na GitHubu naimplementováno eAPI verze 1.9.

Jsme přesvědčeni, že tato změna, vycházející z požadavků asociací, významně přispěje ke zlepšení zákaznické zkušenosti při refundacích.
