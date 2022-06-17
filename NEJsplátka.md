Nákup na spotřebitelský úvěr v e-shopu je již běžnou věcí. Zákazník je ale většinou odkázán na nabídku jednoho poskytovatele úvěrů. K tomuto poskytovateli nemusí mít zákazník důvěru, nebo si není jistý výhodností nabídky. Proto jsme ve spolupráci s portálem [Ušetřeno.cz](https://www.usetreno.cz) vytvořili nový způsob platby NEJsplátka, který přímo během platby v e-shopu porovná nabídky úvěrových společností a umožní zákazníkovi získat úvěr online. 

Tato nová možnost platby je současně velice jednoduchá pro integraci do e-shopu, protože je plně integrovaná do platebního procesu na platební bráně ČSOB. Jakmile zákazník získá online půjčku, platební brána ČSOB garantuje obchodníkovi proplacení částky nákupu a zboží je možné (stejně jako v případě platebních karet) okamžitě expedovat. Proplácení transakcí, výpisy a vratky fungují stejným způsobem jako u ostatních platební metod. 

NEJsplátka je platba za nákup fyzických osob/fyzických osob podnikatelů (k soukromým účelům) pomocí srovnání půjček napojených na portál [Ušetřeno.cz](https://www.usetreno.cz). Zákazník tak má jedinečnou možnost vybrat si z nabídky poskytovatele půjček, který jeho nákup ve vašem e-shopu uhradí úvěrem. Napojení poskytovatelé půjček umožňují sjednání půjčky plně online a vše je možné tedy vyřídit rychle. V průběhu srovnávání a následně vyřizování úvěrové žádosti budete průběžně informováni o aktuálním stavu dění.
Zákazník po vybrání platební metody NEJsplátka na vašem e-shopu vstoupí přímo do prostředí [Ušetřeno.cz](https://www.usetreno.cz), platební brána na pozadí zajistí přenos potřebných informací k vyřízení platby a následné vypořádání platby obdobně, jako je tomu například u platebních karet. Vyřízená platba se tak objeví na stejném výpisu, jako ostatní platby provedené prostřednictvím platební brány.

## Výhody implementace NEJsplátky

Protože má zákazník přímo při nákupním procesu možnost vybrat si poskytovatele půjčky, nemusí nákupní proces přerušit a úvěr vyřizovat jinde, pokud mu aktuálně e-shopem nabízený poskytovatel půjčky (je-li nějaký) z různých důvodů nevyhovuje. Díky tomu očekáváme zvýšení podílu využívání nákupu na splátky. Současně s větší nabídkou poskytovatelů půjček očekáváme i zvýšení konverzního poměru do úspěšně dokončeného nákupu, neboť v případě, že bude zákazník u jednoho poskytovatele odmítnut, má stále ještě možnost vyzkoušet žádost v rámci nabídky [Ušetřeno.cz](https://www.usetreno.cz) jinde. 
Za využívání platební metody NEJsplátka nic neplatíte, služba je zdarma, naopak pro vás může být zdrojem výdělku formou provize za sjednané půjčky.

## Způsob integrace NEJsplátky do e-shopu prostřednictvím platební brány ČSOB

Chcete-li nabídnout vašim zákazníkům platbu NEJsplátka přímo v e-shopu, je třeba implementovat několik nových [API funkcí pro obsluhu NEJsplátky](Metody-pro-NEJsplátku). Implementace tohoto způsobu platby není složitá - veškerá komunikace mezi e-shopem a platební bránou nadále probíhá přes eAPI (NEJsplátka je podporována od verze 1.9). Jako obchodník nemusíte s [Ušetřeno.cz](https://www.usetreno.cz) ani jednotlivými poskytovateli půjček nijak komunikovat, platební brána veškerou komunikaci zajistí, v průběhu transakce budete informováni o jejím stavu a po provedení transakce vám oznámí její výsledek a váš e-shop dokončí obsluhu klienta. 

## Proplácení transakcí
 
Samotné zúčtování transakcí probíhá stejným způsobem jako u platebních karet a transakce najdete na stejném výpisu. Od okamžiku schválení úvěru jsou prostředky garantované, tj. můžete okamžitě expedovat zboží. Částku transakce získáte proplacenou po doručení zboží zákazníkovi.

## Jak NEJsplátka funguje z pohledu e-shopu
 
Zákazník vloží požadované zboží/služby do nákupního košíku vašeho e-shopu a při dokončování nákupu volí mezi ostatními platebními metodami v e-shopu platbu NEJsplátka. Následně e-shop volá platební bránu, která vrátí parametry pro přesměrování zákazníka do prostředí [Ušetřeno.cz](https://www.usetreno.cz). Pokud poskytnete platební bráně údaje zákazníka, které jsou nutné pro vyřízení úvěrové žádosti, můžete proces získání úvěru zjednodušit a urychlit. 

V prostředí [Ušetřeno.cz](https://www.usetreno.cz) zákazník vybírá poskytovatele půjčky, vyřizuje půjčku. Vy jste průběžně informováni pomocí stavů a mikrostavů transakce o aktuálním dění. 

Jakmile dojde ke schválení půjčky a podpisu smlouvy u vybraného poskytovatele půjčky, platební brána vám poskytne garanci zaplacení zákazníkovy objednávky, která je podmíněná doručením objednávky ke klientovi. Tento moment je chvíle pro zahájení doručení objednávky. Jakmile dojde k doručení objednávky k zákazníkovi, informujete o tom platební bránu (volání [`loan/logistics`](Metody-pro-NEJsplátku#loan-logistics-operation)) a následující pracovní den dostanete peníze na účet. Zboží je nutné doručit do 14ti dnů, jinak platbu NEJsplátka zrušíme.


Logo platební metody NEJsplátka pro umístění do e-shopu a pravidla prezentace platební metody NEJsplátka ve vašem e-shopu najdete [zde](Loga-a-prezentace-platebních-metod).
Případné vratky plateb se provádějí na úvěrový účet klienta. Stejně jako u ostatních platebních metod se vratky vypořádají prostřednictvím platební brány. Vratku lze zadat prostřednictvím eAPI, nebo ručně v [ČSOB POS Merchant](https://posman.csob.cz/posmerchant/). Vůči jedné transakci můžete poslat více vratek, nicméně vždy jen do výše původní transakce.

## Často kladené dotazy

### Za jak dlouho dostanu zaplaceno?

Vyřízení úvěru by mělo proběhnout přibližně do 30 minut a pak bude záležet na rychlosti doručení objednávky k zákazníkovi. Po potvrzení doručení objednávky k zákazníkovi získáte peníze na váš účet druhý den. 
V případech, kdy bude poskytovatel půjčky například ověřovat zákazníkův příjem, může být doba vyřízení delší než 30 minut. Technický limit je 30 dní. V tomto období, které může být pro mnohé druhy zboží příliš dlouhé, můžete transakci zrušit pomocí funkce [`loan/cancel`](Metody-pro-NEJsplátku#loan-cancel-operation).

### Proč se s proplacením objednávky čeká na doručení zboží?

Poskytovatelé půjček nechtějí financovat nákup, který zákazník ještě nemá v ruce, čímž eliminují případné vratky při nedoručení či nevyzvednutí objednávky.

### Co když objednávku nedoručím?

Pošlete do platební brány zrušení transakce ([`loan/cancel`](Metody-pro-NEJsplátku#loan-cancel-operation)). Transakce případně po třiceti dnech vyexpiruje.

### Potřebuji licenci zprostředkovatele úvěru?

Nikoli, zprostředkovatelem úvěru je Ušetřeno Finanční služby, a.s., e-shop žádnou licenci nepotřebuje.

### Mohu jako vázaný zástupce poskytovatele úvěrů využít tuto platební metodu?

Ano, pokud vám to smluvní vztah se současným poskytovatelem úvěrů nezakazuje. NEJsplátka může být komplementární platební metodou k již nabízenému nákupu na splátky ve vašem e-shopu pro případy, kdy si zákazník chce úvěr vzít od jiného poskytovatele.

### Podle čeho je nabídka úvěrů řazená?

Primární řazení je podle celkového přeplatku na zvolenou splatnost. Zákazník si řazení může změnit podle ostatních dostupných atributů, jako je výše splátky nebo rychlost vyřízení.
