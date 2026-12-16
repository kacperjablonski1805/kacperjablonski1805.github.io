# Projekt 02: Wielorynkowa automatyzacja w SALESmanago i szablony HTML/CSS (6 rynków)

- **Branża:** suplementy diety i wellness, model klubowy i e-commerce na 6 rynkach europejskich
- **Rola:** lider wdrożenia odpowiedzialny za architekturę automatyzacji, kodowanie HTML/CSS i współpracę z działem IT klienta
- **Okres:** maj – grudzień 2026
- **Narzędzia:** SALESmanago, HTML/CSS, Figma, feedy XML, Python

---

## Problem

Klient przejął nowe konto SALESmanago z bazą ok. **32 000 kontaktów** na **6 rynkach językowych**, ale bez działających automatyzacji odzyskujących sprzedaż i bez ścieżki powitalnej dla nowych członków.

Klienci w tym samym kraju korzystali z różnych języków i walut, więc błąd w warunku groził wysyłką w złym języku albo kilkukrotnie do tej samej osoby. Gotowe bloki w systemie nie pozwalały obsłużyć procesu kończących się produktów, projekty maili z Figmy trzeba było wiernie zakodować w HTML/CSS, a dane ze sklepu wymagały uzgodnienia z działem IT klienta.

---

## Co zrobiłem

- Zbudowałem **39 reguł automatyzacji** dla porzuconego koszyka, porzuconego wyszukiwania i kończących się produktów na 6 rynkach, z automatycznym doborem waluty z pola kontaktu. Niepełne rekordy odciąłem, żeby nikt nie dostał maila w obcym języku.
- Zakodowałem z projektów w Figmie **18 responsywnych szablonów e-mail w 6 językach** oraz **14 kolejnych szablonów** pod jesienne ścieżki powitalne, pilnując poprawnego wyświetlania w Outlooku.
- Spisałem specyfikację danych dla działu IT klienta i plan testów. Tam, gdzie nie trzeba było czekać na programistów klienta, temat zamykałem sam w szablonach, na przykład przy różnicy między ceną zwykłą a klubową.
- Gdy przy pierwszym starcie wyszedł błąd w warunku, w kilkanaście minut wstrzymałem wysyłki, znalazłem przyczynę i w ok. 1,5 godziny poprawiłem reguły. Od tego momentu trzymaliśmy się zasady pełnych testów i uruchamiania rynek po rynku, wyłącznie po pisemnej zgodzie klienta.
- Pod koniec roku uruchomiłem 3 tematyczne ścieżki powitalne i pilnowałem pierwszych dni na żywym ruchu. Wyszło wtedy, że system klienta rejestruje nowe konta inaczej, niż wynikało z teorii. Przetestowałem poprawiony wyzwalacz bez wpływu na obecnych klientów, przełączyłem produkcję i dosłałem mail startowy pominiętym osobom.

---

## Rezultaty

- **39 aktywnych reguł** oraz ponad **30 zakodowanych szablonów HTML/CSS** objęło **100% uprawnionej bazy**, czyli ponad **26 tys. kontaktów** na 6 rynkach.
- Analiza logów po starcie wykryła problem po stronie sklepu: ok. **42% maili koszykowych** na głównym rynku nie wychodziło przez braki w feedzie produktowym. Temat udokumentowałem i przekazałem do IT klienta.
- Mail startowy w ścieżkach powitalnych osiągnął **~23,5% otwarć**, **~7,7% kliknięć** i **0 wypisów**, a pierwsze zamówienia pojawiły się już w trakcie trwania serii.

### Wnioski
Na kilku rynkach warto uruchamiać wysyłki etapami i pilnować pierwszych dni na żywym ruchu. Systemy klientów prawie zawsze zachowują się inaczej w teorii, a inaczej na żywo, na realnych kontaktach.
