# Bazownik

Aplikacja na Windows do nauki z quizów, w stylu Testownika. Działa offline, otwiera pliki JSON Testownika i może synchronizować dane między urządzeniami przez Twoje prywatne repo na GitHubie.

## Instalacja

1. Pobierz **Bazownik-Setup-4.3.0.exe** z zakładki **[Releases](../../releases/latest)**. Jest tam też wersja przenośna bez instalacji (*Bazownik-Portable*), ale otwiera się wolniej, bo przy każdym starcie się rozpakowuje.
2. Uruchom pobrany plik. Windows może pokazać okno „System Windows ochronił komputer”, bo instalator nie ma płatnego podpisu cyfrowego. Kliknij **Więcej informacji → Uruchom mimo to**.
3. Przejdź przez instalator. Na pulpicie i w menu Start pojawi się skrót **Bazownik**.

**Aktualizacje:** aplikacja sama sprawdza nowe wydania w zakładce *Releases* i proponuje **Pobierz i zainstaluj**. Quizy i postęp nauki zostają na komputerze.

## Co potrafi

**Quizy**
- Import plików JSON Testownika (także przez przeciągnięcie na okno) i starych baz Testownika z plikami `.txt`.
- Eksport do pliku Bazownika albo do formatu Testownika. Do pliku Bazownika możesz opcjonalnie dołączyć swój postęp nauki, np. żeby przenieść go na inny komputer.
- Foldery na ekranie głównym, np. jeden na przedmiot.
- Dzielenie quizu na części, łączenie kilku quizów w jedną sesję, archiwum.

**Edytor pytań**
- Typy pytań: jednokrotny i wielokrotny wybór, prawda/fałsz z wieloma stwierdzeniami, pytania otwarte i „uzupełnij luki”.
- Zdjęcia wklejasz przez **Ctrl+V**, a **Ctrl+Shift+V** wkleja listę linii jako osobne odpowiedzi (bez „a)”, „●” i podobnych).
- Wzory w wyjaśnieniach, np. `$A \setminus B$`.
- Oznaczenia pytań: gwiazdka („brak w wykładach”), zakładka („niezgodność baz / LLM”) i „do powtórzenia”. Z każdego oznaczenia możesz zrobić osobną sesję nauki.
- Własne zakładki: nadajesz im nazwę, wybierasz jedną z 20 ikon i przypisujesz je pytaniom z listy rozwijanej. Z każdej zakładki też zrobisz osobną sesję.

**Nauka**
- Powtórki do skutku z ustawianą liczbą powtórzeń i limitem.
- Wznawianie przerwanej sesji, pasek opanowania i seria dni nauki.
- Tryb egzaminu z limitem czasu i oceną.
- Tryb przeglądania z zaznaczonymi poprawnymi odpowiedziami i listą pytań z każdej zakładki.
- Podgląd poprzednich pytań (**←**) z oznaczaniem zakładkami, kopiowaniem i edycją.
- Przycisk **„Miałem rację”** po pomyłce.
- Zaznaczanie błędów w odpowiedziach otwartych.
- Skróty klawiszowe, m.in. **1–9** wybór, **Enter** sprawdź / dalej, **G** / **Z** / **R** oznaczenia, **E** edycja, **K** kopiuj.

**Synchronizacja między urządzeniami (GitHub)**
- Bazy, foldery, archiwum, postęp, seria dni, statystyki i zakładki zapisują się w Twoim prywatnym repo. Poradnik krok po kroku jest w aplikacji, w oknie **Synchronizacja**.
- Zmiany z kilku urządzeń są scalane, a nie nadpisywane.
- Bazę usuniesz na wszystkich urządzeniach albo tylko na jednym, a potem możesz ją przywrócić.
- Bez internetu uczysz się normalnie, a zmiany wysyłają się później.
- Token jest zapisywany na komputerze w postaci zaszyfrowanej, a z publicznym repo aplikacja się nie połączy.
- Zapasowo, gdy GitHub nie jest podłączony, dostępna jest synchronizacja przez OneDrive.

**Wygląd i statystyki**
- Wykresy czasu nauki, skuteczności i opanowania quizów.
- Motyw jasny i ciemny, przybliżanie przez **Ctrl + kółko myszy**.

## Wymagania

Windows 10 lub 11 (64-bit).
