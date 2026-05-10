# JSON
## Czym jest JSON?
**JSON** _(JavaScript Object Notation)_ - tekstowy format wymiany danych używany do ich przechowywania oraz transferu. Powstał on jako alternatywa dla formatu XML. 
## Jak działa JSON?
JSON opiera się na dwóch podstawowych koncepcjach:

**Obiekty:** Zbiór par klucz-wartość otoczony nawiasami klamrowymi, gdzie klucz jest ciągiem znaków (stringiem) otoczonym podwójnym cudzysłowem, a wartość może być dowolnym dozwolonym typem danych. 

Przykład: {"imie": "Marek", "wiek": 25}

**Tablice:** Uporządkowane listy wartości otoczone nawiasami kwadratowymi. Wartości mogą być dowolnego typu (nawet mieszane) i oddzielone przecinkami. 

Przykład: ["czerwony", "zielony", "niebieski"] lub [1, 2, {"imie": "Marek"}

**WAŻNE:** Typy można ze sobą łączyć (patrz drugi przykład w Tablicach).

## Jakie typy danych obsługuje JSON?
JSON pozwala na następujące typy danych:

### Typy proste:

**String (ciąg znaków)** - zawsze w podwójnym cudzysłowie.

**Liczba** - może być całkowita lub zmiennoprzecinkowa. Format nie rozróżnia typów _int_, _double_, _float_ itd.

**Boolean (wartość logiczna)** - _true_ lub _false_.

**Null** - wartość oznaczająca _nic_.

### Struktury danych:

**Obiekt** - opisany wyżej.

**Tablica** - opisana wyżej.

## Czego nie obsługuje JSON?
JSON nie pozwala na użycie funkcji, dat, wartości _undefined_ ani komentarzy.

## Skąd wzięła się popularność formatu JSON?
**Zwięzłość:** JSON pozwala na zdecydowanie szybszy transfer przez sieć i przez swój format pliki mają mniejszy rozmiar niż XML.

**Szybkość przetwarzania:** Przeglądarki potrafią szybko i wydajnie przetworzyć JSON na obiekty JavaScript.

**Czytelność:** JSON jest bardzo naturalny w czytaniu i pisaniu dla człowieka, składnia jest przystępna, a hierarchia obiektów ułatwia rozumienie danych.

## Jak implementuje się JSON-a?
C++ nie powiada wbudowanej obsługi JSON-a, dlatego musimy zaimplementować zewnętrzną bibliotekę - w naszym projekcie korzystamy z nlohmann/json. Jej implementacja jest bardzo prosta - wystarczy pobrać plik json.hpp, wrzucić go do projektu, a następnie dodać w kodzie _**#include "json.hpp"**_. Następnie należy wczytać nasz plik JSON do programu i możemy korzystać z naszych przygotowanych plików :)
 ## Dlaczego JSON?
JSON wygrywa z plikami .txt na wielu płaszczyznach:

**Budowa:** Plik .txt jest "surowy", tzn. program musi manualnie liczyć linie, szukać średników itd. W JSON-ie dane są już sformatowane w czytelną strukturę, przez co program nie ma problemu z odczytaniem danych.

**Rozszerzalność:** W pliku .txt chęć dodania czegokolwiek w środek pliku powoduje konieczność kompletnej zmiany kodu. W JSON-ie przez istnienie klas taki problem nie istnieje - program szuka konkretnego tekstu, a nie linijki, dlatego dodanie pary w środek pliku nic nie zmieni.
**Hierarchia:** W naszym programie pytanie (obiekt nadrzędny) ma odpowiedzi (tablica podrzędna), które mają swój tekst i punktacje (obiekty zagnieżdżone w tablicy). Pliki .txt trzeba specjalnie formatować (np. oddzielać pytania znakami _#_, a odpowiedzi średnikami). JSON pozwala na grupowanie obiektów za pomocą tablic, co znacząco upraszcza strukturę kodu.

**Typy danych:** Dane z plików .txt są czytanie jako typ znakowy (string), dlatego przykładowo liczbę _15_ program traktuje jako tekst, przez co potrzebne jest pisanie funkcji konwertujących stringi na odpowiednie typy danych. JSON rozróżnia typy danych (typ String jest podawany w cudzysłowach, typ Numer bez).

**Walidacja:** Przez to, że JSON ma ściśle określoną składnię, w przypadku czeskiego błędu, tj. zapomnienie zamknięcia nawiasu lub cudzysłowu, program wykryje błąd i plik stanie się tzw. "invalid JSON", przez co łatwo jest wykryć błąd jeszcze przed skompilowaniem programu. Plik .txt zostanie przyjęty przez program za pewnik i w przypadku błędu program "wykrzaczy się" już w trakcie działania.