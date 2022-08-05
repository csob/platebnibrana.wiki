## Při odeslání požadavku na eAPI se vrací http status 400 (Bad request) nebo 401 (Unauthorized)

Pravděpodobně se jedná o špatný podpis požadavku. Nejčastější chyby a opomenutí jsou následující:

- řetězec pro výpočet podpisu je chybný nebo je použit špatný algoritmus pro podpis požadavku, více viz [specifikace v rámci eAPI](Podpis-požadavku-a-ověření-podpisu-odpovědi)
- používá se špatný privátní klíč obchodníka pro podpis požadavku (jedná se např. o záměnu privátního klíče pro integrační a produkční prostředí)
- v případě parametru `closePayment` u operace `payment/init` se do řetězce pro podpis nevkládá povolená hodnota `true` nebo `false` ale (v případě použití php) hodnota `1` nebo `0`

Pozn. pro eAPI 1.0 - 1.8 se vrací v případě neplatného podpisu http response kód `400 Bad request`. Od eAPI 1.9 je v případě neplatného podpisu vrácen http response kód `401 Unauthorized`, včetně detailního popisu chyby. Viz popis na stránce [Volání rozhraní eAPI](Volání-rozhraní-eAPI).

## Jaký algoritmus nastavit při vytváření a ověřování podpisu?

Pro podepisování je potřeba použít algoritmus založený na SHA-1 (pro eAPI v1.7 a nižší), nebo SHA-256 (pro eAPI v1.8 a vyšší). Například v Javě je potřeba použít při inicializaci třídy `java.security.Signature` algoritmus "SHA256withRSA", v PHP je potřeba použít pro volání funkcí `openssl_sign()` a `openssl_verify()` algoritmus "OPENSSL_ALGO_SHA256".

