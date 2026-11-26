# Notatnik v2

## Plik reguł

- Metoda nie może być dłuższa niż dwadzieścia linii.
- Komunikaty o błędach są po polsku.
- Nie zmieniaj plików, o które nie było prośby.
- Wszystkie pliki w UTF-8.

Zdanie „nie zmieniaj plików, o które nie było prośby” jest dwuznaczne: należy do pliku reguł, kiedy dotyczy sposobu pracy agenta nad kodem; należałoby przenieść do specyfikacji, gdyby oznaczało dodatkową funkcję ograniczającą działania samego programu.

## Specyfikacja

- Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- Notatki sortujemy od najnowszej.
- Program uruchamia się w mniej niż dwie sekundy.
- Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

Zdanie „program uruchamia się w mniej niż dwie sekundy” jest dwuznaczne: jest kryterium konkretnej funkcji startu, gdy dotyczy pomiaru wersji aplikacji, a może być stałą właściwością całego projektu i należeć do konstytucji. Dla tego repozytorium zostaje w specyfikacji.

## Konstytucja

- Program jest dla jednej osoby na jednym komputerze.
- Program nie wymaga połączenia z internetem.
- Dane nigdy nie opuszczają komputera użytkownika.

## Zapis decyzji

- Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.

## Zasada nadrzędna

Zgodnie z szablonem konstytucji Spec Kit, „constitution is the supreme authority for the project” i z tego powodu ma pierwszeństwo przed specyfikacją oraz praktykami implementacyjnymi ([szablon, odczytano 26 listopada 2026](https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md)). Dla notatnika byłaby jednak bez sensu rozbudowana konstytucja dziewięcioartykułowa albo ogólna jak dla dużego zespołu, ponieważ to jednoosobowy, lokalny i mały program.

## Kryteria przepisane z lekcji

1. **Polskie znaki:** Kiedy użytkownik zapisze tytuł i treść ze znakami `ąćęłńóśźż`, to plik i interfejs zachowują te znaki. **Sprawdzenie:** zapisać tekst, ponownie otworzyć plik i porównać oba widoki.
2. **Aktualna lista:** Kiedy użytkownik zapisze notatkę albo ponownie uruchomi program, to lista pokazuje wszystkie poprawnie zapisane wpisy. **Sprawdzenie:** zapisać dwie notatki, zamknąć i ponownie uruchomić aplikację.
3. **Bezpieczny zapis:** Kiedy zapis się nie powiedzie, to istniejący plik pozostaje bez zmian, a błąd jest widoczny po polsku. **Sprawdzenie:** zasymulować brak prawa zapisu i porównać zawartość pliku przed i po próbie.
4. **Pusta notatka:** Kiedy tytuł jest pusty, to zapis nie dodaje wpisu ani nagłówka. **Sprawdzenie:** zostawić tytuł pusty i sprawdzić, że plik nie został zmieniony.
5. **Ponowne uruchomienie:** Kiedy użytkownik zamknie i ponownie uruchomi program bez internetu, to zapisane notatki są nadal dostępne. **Sprawdzenie:** zapisać notatkę, zamknąć aplikację i uruchomić ją ponownie offline.

## Rozmieszczenie promptu pokazu

Pierwszą wersję pokazu można rozłożyć tak:

- **Konstytucja:** „program lokalny, bez wysyłania danych i bez dodatkowych bibliotek” oraz „notatki są tekstem w UTF-8”.
- **Spec:** „dostępne pola, zapis, lista, podgląd i brak edycji oraz wyszukiwania” z kryteriami obserwowanymi na ekranie i w pliku.
- **Plan:** nazwy ekranów i klas, kolejność uruchomienia, sposób odczytu i zapisu pliku oraz połączenie przycisku z listą.
- **Zadania:** osobne kroki dla szablonu, modelu notatki, pliku, okna i połączenia funkcji, każde z testem „gotowe, gdy”.

Prompt nie miał osobnego pliku konstytucji. Zamiast tego stałe zasady trzeba było domyślać z jednorazowej rozmowy i przepisywać przy kolejnych pytaniach, co osłabiało kontrolę. Pliki `DECISIONS.md` trzech agentów mogły opisywać te same wybory inaczej albo pomijać skutki; bez konstytucji i oddzielnego planu historia techniczna nie była wspólną prawdą projektu.
