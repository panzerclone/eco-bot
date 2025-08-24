# eco-bot

1. Cele testowania

Sprawdzenie, czy wszystkie komendy bota działają poprawnie (/challenge, /done, /rank, /addchallenge).

Upewnienie się, że punkty są przydzielane prawidłowo i ranking aktualizuje się poprawnie.

Testowanie automatycznego wysyłania wyzwań na kanał.

Sprawdzenie działania zapisu danych w SQLite (przechowywanie wyzwań, punktów i ustawień).

Testowanie interfejsu Discord i komunikatów dla użytkownika.

2. Kategorie testów

Funkcjonalność

Interfejs / UX

Baza danych

Automatyczne zadania / pętle

Bezpieczeństwo / uprawnienia

3. Oczekiwane wyniki

Komendy bota powinny działać bez błędów.

Punkty powinny być przyznawane raz dziennie.

Ranking powinien pokazywać aktualne top 10 użytkowników.

Codzienne wyzwanie powinno być wysyłane tylko raz dziennie i nie zmieniać się w ciągu dnia.

Tylko administratorzy mogą dodawać nowe wyzwania (/addchallenge).

4. Zadania testowe dla każdej kategorii
Funkcjonalność

 Sprawdź, czy /challenge pokazuje dzisiejsze wyzwanie.

 Sprawdź, czy /done przyznaje punkty tylko raz dziennie.

 Sprawdź, czy /rank wyświetla poprawny ranking.

 Sprawdź, czy /addchallenge działa tylko dla adminów.

Interfejs / UX

 Sprawdź, czy komunikaty są czytelne i zawierają instrukcje dla użytkownika.

 Sprawdź, czy embed do wyzwania jest poprawnie sformatowany.

Baza danych

 Sprawdź, czy punkty użytkowników są poprawnie zapisywane w SQLite.

 Sprawdź, czy wylosowane wyzwanie jest zapisane w tabeli settings.

 Sprawdź, czy baza nie dopuszcza duplikatów w tabeli completions.

Automatyczne zadania / pętle

 Sprawdź, czy codzienne wyzwanie wysyłane jest automatycznie na ustawiony kanał.

 Sprawdź, czy wyzwanie nie zmienia się w ciągu dnia.

Bezpieczeństwo / uprawnienia

 Sprawdź, czy tylko admin może dodawać nowe wyzwania.

 Sprawdź, czy zwykły użytkownik nie może manipulować punktami innych.

5. Priorytety testów

Funkcjonalność – upewnienie się, że bot działa i przyznaje punkty.

Baza danych – poprawność zapisu i odczytu danych.

Automatyczne wyzwania – czy wysyłanie działa codziennie.

Interfejs / UX – komunikaty czytelne dla użytkowników.

Bezpieczeństwo – admin ma kontrolę, zwykli użytkownicy nie mogą oszukiwać.
