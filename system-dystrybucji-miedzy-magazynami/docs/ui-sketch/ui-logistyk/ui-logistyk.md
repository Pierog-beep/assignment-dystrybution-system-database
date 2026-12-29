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

## Logistyk
### Sprawdzanie zgłoszonych błędów
Aktor: Logistyk
Zdarzenie inicjujące: Otrzymanie powiadomienia o błędzie załadunku lub zgłoszeniu awarii samochodu.
Warunki początkowe: Kierowca lub magazynier zarejestrował niezgodność w systemie.
Przebieg podstawowy:
1. Logistyk otwiera panel główny swojego konta (Moje konto – logistyk).
2. Przegląda listę w sekcji „Zgłoszone błędy”, zawierającą szczegółowe opisy zgłoszeń, ID zlecenia, punkty trasy oraz towary objęte problemem.
3. Logistyk analizuje przyczynę błędu i podejmuje decyzję o ewentualnej edycji planu transportu.
Warunki końcowe: Logistyk posiada pełne informacje o zaistniałym problemie.
![alt text](logistyk-mojekonto.png)

### Sprawdzenie szczegółowych informacji o transporcie
Aktor: Logistyk
Zdarzenie inicjujące: Wybór zakładki „Stan samochodu” z menu logistyka.
Warunki początkowe: Samochód ciężarowy realizuje zlecenie transportowe na trasie.
Przebieg podstawowy:
1. Logistyk otwiera moduł „Stan samochodu” i wybiera z listy konkretnego kierowcę.
2. System wyświetla aktualny postęp trasy, zaplanowane przystanki oraz dokładną listę ładunku znajdującego się na ciężarówce (ID palet, nazwy towarów, waga, docelowe magazyny).
Warunki końcowe: Logistyk weryfikuje bieżącą pozycję i stan obciążenia ciężarówki.
![alt text](logistyk-stanmagazynu.png)

### Sprawdzenie szczegółowych informacji o transporcie
Aktor: Logistyk
Zdarzenie inicjujące: Wybór zakładki „Stan samochodu” z menu logistyka.
Warunki początkowe: Samochód ciężarowy realizuje zlecenie transportowe na trasie.
Przebieg podstawowy:
1. Logistyk otwiera moduł „Stan samochodu” i wybiera z listy konkretnego kierowcę.
2. System wyświetla aktualny postęp trasy, zaplanowane przystanki oraz dokładną listę ładunku znajdującego się na ciężarówce (ID palet, nazwy towarów, waga, docelowe magazyny).
Warunki końcowe: Logistyk weryfikuje bieżącą pozycję i stan obciążenia ciężarówki.
![alt text](logstyk-stansamochodu-wyborkierowcy.png)
![alt text](logistyk-stansamochodu-stansamochodu.png)

### Utworzenie planu transportu
Aktor: Logistyk
Zdarzenie inicjujące: Kliknięcie przycisku „Utwórz transport” z menu głównego.
Warunki początkowe: Istnieją aktywne umowy wymagające przewozu towarów między magazynami.
Przebieg podstawowy:
1. Logistyk wybiera kierowcę z listy w module plany transportu.
2. Logistyk naciska przycisk „Dodaj plan transportu” 
3. Wywoływany jest przypadek  Konfiguracja Trasy.
4. Logistyk zatwierdza i zapisuje gotowy plan transportowy.
Warunki końcowe: Nowy plan transportu zostaje zarejestrowany w systemie i udostępniony kierowcy.
![alt text](logistyk-transporty-kierowcy.png)
![alt text](logistyk-transporty-planykierowcy.png)
![alt text](logistyk-transporty-planowanietrasy.png)

### Edytowanie planu transportu
Aktor: Logistyk
Zdarzenie inicjujące: Kliknięcie przycisku „Edytuj plan” przy wybranym zleceniu lub zmiana trasy po zgłoszonej awarii.
Warunki początkowe: Plan transportu istnieje w systemie i jest przypisany do kierowcy.
Przebieg podstawowy:
1. Logistyk otwiera listę planów danego kierowcy i przechodzi do edycji zlecenia.
2. Wywoływany jest przypadek  Konfiguracja Trasy.
3. Logistyk zapisuje zmodyfikowany plan transportowy.
Warunki końcowe: Zaktualizowany plan transportu zostaje zapisany i przekazany kierowcy.
![alt text](logistyk-transporty-kierowcy.png)
![alt text](logistyk-transporty-planykierowcy.png)
![alt text](logistyk-transporty-planowanietrasy.png)

### Konfiguracja trasy
Aktor: Logistyk
Zdarzenie inicjujące: Kliknięcie przycisku „Edytuj plan” przy wybranym zleceniu lub zmiana trasy po zgłoszonej awarii.
Warunki początkowe: Plan transportu istnieje w systemie i jest przypisany do kierowcy.
Przebieg podstawowy:
1.  Logistyk dodaje z listy przystanki do trasy kierowcy.
2.  Zatwierdza trasę naciskając przycisk „Zatwierdź plan i przejdź dalej”
3.  Przechodzi do widoku „Konfiguracja przystanków”
4.  Po naciśnięciu przycisku „Konfiguruj” albo „Otwórz” przy odpowiednich przystankach inicjowane są odpowiednio przypadki „Konfiguracja przystanku” albo „Konfiguracja przystanku awaryjnego” w zależności od przystanku. 
5. Logistyk zapisuje plan przyciskiem „Zapisz plan transportu”
Warunki końcowe: Zaktualizowany plan transportu zostaje zapisany i przekazany kierowcy.
![alt text](logistyk-transporty-konfiguracjaprzystankow.png)

### Konfiguracja przystanku w magazynie
Aktor: Logistyk
Zdarzenie inicjujące: Wybór jednego z przystanków na planie transportu.
Warunki początkowe: Przystanek znajduje się na planie transportu. 
Przebieg podstawowy:
1. Logistyk wybiera magazyn z listy.
2. Przypisuje konkretne palety przeznaczone do załadunku na danym przystanku.
3. Przypisuje konkretne palety przeznaczone do rozładunku na danym przystanku.
4. Zatwierdza listę przystanków za pomocą przycisku „Zatwierdź listy i wróć do przystanków”
Warunki końcowe: Przystanek magazynowy posiada zdefiniowane dokładne listy załadunku i rozładunku.
![alt text](logistyk-transporty-przystanek.png)

### Konfiguracja przystanku awaryjnego
Aktor: Logistyk
Zdarzenie inicjujące: Dodanie do listy przystanków przystanku awaryjnego na trasie pomiędzy magazynami.
Warunki początkowe: Kierowca zgłosił awarię lub problem techniczny na trasie pomiędzy magazynami.
Przebieg podstawowy:
1. Logistyk wybiera przystanek z listy.
2. Wybiera które palety powinny być odebrane na trasie.
3. Zatwierdza listę przejmowanych palet za pomocą przycisku „Zatwierdź listy i wróć do przystanków”.
Warunki końcowe: Zostaje określona dokładna liczba towarów które mają zostać odebrane na przystanku.
![alt text](logistyk-transporty-przystanekawaria.png)