# Projekt 01: Przebudowa i skalowanie lejków sprzedażowych typu Tripwire

- **Branża:** edukacja online / produkty cyfrowe, sprzedaż stała z płatnych reklam
- **Rola:** Marketing Automation & Funnel Architect
- **Okres:** jesień 2025 – lato 2026
- **Narzędzia:** WordPress, WooCommerce, CartFlows, FluentCRM, zewnętrzne serwery SMTP, Google Sheets

---

## Problem

Główny lejek sprzedażowy zasilany reklamami balansował na progu opłacalności lub przynosił stratę. Tygodniowy ROAS utrzymywał się na poziomie **~0,8–1,1**, koszt sprzedaży (CPS) był za wysoki, a lejek generował ok. 9–13 transakcji tygodniowo.

Wyniki blokowało kilka narastających problemów technicznych: konflikty między równoległymi lejkami, błędne przekierowania, usterki sesji koszyków oraz niesprawny proces odzyskiwania porzuconych zamówień. Niespójne tagowanie w CRM powodowało dublowanie maili sprzedażowych, a specjaliści od reklam nie widzieli osobno zakupów nowych leadów i sprzedaży ze starej bazy.

---

## Co zrobiłem

Zamiast dokładać budżet do nieszczelnej ścieżki, przebudowałem cały lejek i sposób liczenia wyników w czterech etapach:

- Przebudowałem główną ścieżkę zakupową w CartFlows, łącząc produkt wejściowy, upsell i downsell w jeden spójny proces. W kolejnym kroku uruchomiłem drugi równoległy lejek Tripwire.
- Dodałem dopasowane dodatki w koszyku, czyli Order Bumps, żeby podnieść średnią wartość zamówienia bez podnoszenia kosztu ruchu z reklam.
- Usunąłem konflikty między lejkami, naprawiłem przekierowania, błędy sesji koszyków i odzyskiwanie porzuconych zamówień. Uporządkowałem tagowanie w FluentCRM, co zatrzymało dublowanie wiadomości.
- Przygotowałem dashboard w Google Sheets, który rozdzielił sprzedaż całego lejka od realnych zakupów z reklam w ciągu 7 dni od zapisu, osobno dla obu lejków.

---

## Rezultaty

| Etap prac | Zmiana w wynikach |
|---|---|
| **Punkt wyjścia** | ROAS ~0,8–1,1, czyli na granicy opłacalności lub poniżej, ok. 9–13 transakcji tygodniowo i wysoki CPS |
| **Po poprawie cen i lejka** | ROAS ustabilizował się powyżej 1,6, a potem wzrósł do 2,1–2,9. CPS spadł ponad dwukrotnie. |
| **Uruchomienie drugiego lejka** | Wolumen wzrósł do ok. 30 transakcji tygodniowo. Nowy lejek wystartował z ROAS powyżej 5,5. |
| **Dodanie Order Bumps i skalowanie** | Szczytowy ROAS powyżej 3,6, ponad 40 transakcji tygodniowo i wyraźny zysk netto z samego lejka. |

- Koszt sprzedaży (CPS) spadł o **ok. 75–80%** względem punktu wyjścia.
- Konwersja nowych leadów z reklam na zakup w ciągu 7 dni utrzymała się na poziomie **32–36%**.
- Zespół od reklam dostał rzetelne liczby ze sklepu zamiast zniekształconych danych z piksela, więc można było bezpiecznie zwiększać budżet.

### Wnioski
Nie ma sensu dokładać pieniędzy do reklam, jeśli koszyk ma błędy, a w ścieżce brakuje dosprzedaży. Najpierw trzeba uszczelnić lejek i uczciwie liczyć sprzedaż z nowych leadów.
