## Pracownik niezalogowany
### Zalogowanie
Aktor: Pracownik niezalogowany
Zdarzenie inicjujące: Otwarcie aplikacji / przejazd do ekranu logowania.
Warunki początkowe: Pracownik posiada aktywne konto w bazie danych oraz podany login i hasło.
Przebieg podstawowy:
1. Użytkownik wprowadza swój login (e-mail) oraz hasło w formularzu logowania.
2. Użytkownik klika przycisk „Zaloguj się”.
3. System weryfikuje poprawność danych uwierzytelniających.
4. Po pomyślnej weryfikacji system przekierowuje użytkownika do panelu głównego („Moje konto”) odpowiadającego jego roli (Właściciel, Logistyk, Magazynier, Kierowca).
Warunki końcowe: Pracownik zostaje zalogowany do systemu, uzyskując dostęp do funkcji przypisanych do jego roli.
![alt text](logowanie.png)

## Pracownik 
### Wylogowanie
Aktor: Pracownik
Zdarzenie inicjujące: Kliknięcie opcji wylogowania lub zamknięcie sesji z panelu użytkownika.
Warunki początkowe: Pracownik jest obecnie zalogowany w systemie.
Przebieg podstawowy:
1. Zalogowany pracownik naciska przycisk „wyloguj” z panelu użytkownika.
2. System unieważnia aktywną sesję użytkownika.
3. System przekierowuje użytkownika do ekranu logowania.
Warunki końcowe: Sesja pracownika zostaje bezpiecznie zakończona, a użytkownik powraca do stanu Pracownik niezalogowany.
![alt text](wlasciciel-mojekonto.png)

## Właściciel
### Dodawanie konta pracownika
Aktor: Właściciel
Zdarzenie inicjujące: Kliknięcie przycisku „Dodaj Pracownika” w module „Zarządzanie pracownikami”.
Warunki początkowe: Właściciel jest zalogowany i znajduje się w widoku zarządzania pracownikami.
Przebieg podstawowy:
1.	Właściciel naciska przycisk „Dodaj Pracownika” w module „Zarządzanie pracownikami”.
2.	Po naciśnięciu przycisku utworzony jest nowy pracownik bez danych.
3.	Inicjowany jest przypadek „Modyfikacja konta pracownika” gdzie użytkownik może wpisać nowe dane pracownika. 
4.	Uzupełnia dane osobowe i dostępowe nowego pracownika (Imię, Nazwisko, E-mail/login, Telefon, Data zatrudnienia).
5.	Wybiera stanowisko (Magazynier, Logistyk, Kierowca). 
6.	Kliknięcie przycisku „Zapisz zmiany” zatwierdza wprowadzone modyfikacje. 
Warunki końcowe: Nowy pracownik zostaje zarejestrowany w systemie z domyślnym aktywnym dostępem.
![alt text](wlasciciel-pracownicy.png)
![alt text](wlasciciel-pracownicy-edycjapracownika.png)

### Modyfikowanie konta pracownika
Aktor: Właściciel
Zdarzenie inicjujące: Kliknięcie przycisku „Edytuj” przy wybranym pracowniku na liście pracowników.
Warunki początkowe: Konto pracownika istnieje w bazie danych systemu.
Przebieg podstawowy:
1. Właściciel wyszukuje i klika przycisk „Edytuj” przy wybranym pracowniku na liście w module „Zarządzanie pracownikami”.
2. W oknie edycji dokonuje modyfikacji danych (dane osobowe lub zmiana stanowiska).
3. Kliknięcie przycisku „Zapisz zmiany” zatwierdza wprowadzone modyfikacje.
Warunki końcowe: Zaktualizowane dane pracownika zostają zapisane w bazie danych.
![alt text](wlasciciel-pracownicy.png)
![alt text](wlasciciel-pracownicy-edycjapracownika.png)

### Blokowanie konta pracownika
Aktor: Właściciel
Zdarzenie inicjujące: Kliknięcie przycisku „Zablokuj konto” w widoku edycji pracownika.
Warunki początkowe: Konto pracownika posiada status „Aktywne”. 
Przebieg podstawowy:
1. Właściciel przechodzi do edycji konta wybranego pracownika.
2. W sekcji „Dostęp do konta” klika przycisk „Zablokuj konto”. 
3. Użytkownik zostaje zablokowany i traci dostęp do konta. 
Warunki końcowe: Status konta zmienia się na „Zablokowane”. Pracownik nie może zalogować się do systemu do momentu odblokowania konta.
![alt text](wlasciciel-pracownicy.png)
![alt text](wlasciciel-pracownicy-edycjapracownika.png)

