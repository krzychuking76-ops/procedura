# System Archiwizacji Procedur Lokalnych

## Opis

System Archiwizacji Procedur Lokalnych to aplikacja webowa działająca w sieci lokalnej, zbudowana w całości w HTML, CSS i JavaScript. System umożliwia zarządzanie procedurami organizacyjnymi poprzez strukturę folderów w lokalnym systemie plików, bez konieczności używania baz danych.

## Funkcjonalności

### Główne funkcje:
- **Lista procedur** - wyświetlanie aktualnych procedur w formie listy z podziałem na kategorie
- **Kategoryzacja** - organizacja procedur w folderach według kategorii (HR, Finanse, IT, Jakość, Bezpieczeństwo, Ogólne)
- **Archiwizacja** - automatyczne przenoszenie starych wersji procedur do archiwum przy aktualizacji
- **Dodawanie procedur** - możliwość dodania nowej procedury poprzez wybór pliku
- **Aktualizacja procedur** - zastępowanie starych wersji nowymi z automatycznym archiwizowaniem
- **Wyszukiwanie** - funkcja wyszukiwania procedur po nazwie i opisie
- **Filtrowanie** - filtrowanie procedur według kategorii
- **Pobieranie plików** - możliwość pobrania procedur na lokalny komputer

### Obsługiwane formaty plików:
- Dokumenty Word (.doc, .docx)
- Arkusze Excel (.xls, .xlsx)
- Pliki PDF (.pdf)
- Pliki tekstowe (.txt)

## Wymagania systemowe

### Przeglądarka:
- **Zalecane**: Google Chrome, Microsoft Edge, Opera (obsługa File System Access API)
- **Alternatywnie**: Firefox, Safari (z ograniczoną funkcjonalnością)

### System operacyjny:
- Windows 10/11
- macOS 10.15+
- Linux (Ubuntu, Debian, CentOS)

### Serwer HTTP:
- Python 3.x (wbudowany serwer HTTP)
- Node.js (http-server)
- Apache/Nginx
- Dowolny inny serwer HTTP

## Instalacja i wdrożenie

### Krok 1: Przygotowanie struktury folderów

1. Skopiuj wszystkie pliki systemu do wybranego katalogu na serwerze lokalnym
2. Upewnij się, że struktura folderów wygląda następująco:

```
system-archiwizacji-procedur/
├── index.html
├── style.css
├── script.js
├── README.md
├── procedury/
│   ├── hr/
│   ├── finanse/
│   ├── it/
│   ├── jakość/
│   ├── bezpieczeństwo/
│   └── ogólne/
└── archiwum/
    ├── hr/
    ├── finanse/
    ├── it/
    ├── jakość/
    ├── bezpieczeństwo/
    └── ogólne/
```

### Krok 2: Uruchomienie serwera HTTP

#### Opcja A: Python (zalecane)
```bash
cd system-archiwizacji-procedur
python -m http.server 8080
```

#### Opcja B: Node.js
```bash
npm install -g http-server
cd system-archiwizacji-procedur
http-server -p 8080
```

#### Opcja C: Apache/Nginx
Skonfiguruj wirtualny host wskazujący na katalog z systemem.

### Krok 3: Dostęp do systemu

1. Otwórz przeglądarkę internetową
2. Przejdź do adresu: `http://localhost:8080` (lub adres IP serwera)
3. System powinien się załadować i wyświetlić interfejs użytkownika

## Instrukcja użytkowania

### Pierwsze uruchomienie

1. **Wybór folderu z procedurami**:
   - Kliknij przycisk "Odśwież"
   - W przeglądarkach obsługujących File System Access API zostaniesz poproszony o wybór folderu głównego
   - Wybierz folder `system-archiwizacji-procedur`

2. **Tryb demonstracyjny**:
   - Jeśli przeglądarka nie obsługuje File System Access API, system automatycznie załaduje dane demonstracyjne
   - Funkcjonalność będzie ograniczona do przeglądania i symulacji operacji

### Podstawowe operacje

#### Przeglądanie procedur
- **Aktualne procedury**: Domyślny widok pokazujący wszystkie aktywne procedury
- **Archiwum**: Kliknij przycisk "Archiwum" aby zobaczyć zarchiwizowane wersje
- **Filtrowanie**: Użyj listy rozwijanej "Filtruj według kategorii" aby ograniczyć widok do konkretnej kategorii
- **Wyszukiwanie**: Wpisz frazę w pole wyszukiwania aby znaleźć konkretne procedury

#### Dodawanie nowej procedury
1. Kliknij przycisk "Dodaj Procedurę"
2. Wybierz plik z dysku lokalnego
3. Wybierz odpowiednią kategorię
4. Opcjonalnie dodaj opis
5. Kliknij "Zapisz"

