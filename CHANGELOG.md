# Zmiany

Wersje tej rozszerzonej integracji. Numeracja jest wspólna z oficjalną integracją ProfitEMS do wersji 0.1.0; od 0.2.0 to wersje tego repozytorium.

## 0.5.1 (2026-12-02)

- Wyraźna informacja, że projekt jest nieoficjalny i niepowiązany z PROFITEMS Sp. z o.o.: w README, w nazwie integracji i karty („ProfitEMS (nieoficjalna)”) oraz na stronie demo.
- Opis warunków użycia logo i znaku ProfitEMS: za zgodą PROFITEMS Sp. z o.o., wyłącznie do użytku prywatnego i niekomercyjnego, z możliwością cofnięcia zgody.

## 0.5.0 (2026-12-02)

### Karta
- **Ciemny motyw ProfitEMS.** Domyślnie przełącza się razem z trybem jasnym lub ciemnym Home Assistant; opcja `appearance` (`auto`, `light`, `dark`) ustawia go na stałe.
- **Wybór i kolejność sekcji.** Opcja `sections`, np. `[prices, value, bill, history]`; w edytorze lista z przełącznikami i strzałkami. Dotychczasowe opcje `show_*` nadal działają.
- **Układ obok siebie.** Gdy karta ma co najmniej ok. 760 px szerokości, przepływ ze statusem stoi po lewej, a pozostałe sekcje układają się obok w kolumnach. Opcja `layout: stack` to wyłącza.

### Inne
- Walidacja HACS w CI pomija sprawdzenie licencji: GitHub nie rozpoznaje licencji PolyForm Noncommercial.

## 0.4.0 (2026-12-01)

### Współpraca z Energy Bill
- Gdy jest zainstalowana integracja [Energy Bill](https://github.com/gratak/ha-energy-bill), karta pokazuje sekcję **Rachunek za prąd**: prognozę na okres rozliczeniowy z zakresem, postęp okresu, kwotę do zapłaty dotychczas, depozyt albo magazyn energii i bieżącą strefę z ceną zakupu.
- **Praca magazynu** zapisuje co godzinę cenę zakupu i sprzedaży z Energy Bill i wycenia ładowanie z sieci według taryfy użytkownika zamiast po RCE.

## 0.3.0 (2026-11-10)

### Dane z nowej wersji API ProfitEMS
Scalona oficjalna wersja 0.2.0 ProfitEMS:
- Liczniki energii z falownika (`energiaDzis`) do panelu Energia. Szacunek integracji zostaje tylko dla liczników, których falownik nie podaje, i ma dopisek „(szacunek)”.
- „Wartość energii dziś” (`wartoscDzis`): zysk dnia liczony przez ProfitEMS tak jak w aplikacji, z podziałem na panele, system i sprzedaż. Zeruje się o północy czasu polskiego, niezależnie od strefy czasowej Home Assistant.
- Plan na całą dobę (`planDoby`) i na jutro (`planJutro`, od 22:00); kalendarz pokazuje też plan na jutro.
- Ceny RCE z początkiem i końcem każdej godziny (`godzinyDzis`, `godzinyJutro`).

### Karta
- Nowy motyw **ProfitEMS** w barwach i ze znakiem ProfitEMS (za zgodą PROFITEMS Sp. z o.o.).
- Sekcja **Zysk dziś** z wartością z aplikacji ProfitEMS; szacunek wg RCE zostaje, gdy API jej nie podaje.
- Zakładka **Jutro** na mapie cen pokazuje plan na jutro.

### Praca magazynu
- Integracja zbiera z odczytów co 5 minut, godzina po godzinie, ile magazyn przyjął i oddał, ile z tego przeszło przez sieć, cenę RCE, tryb i poziom naładowania. Przechowuje 7 dni.
- Czujnik **Magazyn teraz** (ładowanie, rozładowanie, bez pracy) z godzinami i okresami w atrybutach.
- Sekcja w karcie: wykres dnia i lista okresów ze średnią ceną, dziś i wczoraj.

## 0.2.0 (2026-11-05)

Pierwsza rozszerzona wersja.

### Integracja
- Liczniki energii w kWh do panelu Energia, wyliczane z mocy co 5 minut, i wartość energii oddanej i pobranej wg RCE.
- Ceny ze znacznikami czasu w atrybucie `prices`, godzinowe i 15-minutowe, z obsługą zmiany czasu.
- Kalendarz z planem pracy.
- Usługa `profitems.cheapest_window`: najtańsze okno na pracę urządzenia.
- Zapytania do API tuż po nowym odczycie, co 5 minut zamiast co minutę.
- Diagnostyka bez klucza dostępu i komunikat w Naprawach, gdy bramka nie ma połączenia ponad godzinę.
- Blueprinty: urządzenie przy pełnym magazynie i nadwyżce, urządzenie w najtańszym czasie.

### Karta
- Karta `custom:profitems-card` instalowana razem z integracją, w motywach Diorama, Aurora i Foundation: przepływ energii, mapa cen RCE z planem, bilans dnia i sygnały. Motywy reagują na pogodę i porę dnia.
- Demo na przykładowych danych: https://gratak.github.io/profit_ems/demo/

### Licencja
- Zmiany od wersji 0.1.0 na licencji PolyForm Noncommercial 1.0.0; pierwotna integracja ProfitEMS zostaje na licencji MIT.

## 0.1.0 (2026-11-02)

Oficjalna integracja ProfitEMS od PROFITEMS Sp. z o.o.: czujniki tylko do odczytu z API ProfitEMS.
