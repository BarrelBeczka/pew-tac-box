# Pew-Tac-Box

Pew Tac Box to wielofunkcyjny moduł (rekwizyt) do rozgrywek airsoftowych (ASG) oparty o mikrokontroler ESP32. Stanowi on rozszerzenie sprzętowe do pracy inżynierskiej PewPal

1. Założenie projektu

- Praca offline: Pełna obsługa urządzenia bezpośrednio za pomocą fizycznych przycisków oraz wyświetlacza pozwalające na wybór trybu, odliczanie czasu, wyświetlanie statusu czy wydawanie dźwięku.
- Opcjonalna konfiguracja za pomocą telefonu: Dzięku wbudowanemu w ESP32 Wifi umożliwi to połączenie się i dzięku prostemu panelowi WWW będziemy mogli szybko zmienić parametry np zmienić czas na niestandardowy oraz umożliwi to pobranie raportu z wynikami po rozgrywce.
- Integracja z pracą inżynierską: Po zakończeniu rozgrywki moguł tworzyć będzie raport w formacie JSON który organizator rozgrywki będzie mógł wgrać do wydarzenia w aplikacji PewPal aby uczestnicy wydarzenia mogli przeglądać wyniki w historii wydarzenia

2. Tryby Pracy
- Punkt Dominacji: Przyciski niebieski i czerwony wraz z światełkami LED. Drużyna o danym kolorze wciskając przycisk włacza timer ktróry zlicza czas kontroli punktu.
- Bomba Czasowa: Uzbrajanie/Rozbrajanie za pomocą przycisku lub przycisków odliczanie czasu na wyświetlaczu oraz dźwięk z buzzera
- Licznik Odrodzeń: Odliczanie puli odrodzeń danej drużyny z sygnalizacją dźwiękową.

3. Protokoły i narzędzia

- Protokoły sprzętowe: I2C (GPIO 21 SDA, GPIO 22 SCL) odpowiadające za komunikację z wyświetlaczem, GPIO obsługujące przyciski i diody LED, PWM odpowiedzialny za generowanie sygnałów dźwiękowych na buzzerze.

- Protokoły sieciowe i dane: Wi-Fi w trybie SoftAP / STA, HTTP, JSON.

- Narzędzia: Symulator Velxio, Github, Projekt i druk 3D obudowy.

4. Planowany zestaw komponentów

- ESP32 z wbudowanym Wi-Fi
- Wyświetlacz LCD lub OLED
- 3x Przycisk chwilowy
- 2x Dioda LED + rezystory
- 1x Buzzer
- Zasilanie z powerbanka/ogniwa 18650
- Obudowa druk 3D

5. Przykładowy raport wyników (JSON)

{
  "mode": "DOMINATION",
  "alpha_sec": 1020,
  "bravo_sec": 780,
  "winner": "ALPHA"
}