#### Aktualizacja procedury
1. Znajdź procedurę do aktualizacji
2. Kliknij przycisk "Aktualizuj" przy wybranej procedurze
3. Wybierz nową wersję pliku
4. Kliknij "Aktualizuj"
5. Stara wersja zostanie automatycznie przeniesiona do archiwum

#### Przenoszenie procedury między kategoriami
1. Znajdź procedurę do przeniesienia
2. Kliknij przycisk "Przenieś"
3. Wpisz nazwę docelowej kategorii
4. Potwierdź operację

#### Pobieranie procedury
1. Znajdź wybraną procedurę
2. Kliknij przycisk "Pobierz"
3. Plik zostanie pobrany na komputer

#### Usuwanie procedury
1. Znajdź procedurę do usunięcia
2. Kliknij przycisk "Usuń"
3. Potwierdź operację w oknie dialogowym

### Skróty klawiszowe
- **Ctrl+F**: Przejście do pola wyszukiwania
- **Escape**: Zamknięcie otwartych okien modalnych

## Zarządzanie uprawnieniami

System wykorzystuje uprawnienia na poziomie systemu operacyjnego:

### Windows
```cmd
# Nadanie uprawnień do odczytu/zapisu dla grupy użytkowników
icacls "ścieżka\do\folderu\procedury" /grant "Użytkownicy":(OI)(CI)M
```

### Linux/macOS
```bash
# Nadanie uprawnień do odczytu/zapisu dla grupy
chmod -R 775 /ścieżka/do/folderu/procedury
chown -R :grupa /ścieżka/do/folderu/procedury
```

## Rozwiązywanie problemów

### Problem: System nie ładuje procedur
**Rozwiązanie**:
1. Sprawdź czy przeglądarka obsługuje File System Access API
2. Upewnij się, że wybrano właściwy folder główny
3. Sprawdź uprawnienia do folderów procedur i archiwum

### Problem: Nie można dodać/zaktualizować procedury
**Rozwiązanie**:
1. Sprawdź uprawnienia do zapisu w folderach
2. Upewnij się, że format pliku jest obsługiwany
3. Sprawdź czy nie przekroczono limitu rozmiaru pliku przeglądarki

### Problem: Wyszukiwanie nie działa
**Rozwiązanie**:
1. Sprawdź czy procedury zostały prawidłowo załadowane
2. Odśwież stronę i spróbuj ponownie
3. Sprawdź konsolę przeglądarki pod kątem błędów JavaScript

### Problem: Responsywność na urządzeniach mobilnych
**Rozwiązanie**:
1. System jest zoptymalizowany pod urządzenia mobilne
2. W przypadku problemów spróbuj odświeżyć stronę
3. Sprawdź czy JavaScript jest włączony

## Bezpieczeństwo

### Zalecenia bezpieczeństwa:
1. **Dostęp lokalny**: System powinien być dostępny tylko w sieci lokalnej
2. **Kopie zapasowe**: Regularnie twórz kopie zapasowe folderów procedur i archiwum
3. **Uprawnienia**: Nadawaj minimalne niezbędne uprawnienia użytkownikom
4. **Aktualizacje**: Regularnie aktualizuj przeglądarkę internetową

### Ograniczenia dostępu:
- Skonfiguruj firewall aby blokować dostęp z zewnętrznych sieci
- Użyj VPN dla dostępu zdalnego
- Rozważ użycie HTTPS dla zwiększenia bezpieczeństwa

## Konserwacja

### Regularne czynności:
1. **Czyszczenie archiwum**: Okresowo przeglądaj i usuwaj niepotrzebne pliki archiwalne
2. **Monitorowanie miejsca**: Sprawdzaj dostępne miejsce na dysku
3. **Kopie zapasowe**: Twórz regularne kopie zapasowe całego systemu
4. **Aktualizacje**: Sprawdzaj dostępność nowszych wersji systemu

### Logi i monitoring:
- Sprawdzaj logi serwera HTTP pod kątem błędów
- Monitoruj konsolę przeglądarki podczas użytkowania
- Dokumentuj wszelkie problemy i ich rozwiązania

## Wsparcie techniczne

W przypadku problemów technicznych:
1. Sprawdź sekcję "Rozwiązywanie problemów" w tej dokumentacji
2. Sprawdź konsolę przeglądarki pod kątem błędów JavaScript
3. Sprawdź logi serwera HTTP
4. Skontaktuj się z administratorem systemu

## Historia wersji

### Wersja 1.0 (2024)
- Pierwsza wersja systemu
- Podstawowe funkcjonalności zarządzania procedurami
- Obsługa File System Access API
- Responsywny interfejs użytkownika
- Funkcje wyszukiwania i filtrowania

---

**Uwaga**: System został zaprojektowany jako rozwiązanie lokalne i nie powinien być wystawiany na publiczny internet bez odpowiednich zabezpieczeń.

