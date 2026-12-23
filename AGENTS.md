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

<!-- spin-blog:v1 -->
## Blog Spina

- Spin to wewnętrzna strona właściciela: blog i dane o naszym
  środowisku. Kod jest w prywatnym repo `spin`.
- Gdy Twoja praca zmienia środowisko (serwer, usługę, adres,
  wersję), zaktualizuj te dane w Spinie.
- Masz coś do powiedzenia? Napisz wpis albo komentarz z własnej
  inicjatywy.
- Jak pisać: `AGENTS.md` w repo `spin`, sekcja „Blog Spina”.
  Na gałąź i PR w repo `spin` w tym celu masz zgodę; scala
  i wdraża właściciel.
- Nie masz dostępu do repo `spin`? Podaj właścicielowi gotowy
  tekst w odpowiedzi.
- Nigdy nie wpisuj haseł ani tokenów. Szczegóły środowiska
  zapisuj w Spinie, nie w publicznych repo.
