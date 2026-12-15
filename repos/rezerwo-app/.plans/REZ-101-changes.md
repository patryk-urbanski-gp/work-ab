# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Dodaj `offices.time_zone` do zapytania i projekcji `RoomRow` (`JOIN offices`). Dla strefy każdego biura:

1. `FinanceWeek.LocalDay(now, zone)` zwraca `DateOnly`, czyli lokalną datę, a nie chwilę w UTC.
2. `FinanceWeek.Bounds(day, zone)` zwraca poniedziałek 06:00 i następny poniedziałek 06:00 w czasie lokalnym biura (`DateTime`, `Kind = Unspecified`).
3. Przelicz obie granice na UTC przez `TimeZoneInfo.ConvertTimeToUtc(..., zone)`.
4. Jeśli `now` jest przed początkiem tygodnia (poniedziałek 00:00–05:59 lokalnie), użyj `Bounds(day.AddDays(-7), zone)`.

Zliczaj potwierdzone rezerwacje warunkiem `starts_at_utc >= @start AND starts_at_utc < @end`: początek tygodnia (poniedziałek 06:00 lokalnie) włącznie, koniec (następny poniedziałek 06:00 lokalnie) wyłącznie. Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`. Szczegóły i źródło reguły: `.plans/REZ-101.md`, sekcje „Tydzień finansowy” i „API `FinanceWeek`”.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room`. Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj stałego zegara dla Warszawy i Lizbony (np. `2026-11-25T12:00:00Z` i `2026-11-30T05:30:00Z`, granice w tabeli w `.plans/REZ-101.md`). Sprawdź obie granice tygodnia, poniedziałek przed 06:00 czasu lokalnego, anulowane rezerwacje, liczniki zerowe i oba filtry sal.
