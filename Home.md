# Wymagania wstępne do uruchomienia aplikacji
1. Wymagany jest testrpc dostępny na stronie [npmjs](https://www.npmjs.com/package/ethereumjs-testrpc). Pozwala on stworzyć środowisko testowe (deweloperskie).
2. Do kompilowania kontraktów wymagany jest kompilator solc. Instrukcja instalacji dostępna jest na stronie [solidity](http://solidity.readthedocs.io/en/v0.4.21/installing-solidity.html).
3. Narzędzie konsolowe web3j dostępne na stronie [web3j](https://docs.web3j.io/command_line.html).

# Kompilowanie kontraktów
Źródła kontraktów znajdują się w katalogu `resources`. Aby skompilować kontrakt należy w tym katalogu wykonać następującą komendę:

`solc <plik_z_kontraktem> --bin --abi --optimize -o <katalog_docelowy> --overwrite`

Skompilowane pliki zostaną zapisane w katalogu `resources/<katalog_docelowy>`. Następnie należy wygenerować javowy kod kontraktu za pomocą komendy:

`web3j solidity generate <plik_bin> <plik_abi> -p '<nazwa_pakietu>' -o <katalog_docelowy>`
 
Przy czym:
* `plik_bin` - ścieżka do pliku bin kontraktu utworzonego w poprzednim kroku
* `plik_abi` - ścieżka do pliku abi kontraktu utworzonego w poprzednim kroku
* `nazwa_pakietu` - nazwa pakietu javow'ego, do którego zostanie wygenerowany kod javo'wy kontraktu (w projekcie wykorzystywany jest pakiet o nazwie "contracts")
* `katalog_docelowy` - ścieżka do katalogu, do którego zostanie wygenerowany kod

# Uruchamianie aplikacji
W celu uruchomienia prototypu należy wykonać następujące kroki:
1. Uruchomić testrpc:

`testrpc --account="<privKey>,<weis>"`

Opcja `--account` pozwala stworzyć konto z podanym kluczem prywatnym (`privKey` - napis składający się z 64 znaków poprzedzony `0x`) i z określoną ilością wei  (`weis`). Można użyć tej opcji kilkukrotnie w celu stworzenia kilku kont. Konta można następnie dodać w pliku `resources/app.properties` poprzez dodanie następujących wpisów:

* `<nazwa_użytkownika>PrivKey=<privKey>`
* `<nazwa_użytkownika>PubKey=<pubKey>`

Przy czym:
* nazwa_użytkownika - login użytkownika
* privKey - klucz prywatny podany przy zakładaniu konta (poprzedzony `0x`)
* pubKey - klucz publiczny wygenerowany przez testrpc (poprzedzony `0x`)

Spowoduje to dodanie użytkowników w aplikacji.

2. Jeżeli nie był wcześniej kompilowany, należy skompilować kontrakt zgodnie z instrukcją opisaną w poprzedniej sekcji.

3. Uruchomić aplikację. Zostanie uruchomiony interaktywny klient konsolowy, który wyświetli dostępne opcje. Niektóre z nich wymagają podania dodatkowych parametrów co jest pokazane przy użyciu nawiasów kwadratowych (przykładowo do zalogowania wymagane jest podanie loginu, co w wyświetlanym menu pokazane jest przez wyświetlenie przy tej opcji napisu `[username]`). 