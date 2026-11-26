# Specyfikacja — 001 Notatnik

## Cel

Umożliwić jednej osobie szybkie zapisanie krótkiej myśli wraz z treścią
i późniejsze odszyfowanie jej po ponownym uruchomieniu programu.

## Dla kogo

Użytkownik pracujący na jednym komputerze, który chce trzymać własne notatki
lokalnie i mieć do nich zwykły tekstowy zapis.

## Co robi

1. Użytkownik wpisuje tytuł i treść notatki.
2. Użytkownik zapisuje notatkę jednym działaniem.
3. Po zapisaniu notatka pojawia się na liście pierwsza.
4. Lista pokazuje tytuł i datę każdej notatki.
5. Po wyborze notatki z listy program pokazuje jej pełną treść.
6. Przy ponownym uruchomieniu program wczytuje wszystkie zapisane notatki
   z pliku `notatki.md`.

Wpis ma postać nagłówka `## RRRR-MM-DD GG:MM — Tytuł`, po którym znajduje
się treść notatki. Najnowszy wpis jest pierwszy. Plik jest zapisany jako UTF-8.

## Czego nie robi

- Nie edytuje i nie usuwa zapisanych notatek.
- Nie prowadzi wyszukiwania.
- Nie synchronizuje danych.
- Nie korzysta z internetu ani kont użytkownika.
- Nie importuje i nie eksportuje innych formatów.

## Kryteria akceptacji

**K1 — zapis pełnej notatki**
Kiedy użytkownik wpisze tytuł i treść, a następnie uruchomi zapis,
to notatka trafia do pliku `notatki.md` jako jeden wpis.
Sprawdzenie: po zapisaniu otworzyć plik i policzyć jeden nagłówek `##`
z datą, godziną i tytułem oraz znajdującą się pod nim treść.

**K2 — kolejność najnowszych wpisów**
Kiedy użytkownik zapisze pięć notatek po sobie,
to każda następna notatka znajduje się przed wcześniejszymi.
Sprawdzenie: otworzyć plik i porównać kolejność nagłówków; pierwszy powinien
być ostatnio zapisany, ostatni — pierwszy zapisany.

**K3 — zachowanie pliku UTF-8**
Kiedy użytkownik zapisze notatkę z polskimi znakami,
to znaki są zachowane identycznie w pliku i w interfejsie.
Sprawdzenie: zapisać tytuł i treść z znakami `ąćęłńóśźż`, zamknąć i ponownie
otworzyć plik w edytorze oraz sprawdzić wyświetlenie w aplikacji.

**K4 — lista po zapisaniu i ponownym uruchomieniu**
Kiedy użytkownik zapisze notatkę lub uruchomi program ponownie,
to lista zawiera wszystkie poprawnie zapisane notatki i jest aktualna.
Sprawdzenie: zapisać dwie notatki, zamknąć i uruchomić program; obie powinny
się pojawić na liście bez ręcznej edycji pliku.

**K5 — brak pustego wpisu**
Kiedy tytuł notatki jest pusty,
to zapis nie jest uruchamiany.
Sprawdzenie: pozostawić pole tytułu puste i sprawdzić, że działanie zapisu
nie dodaje nagłówka ani nie tworzy nowego wpisu.

**K6 — bezpieczny zapis**
Kiedy zapis nie powiedzie się, na przykład z powodu braku prawa do pliku,
to istniejący plik pozostaje niezmieniony, a użytkownik otrzymuje komunikat po polsku.
Sprawdzenie: uniemożliwić zapis do pliku, uruchomić zapis i porównać zawartość
pliku przed i po próbie oraz sprawdzić widoczny komunikat.

**K7 — podgląd treści**
Kiedy użytkownik wybierze notatkę z listy,
to podgląd pokazuje jej tytuł, datę i pełną treść.
Sprawdzenie: po zapisie co najmniej dwóch notatek wybrać każdą z nich i
porównać pokazane informacje z treścią pliku.

**K8 — działanie po ponownym uruchomieniu**
Kiedy użytkownik zamknie program i uruchomi go ponownie,
to ostatnio zapisane notatki są nadal dostępne bez działania serwera lub internetu.
Sprawdzenie: po zapisaniu notatki całkowicie zamknąć aplikację, odłączyć sieć,
uruchomić ponownie i sprawdzić obecność notatki na liście.

## Do ustalenia

- Czy plik `notatki.md` ma leżeć obok aplikacji, czy obok programu wykonywalnego.
  Obecna decyzja z Budowy 2 umieszcza go obok projektu, ale lokalizacja docelowa
  musi zostać potwierdzona przed implementacją.
