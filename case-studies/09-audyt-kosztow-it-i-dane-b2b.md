# Projekt 09: Optymalizacja kosztów narzędzi IT i porządkowanie baz danych (B2B/B2C)

Dwa krótsze przykłady z bieżącej pracy nad higieną narzędzi i baz danych, które obniżyły koszty utrzymania oraz poprawiły jakość leadów dla działu sprzedaży.

---

## Część A: Wyłączenie zbędnych narzędzi i audyt kosztów SaaS

- **Branża:** edukacja online, baza ponad 50 tys. kontaktów i ponad 200 działających automatyzacji
- **Rola:** audytor systemów i specjalista Marketing Automation

### Problem
Klient od miesięcy opłacał dwa dodatkowe narzędzia, czyli system mailingowy i platformę integracyjną, wyłącznie z obawy, że ich wyłączenie przerwie dopływ leadów z głównego formularza albo zaburzy pracę obecnego CRM.

### Co zrobiłem i jaki był efekt
- Zamiast przepinać integracje w ciemno, sprawdziłem rzeczywisty przepływ ruchu na produkcji. Okazało się, że formularz od dawna przekazuje leady bezpośrednio do docelowego CRM, a większość starych scenariuszy nie jest używana od miesięcy.
- Przejrzałem **ponad 220 działających automatyzacji**, bezpiecznie zarchiwizowałem blisko **1 000 kontaktów** bez wyzwalania niechcianych wysyłek i wyłączyłem stare połączenia.
- Wynik: **0 awarii, 0 utraconych leadów** oraz bezpieczne zamknięcie **2 zbędnych płatnych abonamentów**, GetResponse i Make.

---

## Część B: Porządkowanie danych i odsiew botów w B2B/B2C

- **Branża:** organizator eventów, gier terenowych i integracji firmowych w modelu B2C i B2B
- **Rola:** samodzielny opiekun CRM, segmentacji danych i kampanii mailowych

### Problem
Sklep nie zbierał adresów zamieszkania, co blokowało wysyłki regionalne B2C. Przed ważną kampanią świąteczną B2B konto mailingowe osiągnęło limit abonamentu, co groziło natychmiastową podwyżką stałych opłat. Dodatkowo w raportach B2B firmowe skanery bezpieczeństwa klikały wszystkie linki, przez co zespół sprzedaży otrzymywał zafałszowane listy zainteresowanych firm.

### Co zrobiłem i jaki był efekt
- Wyprowadziłem podział geograficzny klientów bezpośrednio z historii zamówień. Przypisałem **ok. 1,4 tys. opłaconych klientów do 12 grup lokalizacyjnych** bez zbierania nowych danych i uporządkowałem pełną bazę B2C liczącą ponad 4 tys. osób.
- Zamiast przechodzić na droższy plan cenowy, bezpiecznie odseparowałem **ok. 2,4 tys. długo nieaktywnych rekordów** z zachowaniem historii. Zwolniło to miejsce na import ponad **2,3 tys. nowych kontaktów B2B** w dotychczasowej cenie abonamentu.
- Po pierwszej wysyłce B2B ze **100% dostarczalnością, 0 wypisów i CTOR ~33%** uprościłem układ maila pod realne zachowania odbiorców. W kolejnej kampanii z **~98% dostarczalnością, ~24% otwarć i 0 spamu** oddzieliłem ruch automatycznych skanerów, ponad 30 botów, i przekazałem sprzedaży czystą listę blisko **30 zweryfikowanych, zainteresowanych odbiorców**.

### Wnioski
Regularny przegląd narzędzi i bazy to najprostszy sposób na cięcie stałych kosztów bez ryzyka dla sprzedaży. W B2B surowe kliknięcia potrafią zmylić, więc przed przekazaniem listy handlowcom trzeba odsiać ruch automatyczny.
