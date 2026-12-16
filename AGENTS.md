# AGENTS.md

<!-- reguly-bledow:v1 -->
## Obsługa błędów (obowiązkowe)

- Zanim napiszesz kod: wypisz, co może pójść nie tak.
- Każda operacja IO (baza, HTTP, plik, kolejka):
  opisz, co się dzieje, gdy padnie, i napisz na to test.
- Zakaz pustego `catch` oraz `catch` → `return null`/`false`.
- Wyjątek łap tylko tam, gdzie umiesz go obsłużyć.
  Reszta leci wyżej.
- Każdy złapany błąd trafia do logu z kontekstem.

## Produkcja

- Nigdy `APP_ENV=dev`, `APP_DEBUG=1` ani
  `display_errors=On` na produkcji.
- Użytkownik nie widzi stack trace'a — widzi czytelny
  komunikat. Szczegóły idą do logu.
