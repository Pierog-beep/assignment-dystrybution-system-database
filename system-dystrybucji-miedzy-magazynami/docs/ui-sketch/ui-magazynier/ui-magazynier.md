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
![alt text](magazynier-mojekonto.png)

## Magazynier
### Przyjmowanie towarów do magazynu
Aktor: Magazynier
Zdarzenie inicjujące: Kliknięcie przycisku „Przyjmij towary” przy konkretnej umowie w module „Obsługa towarów”.
Warunki początkowe: Towary zostały określone w umowie i mają przyjechać danego dnia lub miały przyjechać dnia poprzedniego i jeszcze nie zostały przyjęte w całości. 
Przebieg podstawowy:
1. Magazynier wybiera odpowiednią umowę w module „Obsługa towarów”.
2. Weryfikuje i zaznacza towaru które mają zostać przyjęte.
3. Zaznacza sprawdzone palety z list przyjmowanych towarów.
4. Klika przycisk „Zatwierdź przyjęcie”.
5. System sprawdza czy w magazynie znajduje się odpowiednia liczba palet do oddania.
6. Jeżeli liczba palet jest odpowiednia to przyjmuje wszystkie towary. W innym przypadku nie pozwala na przyjęcie całego towaru. 
Przebieg alternatywny / Rozszerzenia (np. Zgłaszanie błędu):
• W przypadku wykrycia braków lub niezgodności w ilości towaru, Magazynier klika przycisk „Zgłoś niezgodność” (wywołanie przypadki Zgłaszanie błędu). Błąd rejestrowany jest w systemie i przekazywany logistykowi. Przyjmowane są tylko zaznaczone towary. Umowa zostaje w widoku magazyniera. Znika dopiero kiedy pozostałe produkty zostaną oznaczone i całe przyjęcie zostanie zatwierdzone.
Warunki końcowe: Przyjęte towary zwiększają stan magazynowy danej placówki.	
![alt text](magazynier-mojekonto.png)
![alt text](magazynier-umowy.png)
![alt text](magazynier-umowy-przyjęcie.png)

### Wydawanie produktów klientowi
Aktor: Magazynier
Zdarzenie inicjujące: Kliknięcie przycisku „Wydaj towary” przy konkretnej umowie w module „Obsługa towarów”.	
Warunki początkowe: Towary przeznaczone dla klienta zostały przedstawione w umowie. 
Przebieg podstawowy:
1. Magazynier wybiera odpowiednią umowę w module „Obsługa towarów”.
2. Weryfikuje i zaznacza towaru które mają zostać wydane.
3. Zaznacza sprawdzone palety z list wydawanych towarów.
4. Klika przycisk „Zatwierdź przyjęcie”.
Przebieg alternatywny / Rozszerzenia (np. Zgłaszanie błędu):
• W przypadku wykrycia braków lub niezgodności w ilości towaru, Magazynier klika przycisk „Zgłoś niezgodność” (wywołanie przypadki Zgłaszanie błędu). Błąd rejestrowany jest w systemie i przekazywany logistykowi. Wydawane są tylko zaznaczone towary. Umowa zostaje w widoku magazyniera. Znika dopiero kiedy pozostałe produkty zostaną oznaczone i całe wydanie zostanie zatwierdzone. 
Warunki końcowe: Towary zostają przekazane klientowi i automatycznie usunięte ze stanu magazynowego.
![alt text](magazynier-mojekonto.png)
![alt text](magazynier-umowy.png)
![alt text](magazynier-umowy-wydanie.png)