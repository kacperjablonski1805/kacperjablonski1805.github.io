# Projekt 03: Migracja ActiveCampaign → Encharge, lejek wideo i dostarczalność

- **Branża:** edukacja biznesowa i marka osobista, szkolenia wideo oraz produkty cyfrowe
- **Rola:** specjalista Marketing Automation, samodzielne wdrożenie od planowania po uruchomienie
- **Okres:** marzec – maj 2026
- **Narzędzia:** Encharge, ActiveCampaign, WordPress, Elementor, DNS (SPF, DKIM, DMARC), HTML/CSS

---

## Problem

System komunikacji działający w ActiveCampaign trzeba było przenieść do **Encharge** bez utraty reputacji domeny wysyłkowej i bez przerwy w zbieraniu leadów. Jednocześnie ścieżka zapisu na newsletter miała zbędne kroki zniechęcające odbiorców, a wysyłka darmowego szkolenia wideo opierała się na zawodnym wskaźniku otwarć, który w obecnych skrzynkach pocztowych przekłamuje dane.

---

## Co zrobiłem

- Przeniosłem całą logikę komunikacji i automatyzacje z ActiveCampaign do Encharge, upraszczając układ procesów.
- Ustawiłem fundamenty dostarczalności: rekordy **SPF, DKIM i DMARC**, proces **Double Opt-in**, walidację historycznej bazy kontaktów oraz stopniowe rozgrzewanie domeny wysyłkowej.
- Skróciłem ścieżkę zapisu na newsletter, usunąłem zbędne etapy, podpiąłem zwykłe formularze w WordPressie przez Elementor i poprawiłem wygodę zapisu na landing page'ach.
- Zbudowałem 3-dniowy lejek dostarczający bezpłatne szkolenie wideo. Zrezygnowałem z uzależniania wysyłek od otwarć, dodałem wiadomości podtrzymujące zaangażowanie i rozdzieliłem część edukacyjną od oferty jednorazowej OTO.
- Zakodowałem od zera responsywne szablony e-mail w **HTML/CSS** z personalizacją, wyraźnymi przyciskami CTA, spójną stopką ze zdjęciem i podpisem oraz wymaganymi danymi adresowymi.

---

## Rezultaty

- Cały system przeszedł do Encharge bez spadku dostarczalności, z pełnym uwierzytelnianiem domeny i oczyszczoną bazą.
- Zapis na newsletter stał się prostszy dla użytkownika, a 3-dniowy lejek wideo działa przewidywalnie niezależnie od tego, jak programy pocztowe blokują piksele otwarć.
- Klient dostał spójny zestaw responsywnych szablonów HTML/CSS gotowy do dalszych kampanii.

### Wnioski
Przy zmianie narzędzia mailingowego najpierw trzeba wyczyścić bazę i rozgrzać domenę, inaczej maile wpadną do spamu. Logikę wysyłek lepiej opierać na harmonogramie i kliknięciach niż na zawodnych otwarciach.
