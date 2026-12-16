# Projekt 06: Analityka marketingowa i automatyczne raportowanie w Pythonie

- **Branża:** edukacja online, lejki sprzedażowe i kampanie wydarzeniowe z ponad 640 tys. zł przeanalizowanych wydatków reklamowych
- **Rola:** specjalista ds. analityki marketingowej i raportowania
- **Okres:** lipiec – grudzień 2026
- **Narzędzia:** Python, Meta Ads, Google Ads (YouTube), GA4, FluentCRM, WooCommerce, Microsoft Excel / Google Sheets

---

## Problem

Przy wysokich miesięcznych budżetach na reklamy decyzje o wydatkach opierały się na rozbieżnych danych. Standardowe piksele przekłamywały sprzedaż i przypisywały kampaniom zakupy z innych lejków, CRM pokazywał inne liczby zapisów niż panele reklamowe, a ręczne składanie cotygodniowych raportów zabierało czas i prowadziło do pomyłek. Dodatkowo ukryte usterki w lejkach potrafiły obniżać sprzedaż mimo normalnego ruchu na stronie.

---

## Co zrobiłem

- Połączyłem dane z reklam, CRM i faktycznych wpłat w WooCommerce w jeden spójny model. Specjaliści od reklam dostali czytelny podział: jaką sprzedaż wygenerowała bezpośrednio reklama w krótkim oknie po zapisie, a jaka pochodziła z całego lejka.
- Zastąpiłem ręczne zbieranie danych skryptami w **Pythonie**. Skrypty same wyliczają ROAS, CPL i CPS, pilnują sum kontrolnych oraz generują gotowe raporty dla zarządu i zespołu od reklam.
- Przeliczyłem dwa lata wydatków na reklamy z **15 edycji i ponad 640 tys. zł budżetu**: porównałem formaty kreacji, konwersję stron zapisu oraz realny koszt pozyskania płacącego klienta w podziale na kanały i rynki.
- Regularny przegląd sprzedaży rozbitej na konkretne produkty posłużył jako system wczesnego ostrzegania. Wyłapałem dzięki niemu błędnie podpięty formularz, który blokował sprzedaż jednego z lejków, oraz budżet kierowany na nieaktualne lub wypalone reklamy.

---

## Rezultaty

- Zestawienie rok do roku potwierdziło wzrost łącznego ROAS z **~7,6 do ~9,4** oraz poprawę konwersji stron zapisu z **~28% do ~30%**.
- Analiza kanałów wykazała **ok. 2,4× wyższą jakość leada** z YouTube względem Meta i **ponad 2× wyższy koszt klienta** w kampaniach zagranicznych niż na rynku krajowym. Kreacje wideo okazały się o **ok. 1/3 tańsze** w pozyskaniu zapisu niż grafiki statyczne.
- Zatrzymaliśmy straty budżetowe na nieaktualnych kreacjach i usunęliśmy ukrytą awarię lejka, chroniąc bieżącą sprzedaż.

### Wnioski
Panel reklamowy zawsze pokazuje liczby na swoją korzyść. Dopiero zderzenie wydatków z realnymi wpłatami ze sklepu pokazuje, które kampanie faktycznie zarabiają.
