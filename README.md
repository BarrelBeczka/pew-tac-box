# Pew-Tac-Box

**Pew-Tac-Box** to wielofunkcyjny moduł (rekwizyt) do rozgrywek airsoftowych (ASG) oparty na mikrokontrolerze **ESP32**. Stanowi rozszerzenie sprzętowe do pracy inżynierskiej **PewPal**.

---

## 1. Założenia projektu

- **Praca offline:** Pełna obsługa urządzenia bezpośrednio za pomocą fizycznych przycisków oraz wyświetlacza, pozwalająca na wybór trybu, odliczanie czasu, wyświetlanie statusu i sygnalizację dźwiękową.
- **Opcjonalna konfiguracja za pomocą telefonu:** Dzięki wbudowanemu w ESP32 modułowi Wi-Fi możliwe jest połączenie z prostym panelem WWW, który pozwala szybko zmienić parametry (np. ustawić niestandardowy czas) oraz pobrać raport z wynikami po rozgrywce.
- **Integracja z pracą inżynierską:** Po zakończeniu rozgrywki moduł generuje raport w formacie `JSON`, który organizator może wgrać do wydarzenia w aplikacji **PewPal**, aby uczestnicy mogli przeglądać wyniki w historii wydarzenia.

---

## 2. Tryby pracy

- **Punkt Dominacji:** Przyciski niebieski i czerwony wraz ze światełkami LED. Drużyna o danym kolorze po wciśnięciu przycisku uruchamia timer, który zlicza czas kontroli punktu.
- **Bomba Czasowa:** Uzbrajanie i rozbrajanie za pomocą przycisku (lub przycisków), odliczanie czasu na wyświetlaczu oraz sygnalizacja dźwiękowa z buzzera.
- **Licznik Odrodzeń:** Odliczanie puli odrodzeń danej drużyny z sygnalizacją dźwiękową.

---

## 3. Protokoły i narzędzia

- **Protokoły sprzętowe:**
  - `I2C` (`GPIO 21 SDA`, `GPIO 22 SCL`) – komunikacja z wyświetlaczem,
  - `GPIO` – obsługa przycisków i diod LED,
  - `PWM` – generowanie sygnałów dźwiękowych na buzzerze.
- **Protokoły sieciowe i dane:** `Wi-Fi` (tryb `SoftAP` / `STA`), `HTTP`, `JSON`.
- **Narzędzia:** symulator **Velxio**, **GitHub**, projekt i druk 3D obudowy.

---

## 4. Planowany zestaw komponentów

- ESP32 z wbudowanym Wi-Fi
- Wyświetlacz LCD lub OLED (`I2C`)
- 3× przycisk chwilowy
- 2× dioda LED + rezystory
- 1× buzzer
- Zasilanie z powerbanka lub ogniwa 18650
- Obudowa z druku 3D

---

## 5. Przykładowy raport wyników (`JSON`)

```json
{
  "mode": "DOMINATION",
  "alpha_sec": 1020,
  "bravo_sec": 780,
  "winner": "ALPHA"
}
```

<img width="1867" height="951" alt="image" src="https://github.com/user-attachments/assets/c8d1a5a2-5a01-4ee3-9863-997a4b9d3bff" />

