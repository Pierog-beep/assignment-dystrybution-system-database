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
![alt text](kierowca-mojekonto.png)

## Kierowca
### Przyjęcie zlecenia od logistyka
Aktor: Kierowca
Zdarzenie inicjujące: Opublikowanie nowego planu transportu przez logistyka.
Warunki początkowe: Logistyk przypisał kierowcy plan transportu na dany dzień.
Przebieg podstawowy:
1. Kierowca loguje się do systemu i otwiera swój panel „Moje konto”.
2. W sekcji „Pozostałe zlecenia” przegląda przydzieloną trasę, termin oraz listę magazynów.
3. Klika przycisk „Przyjmij zlecenie”.
Warunki końcowe: Zlecenie zmienia status na „W trakcie realizacji” i zostaje aktywowane do wykonania.
![alt text](kierowca-mojekonto.png)

### Przyjmowanie towarów na samochód
Aktor: Kierowca
Zdarzenie inicjujące: Przystąpienie do załadunku w magazynie początkowym na trasie.
Warunki początkowe: Kierowca posiada aktywne zlecenie transportowe.
Przebieg podstawowy:
1. Kierowca otwiera ekran „Przyjęcie towarów” (Plan załadunku od logistyka).
2. Weryfikuje palety przygotowane w magazynie z dokumentem transportowym.
3. Zaznacza faktycznie załadowane palety na pojazd.
4. Klika przycisk „Zatwierdź załadunek”.
Przebieg alternatywny / Rozszerzenia (np. Zgłaszanie błędu):
• W przypadku przekroczenia ładowności pojazdu lub braku części palet, kierowca klika „Zatwierdź ładunek i zgłoś błąd” (przypadek Zgłaszanie błędu), przyjmując wyłącznie faktycznie załadowane towary.
Warunki końcowe: Dokument stanu ciężarówki zostaje zaktualizowany o nowo przyjęte palety.
![alt text](kierowca-przyjmij.png)

### Wydawanie towarów z samochodu
Aktor: Kierowca
Zdarzenie inicjujące: Przyjazd pojazdu do magazynu docelowego wskazanego w planie.
Warunki początkowe: Samochód zawiera towary przeznaczone do wyładunku na danym przystanku.
Przebieg podstawowy:
1. Kierowca otwiera ekran „Wydanie towarów”.
2. Przegląda plan rozładunku od logistyka dla aktualnego magazynu.
3. Zaznacza wydawane palety z listy ładunku na samochodzie.
4. Klika przycisk „Zatwierdź rozładunek”.
Warunki końcowe: Wydane towary zostają przekazane magazynierowi i usunięte z dokumentu stanu ciężarówki.
![alt text](kierowca-wydaj.png)

Zgłoszenie awarii samochodu
Aktor: Kierowca
Zdarzenie inicjujące: Wystąpienie usterki technicznej uniemożliwiającej kontynuowanie jazdy.
Warunki początkowe: Kierowca znajduje się w trakcie realizowania trasy transportowej.
Przebieg podstawowy:
1. Kierowca w oknie „Moje konto” przechodzi do sekcji „Zgłoś awarię”.
2. System automatycznie uzupełnia ID zlecenia i aktualny odcinek trasy.
3. Kierowca klika przycisk „Wyślij zgłoszenie”.
Warunki końcowe: Informacja o awarii trafia do logistyka, umożliwiając mu modyfikację planu transportu innego kierowcy.
![alt text](kierowca-mojekonto.png)