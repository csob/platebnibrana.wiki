Platební brána podporuje možnost rozšíření (extensions). Pomocí této funkcionality lze rozšiřovat parametry jednotlivých operací "na míru" vybraným obchodníkům tak, aby bylo možné platební bráně buď poslat nebo od ní obdržet potřebné parametry nezávisle na aktuální verzi veřejného API. Jednotlivá *extensions* jsou na sobě nezávislá, obchodník může mít povolené jedno nebo více rozšíření. O povolení jednotlivých rozšíření si, prosím, požádejte na akceptacekaret@csob.cz.

Zabezpečení přenášených parametrů u daného rozšíření je řešeno podobně jako u stávajícího API, předává se *signature* přenášených údajů, tzn. povinností protistrany je ověření podpisu. 

URL eAPI pro komunikaci s platební bránou je stále stejné, jednotlivá rozšíření jsou zaintegrována do stávajících operací, díky samostatnému podpisu a "viditelnosti" na úrovni obchodníka je tento koncept transparentní pro ostatní obchodníky používající danou verzi eAPI. 

### Dostupná rozšíření

[Detailní datum a čas zpracování a vypořádání transakce](Detailní-datum-a-čas-zpracování-a-vypořádání-transakce)

[Data o kartě pro OneClick platbu](Data-o-kartě-pro-OneClick-platbu)

[Data o kartě pro platbu na bráně](Data-o-kartě-pro-platbu-na-bráně)

[Tokenizace](Tokenizace)

[Ověřovací kód na výpis](Ověřovací-kód-na-výpis)
