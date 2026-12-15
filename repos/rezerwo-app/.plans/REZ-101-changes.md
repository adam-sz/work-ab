# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz strefę czasową biura przez projekcję `RoomRow`. `FinanceWeek.LocalDay(now, zone)` przyjmuje `DateTimeOffset` i zwraca `DateOnly` (lokalny dzień), a nie chwilę w UTC. Wyznacz od tego dnia granice tygodnia (zob. krok 3 w `REZ-101.md`), zamień je na UTC i porównaj z `starts_at_utc`. Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room`. Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj stałego zegara dla Warszawy i Lizbony. Sprawdź obie granice tygodnia, anulowane rezerwacje, liczniki zerowe i oba filtry sal.
