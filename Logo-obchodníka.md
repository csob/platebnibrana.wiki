Platební bránu lze personalizovat logem obchodníka, které se na platební bráně zobrazuje klientům. Celá platba tak pro ně bude důvěryhodnější a budou si jisti, že po přesměrování na platební bránu "jsou stále s vámi". Logo je třeba nahrát do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/).

## Požadavky na logo

**Formát:** PNG

**Podporované rozměry:** šířka 240px, výška 100px nebo šířka 480px, výška 200px

**Doporučená barva pozadí:** průhledná nebo bílá

**Maximální velikost:** 500kB

Pokud je vaše logo čtvercové nebo kruhové, umístěte jej horizontálně i vertikálně do středu. Dbejte, prosím, na volbu vhodné velikosti s ohledem na odstup od horní a spodní hrany obdélníkového prostoru pro logo, případně definovaných ochranných zón vašeho loga.

## Postup nahrání a aktivace loga v testovacím prostředí

Doporučujeme vyzkoušet logo v testovacím prostředí (volaném na `https://iapi.iplatebnibrana.csob.cz`) a odladit si jeho vzhled před nasazením do produkčního systému. Loga v testovacím systému nepodléhají schvalování v bance, můžete si tedy rychle vyzkoušet i několik vzhledů loga.

1. Logo nahrajte do systému [ČSOB POS Merchant - Testovací prostředí](https://iposman.iplatebnibrana.csob.cz/posmerchant) - sekce platební brány, z ikon akcí platební brány (vpravo) vyberte "logo"
2. Vyberte soubor loga (splňující požadavky) a pojmenujte jej ("verze"), potvrďte nahrání
3. V seznamu log se zobrazí nově nahrané logo
4. Aktivujte zobrazení loga
5. Logo se začne na platební bráně zobrazovat nejpozději do 5ti minut od aktivace v kroku 4

## Postup nahrání, schválení a aktivace loga v produkčním prostředí

V produkčním prostředí banka schvaluje loga obchodníků. Nahrávejte, prosím, pouze loga, která jste vzhledově odladili v testovacím prostředí. 

1. Logo nahrajte do systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) - sekce platební brány, z ikon akcí platební brány (vpravo) vyberte "logo"
2. Vyberte soubor loga (splňující požadavky) a pojmenujte jej ("verze"), potvrďte nahrání
3. V seznamu log se zobrazí nově nahrané logo se stavem "čeká na schválení"
4. Po schválení loga bankou je nutné aktivovat zobrazení loga na bráně
5. Logo se začne na platební bráně zobrazovat nejpozději do 5ti minut od aktivace v kroku 4

## Dočasná (např. sezónní nebo výroční) výměna loga

Chcete-li na platební bráně zobrazit jiné logo než vaše standardní (např. na Vánoce, nebo u příležitostí výročí založení firmy), nemažte původní logo, které již máte schválené. V systému může být zavedeno a schváleno více než jedno logo a v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) lze pomocí aktivace a deaktivace loga vybírat konkrétní logo k zobrazení na bráně. Následně se můžete kdykoli vrátit k původnímu logu - jedním klikem v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/), bez schvalování.

### Multibranding - podpora více logotypů pro jednoho obchodníka 

Prodáváte-li pod více značkami (např. jedna pro český a druhá pro evropský e-shop) a současně prodejcem je stále jedna firma (jedno IČO), můžete použít multibrandovou funkci brány. Od verze API 1.6 je možné ve volání [`payment/init`](Základní-metody#payment-init-operation) specifikovat, jaké se má použít logo (parametr `logoVersion`). Stejně tak můžete řídit i zobrazované barevné schéma (parametr `colorSchemeVersion`). Obchodník tak může mít schválených několik log a barevných schémat, přičemž standardně (při volání bez udání požadované verze loga nebo barevného schématu) se použije vždy to, které je v systému [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/) označeno jako "aktivní". Je-li ve volání transakce požadováno logo nebo barevné schéma, které je ve stavu "schváleno", bude zobrazeno na bráně klientovi. Je-li voláno logo nebo barevné schéma, které není schváleno, bude klientovi na bráně zobrazeno logo nebo barevné schéma, které je "aktivní". 