[Příklad podepisování v Javě](https://github.com/csob/paymentgateway/blob/master/examples/eAPI%20v1.8/java/eAPI-v18-connector/src/main/java/cz/monetplus/mips/eapi/v18/service/CryptoServiceImpl.java)

[Příklad podepisování v .NET](https://github.com/csob/paymentgateway/blob/master/examples/eAPI%20v1.8/dotNET/CsobGatewayExampleSnippet.cs)

## Kolik může košík obsahovat položek?

Ve verzi v1.0, v1.5, v1.6, v1.7, v1.8 a v1.9 musí být v košíku nejméně jedna (například "dobití kreditu"), nejvýše dvě položky (například "nákup na mujobchod" a "poštovné"). 

## Při odesílání payment/init se vrací chybový kód 900

Pozor na správné zformátování položek košíku, platební brána očekává pro parametr `cart` seznam prvků, tzn. položky musí být uzavřeny v `[` a `]`, a to i v případě, že košík obsahuje jen jednu položku.

správně: 
```
"cart":[ { "name":"Rezervace", "quantity":1, "amount":10000 } ]
```

špatně: 
```
"cart": { "name":"Rezervace", "quantity":1, "amount":10000 }
```

Pozor na formátování parametru extensions pro EET, je třeba jej formátovat také jako pole a ne jako objekt. 
```
"extensions":[ { "extension": "eetV3", "dttm": "20170125131559", "data": { "premiseId": 181, "cashRegisterId": "00/2535/CN58", "totalPrice": 17896.00 }, "signature": "base64-encoded-extension-signature" } ]
```

## Jak načíst veřejný klíč ve formátu PEM?

Veřejný klíč platební brány potřebný na straně obchodníka k ověření podpisu odpovědi je distribuován v textovém PEM formátu. Níže jsou uvedeny příklady jeho inicializace před vlastním použitím v programovacích jazycích Java, PHP a pro platformu .NET.

### JAVA

```
String publicKeyFileName = "test.pub";
String content = FileUtils.readFileToString(new File(publicKeyFileName));
content = StringUtils.remove(content, "-----BEGIN PUBLIC KEY-----");
content = StringUtils.remove(content, "-----END PUBLIC KEY-----");
X509EncodedKeySpec keySpec = new X509EncodedKeySpec(Base64.decodeBase64(content));
KeyFactory keyFactory = KeyFactory.getInstance("RSA");
PublicKey publicKey = keyFactory.generatePublic(keySpec);
```

### PHP

```
$publicKeyFileName = "test.pub";
$fp = fopen ($publicKeyFileName, "r" );
if (! $fp) {
    throw new Exception ( "Public key " . $publicKeyFileName . " not found" );
}
$content = fread ($fp, filesize ( $publicKeyFileName ) );
fclose ( $fp );
$publicKey = openssl_get_publickey ( $content );
```

### .NET

Ukázka načítání klíče pro podepisování a ověřování podpisu je [v samostatném snippetu](https://github.com/csob/paymentgateway/blob/master/examples/eAPI%20v1.8/dotNET/CsobGatewayExampleSnippet.cs).

## Při odeslání payment/process se vrací http status 404, not found

Operace [`payment/process`](https://github.com/csob/paymentgateway/wiki/Z%C3%A1kladn%C3%AD-metody#metoda-paymentprocess-) se volá pomocí http metody `GET`. Zkontrolujte, zda je poslední část url - parametr `signature` - "URL encoded". Vzhledem k tomu, že podpis požadavku je přenášen v kódování Base64, obsahuje pravděpodobně i znak `/`. Platební brána takto nesprávně formátovaný požadavek nepřijme (nemůže načíst správně parametr `signature`).

## Jaké časové pásmo použít pro vyplnění hodnoty parametru dttm?
Pro parametr `dttm` posílaný v požadavcích na platební bránu vyplňte hodnotu pro [časové pásmo `CET/CEST`](Volání-rozhraní-eAPI#dttm-validation). Stejné časové pásmo je použito pro vyplnění parametru `dttm` v odpovědích z platební brány. Přínosem pro obchodníka bude snazší orientace při dohledávání případných problémů v odesílaných požadavcích. Tento parametr je primárně použit pro výpočet podpisu.

## Jaké kódování použít pro české znaky v JSON datech?
Texty předávané v JSON požadavcích je potřeba kódovat v UTF-8.

## Založení platby proběhne neúspěšně z důvodu chybové SSL hlášky?
Je možné, že používáte nepodporovanou/starou verzi openssl, případně kryptografické protokoly SSL v2/v3, TLS v1.0 nebo TLS v1.1. Doporučujeme tedy aktualizovat verzi OpenSSL s podporou nejméně TLS v1.2 v případě výskytu níže uvedené hlášky.
```
reason: error:14077410:SSL routines:SSL23 _GET_SERVER_HELLO:sslv3 alert handshake failure
```
Integrace - TLS v1.2 vyžadováno od 12/2017

Produkce - TLS v1.2 vyžadováno od 07/2018

## Založení platby proběhne neúspěšně z důvodu nedůvěryhodného certifikátu při komunikaci s eAPI

Server obchodníka, na kterém běží jeho e-shop, komunikuje s eAPI pomocí adresy `https://api.platebnibrana.csob.cz` zabezpečené pomocí https protokolu. Obchodník na straně e-shopu v rámci integrace nastavuje nejenom adresu serveru platební brány, ale podle typu použité technologie (např. Java) musí/může provést i dodatečnou konfiguraci spočívající v přidání jednoho nebo více certifikátů, které jsou vystaveny pro `https://api.platebnibrana.csob.cz` do tzv. *truststore* souboru. Tímto způsobem je na straně e-shopu nastaveno, že při navazování bezpečného spojení s `https://api.platebnibrana.csob.cz` má e-shop tomuto serveru důvěřovat. Implementace důvěry certifikátů je na rozhodnutí programátora třetí aplikace. Doporučujeme tuto integraci z bezpečnostních důvodů používat.

Certifikát pro `https://api.platebnibrana.csob.cz` je vydáván na omezenou dobu. Aktuální platnost a výměna je popsána v následující sekci _Výměna certifikátu_.

V případě problémů s navázáním spojení s `https://api.platebnibrana.csob.cz` je potřeba stáhnout nový certifikát z [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api) včetně všech CA certifikátů, kterými je tento nový certifikát podepsán. Tento nový certifikát včetně souvisejících CA certifikátů je pak potřeba přidat do truststore souboru (např. Java).

To, zda je nutné provést výše popsané přidání jednoho nebo více certifikátů do truststore souboru, závisí na konkrétním nastavení daného systému, na němž běží e-shop obchodníka. Je možné, že systém obchodníka, na kterém běží e-shop, používá v případě Java technologie defaultní *cacerts* soubor, ve kterém jsou uloženy kořenové certifikáty dodávané v rámci instalačního balíku Javy. V takovém případě s největší pravděpodobností nebude nutné provádět žádné úpravy (nový certifikát pro `https://api.platebnibrana.csob.cz` je podepsán pomocí certifikátu certifikační autority, který je podepsán kořenovým certifikátem uloženým v tomto *cacerts* souboru, kořenový certifikát je pro původní i nový certifikát pro `https://api.platebnibrana.csob.cz` stejný). Je potřeba mít také updatovaný JAVA balíček, ve kterém jsou aktuální CA certifikáty.

### Výměna certifikátu [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api)

Týká se to zákazníků, kteří mají implementováno ověření důvěry certifikátů na [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api).

Konec platnosti serverového certifikátu je v pondělí 4. září 2022. Měsíc předem bude zde zveřejněn termín výměny serverového certifikátu za nový. Pozor s novým certifikátem se mění i všechny nadřazené CA certifikáty.

Aktuální certifikát je možné nalézt na [https://api.platebnibrana.csob.cz](https://api.platebnibrana.csob.cz/api).

Dne 01.09.2022 ve 22:00 dojde k výměně stávajících certifikátů jejichž platnost končí v pondělí 4. září 2022.
Nové certifikáty jsou zobrazeny níže, je nutné importovat oba typy(RSA + ECDSA).

RSA:
```
-----BEGIN CERTIFICATE-----
MIIHeTCCBmGgAwIBAgIQDZkyDf52G4Yb3YGs+V2lQzANBgkqhkiG9w0BAQsFADB1
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMTQwMgYDVQQDEytEaWdpQ2VydCBTSEEyIEV4dGVuZGVk
IFZhbGlkYXRpb24gU2VydmVyIENBMB4XDTIyMDcyNjAwMDAwMFoXDTIzMDcyNjIz
NTk1OVowgbYxEzARBgsrBgEEAYI3PAIBAxMCQ1oxHTAbBgNVBA8MFFByaXZhdGUg
T3JnYW5pemF0aW9uMRMwEQYDVQQFEwowMDAgMDEgMzUwMQswCQYDVQQGEwJDWjEP
MA0GA1UEBxMGUHJhZ3VlMS0wKwYDVQQKEyRDZXNrb3Nsb3ZlbnNrYSBvYmNob2Ru
aSBiYW5rYSwgYS4gcy4xHjAcBgNVBAMTFXBsYXRlYm5pYnJhbmEuY3NvYi5jejCC
ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAN5Tia1g84RLQDhQa/hzexlD
E+BjUBNHwghw11o8Gf5NfSymJAhMTCCNgI37aA2A9oupEnFse0pyYjUfNBp7SVWn
LRSkycpwlWpzQWncZA72Of4zr1nLqu5sQgWhzWQ9pNbbZj+ojK4MSDCA3DOi2CTU
OdduW+5LK1go7Vht+e95bFciglc4D2ZMsRTB0+edlGH5JHljHwNNPul3jwbuGqH1
GwDKQmrFZsIaKZ6nId/aG+EOVssDja7UHd5xf6SZl4GwhahRTsg340I3jT69eou0
LF4UVBOyv6lT+921fHmdfmr4QJn8IF+MVjBrhcN0peKm9lCypq1FQVOU1e0y+wkC
AwEAAaOCA8EwggO9MB8GA1UdIwQYMBaAFD3TUKXWoK3u80pgCmXTIdT4+NYPMB0G
A1UdDgQWBBTtky9CCbKnMo0OWW3FD7NUKBCGdTByBgNVHREEazBpghVwbGF0ZWJu
aWJyYW5hLmNzb2IuY3qCGWFwaS5wbGF0ZWJuaWJyYW5hLmNzb2IuY3qCGm9wZXIu
cGxhdGVibmlicmFuYS5jc29iLmN6ghl3d3cucGxhdGVibmlicmFuYS5jc29iLmN6
MA4GA1UdDwEB/wQEAwIFoDAdBgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIw
dQYDVR0fBG4wbDA0oDKgMIYuaHR0cDovL2NybDMuZGlnaWNlcnQuY29tL3NoYTIt
ZXYtc2VydmVyLWczLmNybDA0oDKgMIYuaHR0cDovL2NybDQuZGlnaWNlcnQuY29t
L3NoYTItZXYtc2VydmVyLWczLmNybDBKBgNVHSAEQzBBMAsGCWCGSAGG/WwCATAy
BgVngQwBATApMCcGCCsGAQUFBwIBFhtodHRwOi8vd3d3LmRpZ2ljZXJ0LmNvbS9D
UFMwgYgGCCsGAQUFBwEBBHwwejAkBggrBgEFBQcwAYYYaHR0cDovL29jc3AuZGln
aWNlcnQuY29tMFIGCCsGAQUFBzAChkZodHRwOi8vY2FjZXJ0cy5kaWdpY2VydC5j
b20vRGlnaUNlcnRTSEEyRXh0ZW5kZWRWYWxpZGF0aW9uU2VydmVyQ0EuY3J0MAkG
A1UdEwQCMAAwggF9BgorBgEEAdZ5AgQCBIIBbQSCAWkBZwB2AK33vvp8/xDIi509
nB4+GGq0Zyldz7EMJMqFhjTr3IKKAAABgjpvYnMAAAQDAEcwRQIgRm5MDgNuucpW
49kB0owv9/Q6CicsUp3mqm9zJgD9DawCIQC8TeVxeQr+7xk866mRgwkh+hCzfim4
G7hm80R5xZCgawB1ADXPGRu/sWxXvw+tTG1Cy7u2JyAmUeo/4SrvqAPDO9ZMAAAB
gjpvYmcAAAQDAEYwRAIgPYBcH8LhCX7LW6RoPX+4QMYkBMoqUg1V4u0KI/BT3TgC
IFUVj7PDjHc1gi8qtZcKj5XJMWG60NmuVwk6PyjnXl1rAHYAs3N3B+GEUPhjhtYF
qdwRCUp5LbFnDAuH3PADDnk2pZoAAAGCOm9ipAAABAMARzBFAiANtWYeMVS3/OiV
k4ltlF07c67WfdOBwIkYeh2Jp8ePQgIhAPrPL0cXtqGn9RU90jUmwJeBL0jkR3rX
IA6cwGB+PSnbMA0GCSqGSIb3DQEBCwUAA4IBAQC6O0fYNJHJ3FW2KFxeqsFunf1V
MDf0R7rJDpSonoOeUwkJa84Qfzv8cHzJV149uRztq+GOSswbFoBC1doLgh4V57YL
RgC6yHa1lrSB4X9qHHZ8ubUe3bt5DyH9X0o45w1cp1YS+gLqX09cUZiJBvY59/wo
9Mc+rqR5W+WHR778Rp7KwEkaKb67yTG7EFshAk2Dh8mM9TCvWyHoRUa4MZOKdVMO
1gOJqVV20/ayQVIMa14cAhXMKT6SnvQbZdss/JdAepVMrU1nNO8TdG6u/8V/ATI/
2vin8LDJfl4G/A9e4XLkXVKXUbRm4z8IjmbVGiPW1lFBSjCjXgm+osIOI3vN
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
MIIEtjCCA56gAwIBAgIQDHmpRLCMEZUgkmFf4msdgzANBgkqhkiG9w0BAQsFADBs
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMSswKQYDVQQDEyJEaWdpQ2VydCBIaWdoIEFzc3VyYW5j
ZSBFViBSb290IENBMB4XDTEzMTAyMjEyMDAwMFoXDTI4MTAyMjEyMDAwMFowdTEL
MAkGA1UEBhMCVVMxFTATBgNVBAoTDERpZ2lDZXJ0IEluYzEZMBcGA1UECxMQd3d3
LmRpZ2ljZXJ0LmNvbTE0MDIGA1UEAxMrRGlnaUNlcnQgU0hBMiBFeHRlbmRlZCBW
YWxpZGF0aW9uIFNlcnZlciBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoC
ggEBANdTpARR+JmmFkhLZyeqk0nQOe0MsLAAh/FnKIaFjI5j2ryxQDji0/XspQUY
uD0+xZkXMuwYjPrxDKZkIYXLBxA0sFKIKx9om9KxjxKws9LniB8f7zh3VFNfgHk/
LhqqqB5LKw2rt2O5Nbd9FLxZS99RStKh4gzikIKHaq7q12TWmFXo/a8aUGxUvBHy
/Urynbt/DvTVvo4WiRJV2MBxNO723C3sxIclho3YIeSwTQyJ3DkmF93215SF2AQh
cJ1vb/9cuhnhRctWVyh+HA1BV6q3uCe7seT6Ku8hI3UarS2bhjWMnHe1c63YlC3k
8wyd7sFOYn4XwHGeLN7x+RAoGTMCAwEAAaOCAUkwggFFMBIGA1UdEwEB/wQIMAYB
Af8CAQAwDgYDVR0PAQH/BAQDAgGGMB0GA1UdJQQWMBQGCCsGAQUFBwMBBggrBgEF
BQcDAjA0BggrBgEFBQcBAQQoMCYwJAYIKwYBBQUHMAGGGGh0dHA6Ly9vY3NwLmRp
Z2ljZXJ0LmNvbTBLBgNVHR8ERDBCMECgPqA8hjpodHRwOi8vY3JsNC5kaWdpY2Vy
dC5jb20vRGlnaUNlcnRIaWdoQXNzdXJhbmNlRVZSb290Q0EuY3JsMD0GA1UdIAQ2
MDQwMgYEVR0gADAqMCgGCCsGAQUFBwIBFhxodHRwczovL3d3dy5kaWdpY2VydC5j
b20vQ1BTMB0GA1UdDgQWBBQ901Cl1qCt7vNKYApl0yHU+PjWDzAfBgNVHSMEGDAW
gBSxPsNpA/i/RwHUmCYaCALvY2QrwzANBgkqhkiG9w0BAQsFAAOCAQEAnbbQkIbh
hgLtxaDwNBx0wY12zIYKqPBKikLWP8ipTa18CK3mtlC4ohpNiAexKSHc59rGPCHg
4xFJcKx6HQGkyhE6V6t9VypAdP3THYUYUN9XR3WhfVUgLkc3UHKMf4Ib0mKPLQNa
2sPIoc4sUqIAY+tzunHISScjl2SFnjgOrWNoPLpSgVh5oywM395t6zHyuqB8bPEs
1OG9d4Q3A84ytciagRpKkk47RpqF/oOi+Z6Mo8wNXrM9zwR4jxQUezKcxwCmXMS1
oVWNWlZopCJwqjyBcdmdqEU79OX2olHdx3ti6G8MdOu42vi/hw15UJGQmxg7kVkn
8TUoE6smftX3eg==
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
MIIDxTCCAq2gAwIBAgIQAqxcJmoLQJuPC3nyrkYldzANBgkqhkiG9w0BAQUFADBs
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMSswKQYDVQQDEyJEaWdpQ2VydCBIaWdoIEFzc3VyYW5j
ZSBFViBSb290IENBMB4XDTA2MTExMDAwMDAwMFoXDTMxMTExMDAwMDAwMFowbDEL
MAkGA1UEBhMCVVMxFTATBgNVBAoTDERpZ2lDZXJ0IEluYzEZMBcGA1UECxMQd3d3
LmRpZ2ljZXJ0LmNvbTErMCkGA1UEAxMiRGlnaUNlcnQgSGlnaCBBc3N1cmFuY2Ug
RVYgUm9vdCBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMbM5XPm
+9S75S0tMqbf5YE/yc0lSbZxKsPVlDRnogocsF9ppkCxxLeyj9CYpKlBWTrT3JTW
PNt0OKRKzE0lgvdKpVMSOO7zSW1xkX5jtqumX8OkhPhPYlG++MXs2ziS4wblCJEM
xChBVfvLWokVfnHoNb9Ncgk9vjo4UFt3MRuNs8ckRZqnrG0AFFoEt7oT61EKmEFB
Ik5lYYeBQVCmeVyJ3hlKV9Uu5l0cUyx+mM0aBhakaHPQNAQTXKFx01p8VdteZOE3
hzBWBOURtCmAEvF5OYiiAhF8J2a3iLd48soKqDirCmTCv2ZdlYTBoSUeh10aUAsg
EsxBu24LUTi4S8sCAwEAAaNjMGEwDgYDVR0PAQH/BAQDAgGGMA8GA1UdEwEB/wQF
MAMBAf8wHQYDVR0OBBYEFLE+w2kD+L9HAdSYJhoIAu9jZCvDMB8GA1UdIwQYMBaA
FLE+w2kD+L9HAdSYJhoIAu9jZCvDMA0GCSqGSIb3DQEBBQUAA4IBAQAcGgaX3Nec
nzyIZgYIVyHbIUf4KmeqvxgydkAQV8GK83rZEWWONfqe/EW1ntlMMUu4kehDLI6z
eM7b41N5cdblIZQB2lWHmiRk9opmzN6cN82oNLFpmyPInngiK3BD41VHMWEZ71jF
hS9OMPagMRYjyOfiZRYzy78aG6A9+MpeizGLYAiJLQwGXFK3xPkKmNEVX58Svnw2
Yzi9RKR/5CYrCsSXaQ3pjOLAEFe4yHYSkVXySGnYvCoCWw9E1CAx2/S6cCZdkGCe
vEsXCS+0yx5DaMkHJ8HSXPfqIbloEpw8nL+e/IBcm2PN7EeqJSdnoDfzAIJ9VNep
+OkuE6N36B9K
-----END CERTIFICATE-----
```
ECDSA:
```
-----BEGIN CERTIFICATE-----
MIIGrzCCBZegAwIBAgIQB/RtFy38JEzyz6Ps5OTPqDANBgkqhkiG9w0BAQsFADB1
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMTQwMgYDVQQDEytEaWdpQ2VydCBTSEEyIEV4dGVuZGVk
IFZhbGlkYXRpb24gU2VydmVyIENBMB4XDTIyMDcyNjAwMDAwMFoXDTIzMDcyNjIz
NTk1OVowgbYxEzARBgsrBgEEAYI3PAIBAxMCQ1oxHTAbBgNVBA8MFFByaXZhdGUg
T3JnYW5pemF0aW9uMRMwEQYDVQQFEwowMDAgMDEgMzUwMQswCQYDVQQGEwJDWjEP
MA0GA1UEBxMGUHJhZ3VlMS0wKwYDVQQKEyRDZXNrb3Nsb3ZlbnNrYSBvYmNob2Ru
aSBiYW5rYSwgYS4gcy4xHjAcBgNVBAMTFXBsYXRlYm5pYnJhbmEuY3NvYi5jejBZ
MBMGByqGSM49AgEGCCqGSM49AwEHA0IABBHaRsEw3/7Ft9NJcGzbZGH9otIbNmy1
AZoZ5QoFlqwiLKI1fCqZN4Q+pV9u/g44stJhqwQeFUAG/eKODTNrqd6jggPCMIID
vjAfBgNVHSMEGDAWgBQ901Cl1qCt7vNKYApl0yHU+PjWDzAdBgNVHQ4EFgQUZGQI
HZg6EZGvoCXNRoluE5TrXcgwcgYDVR0RBGswaYIVcGxhdGVibmlicmFuYS5jc29i
LmN6ghlhcGkucGxhdGVibmlicmFuYS5jc29iLmN6ghpvcGVyLnBsYXRlYm5pYnJh
bmEuY3NvYi5jeoIZd3d3LnBsYXRlYm5pYnJhbmEuY3NvYi5jejAOBgNVHQ8BAf8E
BAMCB4AwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMHUGA1UdHwRuMGww
NKAyoDCGLmh0dHA6Ly9jcmwzLmRpZ2ljZXJ0LmNvbS9zaGEyLWV2LXNlcnZlci1n
My5jcmwwNKAyoDCGLmh0dHA6Ly9jcmw0LmRpZ2ljZXJ0LmNvbS9zaGEyLWV2LXNl
cnZlci1nMy5jcmwwSgYDVR0gBEMwQTALBglghkgBhv1sAgEwMgYFZ4EMAQEwKTAn
BggrBgEFBQcCARYbaHR0cDovL3d3dy5kaWdpY2VydC5jb20vQ1BTMIGIBggrBgEF
BQcBAQR8MHowJAYIKwYBBQUHMAGGGGh0dHA6Ly9vY3NwLmRpZ2ljZXJ0LmNvbTBS
BggrBgEFBQcwAoZGaHR0cDovL2NhY2VydHMuZGlnaWNlcnQuY29tL0RpZ2lDZXJ0
U0hBMkV4dGVuZGVkVmFsaWRhdGlvblNlcnZlckNBLmNydDAJBgNVHRMEAjAAMIIB
fgYKKwYBBAHWeQIEAgSCAW4EggFqAWgAdQDoPtDaPvUGNTLnVyi8iWvJA9PL0RFr
7Otp4Xd9bQa9bgAAAYI6bSH2AAAEAwBGMEQCIGh6XawFQY9wVH7ZAai3ct+RKOYR
w/fSTCDj+JWQwflrAiASKrjatxP3T+sx6vAsTvoua6KnPhMqWHaXrI67R1OnXAB3
ADXPGRu/sWxXvw+tTG1Cy7u2JyAmUeo/4SrvqAPDO9ZMAAABgjptIV4AAAQDAEgw
RgIhAN9azKP++3bQipMpasXb9t1brPqOIGNmr1d8CDV6PKmWAiEAqTcp7mdEOlRo
dbslTsR/VY6D2Wibhrm/y4+tskz+UxcAdgCzc3cH4YRQ+GOG1gWp3BEJSnktsWcM
C4fc8AMOeTalmgAAAYI6bSGjAAAEAwBHMEUCIQCjtz43f4plQ5cbPjX9pYQiw9zC
5Fh6M3fEQNCXYTkbCAIgcgQCMlkJHM90cpPmMOkzG6BdK3ULOfYK41xbINIGwzEw
DQYJKoZIhvcNAQELBQADggEBAFuIyc7IXEgWGYI/nCbcXNzQUJnKsPfqt5PTONwe
rqayE+FTKz22EyJ2+xn9ZA+xvEtvtFFFHWmyTN2MQ9y/Dj/hW0iM+dWDblw6PLee
sjE0gkm078ixt4FETz+fPBOj/OX3E6t7+/adhoKTbYjDkCJxp+GWPJQAGoCbr/nR
KaZbDG8zDc5PAxhEWKxwAX8opWLD5V9i8URAqzIm4iG5uckojdsjzkbG7naLpsIY
mpRLgThOAlRs8usWOnY4PBWEM/Lem3bvuVWCOdujjJNG7IOmF/1cEfpgP5SJ6A5X
nT5jjcfNKK4LExtOeZrZaS+9pyd7FYb3LP5C2ghWWnioMSg=
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
MIIEtjCCA56gAwIBAgIQDHmpRLCMEZUgkmFf4msdgzANBgkqhkiG9w0BAQsFADBs
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMSswKQYDVQQDEyJEaWdpQ2VydCBIaWdoIEFzc3VyYW5j
ZSBFViBSb290IENBMB4XDTEzMTAyMjEyMDAwMFoXDTI4MTAyMjEyMDAwMFowdTEL
MAkGA1UEBhMCVVMxFTATBgNVBAoTDERpZ2lDZXJ0IEluYzEZMBcGA1UECxMQd3d3
LmRpZ2ljZXJ0LmNvbTE0MDIGA1UEAxMrRGlnaUNlcnQgU0hBMiBFeHRlbmRlZCBW
YWxpZGF0aW9uIFNlcnZlciBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoC
ggEBANdTpARR+JmmFkhLZyeqk0nQOe0MsLAAh/FnKIaFjI5j2ryxQDji0/XspQUY
uD0+xZkXMuwYjPrxDKZkIYXLBxA0sFKIKx9om9KxjxKws9LniB8f7zh3VFNfgHk/
LhqqqB5LKw2rt2O5Nbd9FLxZS99RStKh4gzikIKHaq7q12TWmFXo/a8aUGxUvBHy
/Urynbt/DvTVvo4WiRJV2MBxNO723C3sxIclho3YIeSwTQyJ3DkmF93215SF2AQh
cJ1vb/9cuhnhRctWVyh+HA1BV6q3uCe7seT6Ku8hI3UarS2bhjWMnHe1c63YlC3k
8wyd7sFOYn4XwHGeLN7x+RAoGTMCAwEAAaOCAUkwggFFMBIGA1UdEwEB/wQIMAYB
Af8CAQAwDgYDVR0PAQH/BAQDAgGGMB0GA1UdJQQWMBQGCCsGAQUFBwMBBggrBgEF
BQcDAjA0BggrBgEFBQcBAQQoMCYwJAYIKwYBBQUHMAGGGGh0dHA6Ly9vY3NwLmRp
Z2ljZXJ0LmNvbTBLBgNVHR8ERDBCMECgPqA8hjpodHRwOi8vY3JsNC5kaWdpY2Vy
dC5jb20vRGlnaUNlcnRIaWdoQXNzdXJhbmNlRVZSb290Q0EuY3JsMD0GA1UdIAQ2
MDQwMgYEVR0gADAqMCgGCCsGAQUFBwIBFhxodHRwczovL3d3dy5kaWdpY2VydC5j
b20vQ1BTMB0GA1UdDgQWBBQ901Cl1qCt7vNKYApl0yHU+PjWDzAfBgNVHSMEGDAW
gBSxPsNpA/i/RwHUmCYaCALvY2QrwzANBgkqhkiG9w0BAQsFAAOCAQEAnbbQkIbh
hgLtxaDwNBx0wY12zIYKqPBKikLWP8ipTa18CK3mtlC4ohpNiAexKSHc59rGPCHg
4xFJcKx6HQGkyhE6V6t9VypAdP3THYUYUN9XR3WhfVUgLkc3UHKMf4Ib0mKPLQNa
2sPIoc4sUqIAY+tzunHISScjl2SFnjgOrWNoPLpSgVh5oywM395t6zHyuqB8bPEs
1OG9d4Q3A84ytciagRpKkk47RpqF/oOi+Z6Mo8wNXrM9zwR4jxQUezKcxwCmXMS1
oVWNWlZopCJwqjyBcdmdqEU79OX2olHdx3ti6G8MdOu42vi/hw15UJGQmxg7kVkn
8TUoE6smftX3eg==
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
MIIDxTCCAq2gAwIBAgIQAqxcJmoLQJuPC3nyrkYldzANBgkqhkiG9w0BAQUFADBs
MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3
d3cuZGlnaWNlcnQuY29tMSswKQYDVQQDEyJEaWdpQ2VydCBIaWdoIEFzc3VyYW5j
ZSBFViBSb290IENBMB4XDTA2MTExMDAwMDAwMFoXDTMxMTExMDAwMDAwMFowbDEL
MAkGA1UEBhMCVVMxFTATBgNVBAoTDERpZ2lDZXJ0IEluYzEZMBcGA1UECxMQd3d3
LmRpZ2ljZXJ0LmNvbTErMCkGA1UEAxMiRGlnaUNlcnQgSGlnaCBBc3N1cmFuY2Ug
RVYgUm9vdCBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMbM5XPm
+9S75S0tMqbf5YE/yc0lSbZxKsPVlDRnogocsF9ppkCxxLeyj9CYpKlBWTrT3JTW
PNt0OKRKzE0lgvdKpVMSOO7zSW1xkX5jtqumX8OkhPhPYlG++MXs2ziS4wblCJEM
xChBVfvLWokVfnHoNb9Ncgk9vjo4UFt3MRuNs8ckRZqnrG0AFFoEt7oT61EKmEFB
Ik5lYYeBQVCmeVyJ3hlKV9Uu5l0cUyx+mM0aBhakaHPQNAQTXKFx01p8VdteZOE3
hzBWBOURtCmAEvF5OYiiAhF8J2a3iLd48soKqDirCmTCv2ZdlYTBoSUeh10aUAsg
EsxBu24LUTi4S8sCAwEAAaNjMGEwDgYDVR0PAQH/BAQDAgGGMA8GA1UdEwEB/wQF
MAMBAf8wHQYDVR0OBBYEFLE+w2kD+L9HAdSYJhoIAu9jZCvDMB8GA1UdIwQYMBaA
FLE+w2kD+L9HAdSYJhoIAu9jZCvDMA0GCSqGSIb3DQEBBQUAA4IBAQAcGgaX3Nec
nzyIZgYIVyHbIUf4KmeqvxgydkAQV8GK83rZEWWONfqe/EW1ntlMMUu4kehDLI6z
eM7b41N5cdblIZQB2lWHmiRk9opmzN6cN82oNLFpmyPInngiK3BD41VHMWEZ71jF
hS9OMPagMRYjyOfiZRYzy78aG6A9+MpeizGLYAiJLQwGXFK3xPkKmNEVX58Svnw2
Yzi9RKR/5CYrCsSXaQ3pjOLAEFe4yHYSkVXySGnYvCoCWw9E1CAx2/S6cCZdkGCe
vEsXCS+0yx5DaMkHJ8HSXPfqIbloEpw8nL+e/IBcm2PN7EeqJSdnoDfzAIJ9VNep
+OkuE6N36B9K
-----END CERTIFICATE-----
```

## Transakce platebním tlačítkem ČSOB je klientem z účtu zaplacena, v POS Merchantu ji vidím jako autorizovanou, ale v mém e-shopu je transakce zamítnuta

Transakce platebním tlačítkem má jedno specifikum v životním cyklu - autorizovaná transakce se okamžitě dostane do stavu 8. Je možné, že váš e-shop vyhodnocuje jako "zaplaceno" pouze stavy 4 a 7. Je tedy nutné provést drobný zásah do integrace v e-shopu.

## Vygenerovaný klíč nelze automaticky stáhnout v Safari prohlížeči
Místo stažení se vygenerovaný klíč v [keygen aplikaci](https://platebnibrana.csob.cz/keygen/) ve starších verzích prohlížeče Safari pouze zobrazí na stránce. Pokud nemůžete aktualizovat na novější verzi Safari, doporučujeme manuálně uložit pomocí ⌘+S.
