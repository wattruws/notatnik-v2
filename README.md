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
