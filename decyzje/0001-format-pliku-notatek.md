# 0001 — Format pliku z notatkami

**Kontekst:** W notatniku z Budowy 2 notatki były zapisywane obok projektu w jednym pliku `notatki.md`. Nagłówek miał postać daty, godziny i tytułu, a treść mogła mieć wiele linii. Testy potwierdziły zachowanie polskich znaków i umieszczenie najnowszej notatki jako pierwszej.

**Decyzja:** Dane pozostają w jednym pliku `notatki.md`, zapisanym jako UTF-8. Każda notatka ma nagłówek `## RRRR-MM-DD GG:MM — Tytuł`, a jej treść znajduje się pod nagłówkiem. Wpisy są zachowywane w kolejności od najnowszego do najstarszego.

**Odrzucone:** Odrzucono JSON, ponieważ nadaje się lepiej do przetwarzania przez program niż do ręcznej poprawy w edytorze tekstowym. Odrzucono jeden plik na notatkę, ponieważ osobne pliki przy częstym dodawaniu tworzą łatwo trudny do przejrzenia katalog.

**Skutki:** Format jest prosty i można sprawdzić go bez programu. Dodanie najnowszej notatki wymaga ponownego zapisania całego pliku lub przepisania jego kolejności, więc implementacja musi zachować pozostałe wpisy i wykonać zapis atomowo albo w sposób niepsujący istniejącego pliku. Odkryte błędy formatu mogą być trudne do naprawienia w wierszu jednego pliku.