### Dodawanie magazynu 
Aktor: Właściciel
Zdarzenie inicjujące: Kliknięcie przycisku „Utwórz magazyn” w module „Zarządzanie magazynami”.
Warunki początkowe: Właściciel znajduje się w widoku zarządczym magazynów.
Przebieg podstawowy:
1. Właściciel naciska przycisk „Utwórz magazyn” w module „Zarządzanie Magazynami”.
2. Wprowadza dane adresowe magazynu (Nazwa magazynu, Miasto, Ulica i numer, Kod pocztowy).
3. Weryfikuje obsadę magazynu dodaje nowych pracowników (Kierowców i Magazynierów).
4. Klika przycisk „Utwórz magazyn”.
5. System uzupełnia w bazie danych odległość pomiędzy pozostałymi magazynami na podstawie kodu pocztowego.
Warunki końcowe: Nowa placówka magazynowa zostaje dodana do mapy magazynów wraz z kompletną obsługą personalną.
![alt text](wlasciciel-magazyny.png)
![alt text](wlasciciel-magazyny-utworzmagazy.png)

### Tworzenie umowy z klientem
Aktor: Właściciel
Zdarzenie inicjujące: Kliknięcie przycisku „Utwórz umowę” w widoku „Dokumenty”.
Warunki początkowe: Właściciel znajduje się w widoku „Dokumenty”.
Przebieg podstawowy:
1.  Właściciel naciska przycisk „Utwórz umowę”. 
2. Wprowadza dane umowy i klienta: 4-cyfrowy unikalny numer identyfikacyjny umowy, datę zawarcia, nazwę klienta, osobę kontaktową, e-mail i telefon.
3. Określa parametry dostawy: magazyn przyjmujący, magazyn wydający, datę przyjęcia towaru i datę wydania towaru.
4. Dodaje transportowane towary, podaje ilość sztuk towaru, wagę jednej sztuki towaru, kategorie wielkościową towaru.
5. System podaje liczbę palet które zajmie transport. 
6. System podaje obliczoną na podstawie dodanych produktów cenę. 
5. Klika przycisk „Utwórz umowę”.
Warunki końcowe: Umowa zostaje zapisana w systemie i udostępniona magazynierom do realizacji.
![alt text](wlasciciel-dokumenty.png)
![alt text](wlasciciel-dokumenty-tworzenieumowy.png)

### Przeglądanie dokumentów
Aktor: Właściciel
Zdarzenie inicjujące: Przejście do modułu „Dokumenty”
Warunki początkowe: W systemie istnieją zarejestrowane umowy i dokumenty transportowe.
Przebieg podstawowy:
1. Właściciel naciska na przycisk „Wybierz” przy jednej z umów w module „Dokumenty”.
2. System prezentuje szczegółowe podglądy dokumentu („Szczegóły umowy 1051”), w tym strony umowy, harmonogram dostaw oraz specyfikację towarową.
Warunki końcowe: Właściciel uzyskuje pełny wgląd w treści dokumentów oraz stan prawny i ilościowy realizowanych umów.
![alt text](wlasciciel-dokumenty.png)
![alt text](wlasciciel-dokumenty-umowa.png)

### Utwórz raport (w tym podsumowanie dochodów i kosztów)
Aktor: Właściciel
Zdarzenie inicjujące: Kliknięcie opcji „Utwórz raport” z menu administracyjnego.
Warunki początkowe: W bazie danych zgromadzone są archiwalne dane transakcyjne i kosztowe. Przypadki „Utwórz miesięczne podsumowanie dochodów i kosztów” oraz „Utwórz dniowe podsumowanie dochodów i kosztów”.
Przebieg podstawowy:
1. Właściciel otwiera moduł „Utwórz raport”.
2. W sekcji „Ustawienia raportu” wybiera typ grupowania danych (Miesięcznie / Dziennie) i wpisuje zakres dat.
3. System przelicza i wyświetla bilans finansowy (Dochody ogółem, Koszty ogółem, Wynik finansowy) oraz generuje wykresy słupkowe.
4. Właściciel klika przycisk „Utwórz raport PDF”.
Warunki końcowe: Zostaje wygenerowany dokument PDF zawierający szczegółową analizę finansową zysków i kosztów firmy.
![alt text](wlasciciel-raport.png)
