# Projekt 08: Przeniesienie architektury lejków i landingów na nową platformę (Marketing i IT)

- **Branża:** edukacja online / platforma kursowa z kilkudziesięcioma tysiącami aktywnych subskrybentów
- **Rola:** Systems Architect & Marketing Lead na styku marketingu i zespołu deweloperskiego
- **Okres:** listopad – grudzień 2026
- **Narzędzia:** WordPress, HTML/CSS, CartFlows, WooCommerce, FluentCRM, REST API, Git / GitHub, Python, Claude Code

---

## Problem

Klient budował od zera nową platformę kursową oraz osobną stronę pod marketing i sprzedaż. Przez lata na starej stronie narosły **setki podstron, dawnych promocji i ponad sto zbliżonych landingów** bez aktualnej mapy. Programiści nie mieli jasnej informacji, które elementy zarabiają i wymagają przeniesienia. Dodatkowo równoległa praca zespołu IT oraz marketingu groziła wzajemnym nadpisywaniem zmian.

---

## Co zrobiłem

- Zinwentaryzowałem stare zasoby i podzieliłem je na czytelne grupy: co przenosi zespół IT, co marketing, a co można wycofać. Zamiast wyceniać setki osobnych stron sprowadziłem witrynę do **14 powtarzalnych wzorców**, bo ponad 100 stron pod filmami YouTube okazało się jednym szablonem.
- Przygotowałem pakiet przekazania dla zespołu IT: wizualną mapę wszystkich lejków, wycenę element po elemencie oraz listę decyzji architektonicznych dotyczących cen, liczników i ciągłości newslettera dla dużej bazy.
- Po zbudowaniu **6 głównych lejków** przez zespół deweloperski przeprowadziłem pełne testy i odbiór wdrożeń: sprawdziłem ceny, rabaty, zgodność z Omnibus, landingi HTML/CSS na telefonie i desktopie oraz działanie formularzy.
- Wyznaczyliśmy jasną granicę odpowiedzialności między działami. Poprawki marketingowe wdrażałem przez API z kontrolą wersji w Git i przy wsparciu AI, a zmiany kodowe trafiały na jedną uporządkowaną listę zadań dla programistów.

---

## Rezultaty

- Jeszcze przed rozpoczęciem programowania **blisko 190 zbędnych lub nieaktualnych stron wycofaliśmy z migracji**, oszczędzając tygodnie pracy zespołu IT.
- W **7 dni** zamknąłem pełne testy i logikę sprzedaży wszystkich **6 głównych lejków**, porządkując zasady cenowe przed wdrożeniem nowej oprawy graficznej.
- Marketing i zespół deweloperski pracowały równolegle na jednym źródle prawdy, bez konfliktów wersji i zbędnych poprawek.

### Wnioski
Najdroższy błąd przy nowej stronie to przenoszenie wszystkiego bez selekcji. Dobra inwentaryzacja na początku oszczędza tygodnie pracy programistów, a jasny podział ról między marketingiem i IT usuwa konflikty.
