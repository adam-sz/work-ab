# REZ-101: Mapa wpływu zmiany początku tygodnia

Zmiana: tydzień zaczyna się w poniedziałek o 06:00 czasu lokalnego biura i kończy tuż przed 06:00 w następny poniedziałek (strefa każdego biura osobno). Źródło reguły: OpenWiki, `openwiki/week-policy.md`, sekcja `finance-week` (zob. `REZ-101.md`). Dziś kod, testy i definicje zakładają poniedziałek 00:00.

## Jak powstała ta mapa

1. Trzech skanerów (model sonnet), po jednym na repozytorium, tylko do odczytu. Każdy dostał listę plików do przeczytania, wynik zapisał jako JSON z dosłownym cytatem wiersza przy każdej pozycji.
2. Skrypt sprawdził mechanicznie każdą pozycję (plik istnieje, wiersz istnieje, cytat jest w tym wierszu): 111 pozycji, 0 niezgodności. Skrypt nie sprawdza, czy wniosek z cytatu jest słuszny.
3. Wniosek (skutek) pochodzi od skanera. Zweryfikował go agent `verifier` (wynik w sekcji "Weryfikacja" na końcu).
4. Kod w repozytoriach nie był zmieniany. Oceny testów `rezerwo-reports` potwierdził `verifier` uruchomieniem na kopii w scratchpadzie (bez `pytest`, zob. "Weryfikacja"). Testów .NET i Playwright nie uruchamiałem, a liczniki z danych seedowych są policzone z odczytu kodu.

Oznaczenia: **ustalenie** = skaner przeczytał kod i widzi zależność; **przypuszczenie** = wniosek bez dowodu w kodzie. Ścieżki względem `repos/<repo>/`. Granice: Warszawa zimą UTC+1 (poniedziałek 06:00 = 05:00Z), po 2026-03-29 UTC+2 (06:00 = 04:00Z); Lizbona zimą UTC+0 (06:00 = 06:00Z).

Semantyka `FinanceWeek` (ze zdekompilowanego `api/lib/Rezerwo.Finance.Weeks.dll`): `LocalDay(DateTimeOffset, TimeZoneInfo)` → `DateOnly`; `FollowingMidnightUtc(DateOnly, TimeZoneInfo)` → `DateTimeOffset`; `Bounds(DateOnly, TimeZoneInfo)` → `(DateTime start, DateTime endExclusive)` jako poniedziałek 06:00 lokalnie i tydzień później, a `zone` jest tylko sprawdzane pod kątem `null`.

## Najważniejsze wnioski

1. **Czerwone testy po zmianie** (`rezerwo-reports/tests/test_raport.py`, potwierdzone uruchomieniem na kopii z poprawną implementacją 06:00): `test_report_shows_new_week_at_0030_on_monday_office_time` (wiersz 43) i `test_boundary_and_dst_week_end_are_local_boundaries` (wiersz 65, obie części: grudzień i DST). Pozostałe testy raportu i `test_export_contract.py` zostają zielone.
2. **Pułapka naiwnej zmiany:** sama podmiana `time.min` na 06:00 w `_week_bounds` zostawia `test_report_shows_new_week_at_0030_on_monday_office_time` zielony mimo błędu (potwierdzone uruchomieniem), bo `rows_for_report` bierze `now.date()` (wiersz 63), a w poniedziałek 00:00–05:59 to już data nowego tygodnia.
3. **Definicja tygodnia jest sprzeczna:** `rezerwo-reports/definicje.md:7,11` mówi poniedziałek 00:00, a REZ-100 wymaga zgodności licznika z raportem.
4. **Dwie nazwy pola:** `bookings_in_week` (`definicje.md:23`, raport, fixtura e2e) kontra `weekly_booking_count` (plan REZ-101).
5. **Nowe pole łamie test kontraktu e2e** (`rezerwo-e2e/tests/api-rooms.spec.ts:14`, dokładnie 7 kluczy), ale tylko z ustawionym `REZERWO_API_URL`.
6. **Rezerwacji z granicy 06:00 nie da się utworzyć przez API** (`BookingService.cs:41`, godziny otwarcia biura według seeda od 08:00). Testy granic wymagają wstawienia danych wprost do SQLite.
7. **Kod bez wywołań w produkcji, ale z inną definicją tygodnia:** `OccupancyWindow.ForOffice`, `OccupancyCacheKey.ForOffice`, `BookingExportKey.Build`, `occupancyCaption`, `ledgerBucket`, `partition_key`.

## rezerwo-app

### Ustalenia: wpływ zmiany (33)

| Plik:wiersz | Symbol | Skutek | Wywołania |
|---|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:11` | RoomsController (konstruktor) | Konstruktor przyjmuje tylko Db. Liczenie tygodnia wymaga TimeProvider, który jest zarejestrowany jako singleton w Program.cs:10, a BookingService już go wstrzykuje. | brak (aktywacja przez routing ASP.NET; testy HTTP: api/tests/Rezerwo.Api.Tests/HttpSmokeTests.cs) |
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:14` | RoomsController.List | Akcja GET /rooms nie liczy dziś żadnego tygodnia i zwraca IEnumerable<Room>. Tu trafia licznik tygodnia finansowego liczony osobno dla strefy każdego biura. | api/tests/Rezerwo.Api.Tests/HttpSmokeTests.cs; web/packages/api-client/src/index.ts (getRooms) |
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:21` | RoomsController.List: zapytanie SELECT z rooms | Zapytanie czyta tylko tabelę rooms i nie pobiera offices.time_zone. Strefa biura (kolumna z 001_init.up.sql) wymaga złączenia z offices, jak w Availability (RoomsController.cs:51). | brak (zapytanie lokalne w List) |
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:35` | RoomsController.List: new Room(...) | Pozycyjny konstruktor rekordu Room jest wywoływany tylko tutaj. Dodanie parametru weekly_booking_count wymaga zmiany tego jednego wywołania. | api/src/Rezerwo.Api/Rooms/RoomsController.cs (jedyne `new Room(`; grep po api/**/*.cs) |
| `api/src/Rezerwo.Api/Rooms/RoomModels.cs:3` | record Room | Rekord ma nazwy parametrów w snake_case (office_id, hourly_rate_minor), które trafiają do JSON bez zmian (web/packages/api-client/src/index.ts:48 czyta office_id). Nowy parametr weekly_booking_count dostanie tę samą konwencję. AdminRoomsController używa RoomRequest, więc zmiana Room go nie dotyka. | api/src/Rezerwo.Api/Rooms/RoomsController.cs |
| `api/src/Rezerwo.Api/Rooms/OccupancyWindow.cs:7` | OccupancyWindow.ForOffice (obcięcie do północy) | Okno liczone od .Date, czyli od 00:00 czasu biura. To inna granica niż poniedziałek 06:00. Kod produkcyjny jej nie wywołuje, więc dzisiejsze wyniki API się nie zmienią. | api/tests/Rezerwo.Api.Tests/OccupancyWindowTests.cs (jedyne wywołania, linie 13-14); w api/src brak |
| `api/src/Rezerwo.Api/Rooms/OccupancyWindow.cs:8` | OccupancyWindow.ForOffice (początek = poniedziałek) | Początek tygodnia to poniedziałek wyliczony z DayOfWeek bez godziny. Dla poniedziałku 00:00-05:59 daje już nowy tydzień, a reguła finansowa trzyma jeszcze poprzedni. | api/tests/Rezerwo.Api.Tests/OccupancyWindowTests.cs |
| `api/src/Rezerwo.Api/Rooms/OccupancyWindow.cs:10` | OccupancyWindow.ForOffice (koniec = start + 7 dni) | Koniec to start + 7 dni w czasie lokalnym (poniedziałek 00:00 za tydzień). Reguła 06:00 przesuwa go na poniedziałek 06:00. | api/tests/Rezerwo.Api.Tests/OccupancyWindowTests.cs |
| `api/tests/Rezerwo.Api.Tests/OccupancyWindowTests.cs:15` | Office_local_midnight_rotates_the_bucket (asercja ciągłości) | Test oczekuje, że chwila 2026-12-13T22:59:59Z i 2026-12-13T23:00:00Z (północ w Warszawie, poniedziałek 14.12) leżą w sąsiednich oknach. Gdyby ForOffice przejęło regułę 06:00, obie chwile wpadną do jednego tygodnia i ta asercja stanie się fałszywa. Przy niezmienionym ForOffice test zostaje zielony. | brak (test sam jest wywołującym) |
| `api/tests/Rezerwo.Api.Tests/OccupancyWindowTests.cs:16` | Office_local_midnight_rotates_the_bucket (oczekiwany start) | Oczekiwany start to 2026-12-13T23:00:00Z, czyli poniedziałek 00:00 w Warszawie. Wg reguły 06:00 start tego tygodnia to 2026-12-14T05:00:00Z (06:00 przy UTC+1). | brak (test sam jest wywołującym) |
| `api/src/Rezerwo.Api/Maintenance/OccupancyCacheKey.cs:5` | OccupancyCacheKey.Epoch | Epoka 2025-01-06 to poniedziałek, a klucz tygodnia powstaje z samej daty lokalnej. Klucz zmienia się więc o 00:00, a tydzień finansowy trwa do 06:00. Skutek w runtime jest zerowy, bo nikt nie woła klasy. | brak (grep po repozytorium: tylko definicja) |
| `api/src/Rezerwo.Api/Maintenance/OccupancyCacheKey.cs:10` | OccupancyCacheKey.ForOffice (start tygodnia z daty) | Metoda przyjmuje DateOnly bez godziny, więc nie odróżni poniedziałku 05:59 od 06:00. Po ewentualnym podłączeniu do tygodnia finansowego wymagałaby chwili zamiast daty. | brak |
| `api/src/Rezerwo.Api/Billing/BookingExportKey.cs:9` | BookingExportKey.Build (data lokalna) | Klucz powstaje z lokalnej daty startu rezerwacji (.Date), bez godziny. Rezerwacja z poniedziałku przed 06:00 miałaby tydzień inny niż w liczniku finansowym. | brak (grep po repozytorium: tylko definicja) |
| `api/src/Rezerwo.Api/Billing/BookingExportKey.cs:10` | BookingExportKey.Build (tydzień ISO) | Grupa P{tydzień ISO} zaczyna się w poniedziałek 00:00 i używa roku ISO. Zmiana tygodnia finansowego jej nie zmienia. Moduł Billing wymaga testów opisujących obecne zachowanie przed zmianą (api/AGENTS.md:9), a testów tej klasy nie ma w api/tests. | brak |
| `api/src/Rezerwo.Api/Bookings/BookingService.cs:41` | BookingService.Create: godziny otwarcia | Start przed `opens_at` biura (seed: 08:00) kończy się kodem 422 `outside_office_hours`, o ile wcześniej nie zadziałają `invalid_time`, `minimum_notice` (wiersze 32-37) i `capacity_exceeded`. Przez `POST /bookings` nie powstanie rezerwacja zaczynająca się w poniedziałek o 05:59 ani 06:00 (ten sam warunek w `Update`, wiersz 119). Rezerwacje na granicy 06:00 z kryteriów akceptacji trzeba wstawić bezpośrednio do SQLite. Przesunięcie początku tygodnia z 00:00 na 06:00 nie zmienia liczników rezerwacji utworzonych przez API. | api/src/Rezerwo.Api/Bookings/BookingsController.cs (Create, Update); api/tests/Rezerwo.Api.Tests/BookingRulesTests.cs; BookingAccessTests.cs |
| `api/src/Rezerwo.Api/Bookings/BookingService.cs:31` | BookingService.Create: minimum_notice | Reguła minimalnego wyprzedzenia przelicza start w strefie Europe/Warsaw, a now w strefie biura. To zniekształca próg 30 minut dla Lizbony, ale nie dotyczy tygodnia. Warto o tym pamiętać przy tworzeniu rezerwacji w Lizbonie przez API w nowych testach. | api/src/Rezerwo.Api/Bookings/BookingsController.cs (Create) |
| `api/src/Rezerwo.Api/Infrastructure/SqliteExtensions.cs:20` | SeedAsync: strefy i godziny biur | Seed ma dwa biura: Warszawa (Europe/Warsaw) i Lizbona (Europe/Lisbon), oba 08:00-20:00. Tydzień trzeba liczyć w strefie każdego z nich. Z faktów zadania: 06:00 w Warszawie zimą to 05:00Z, w Lizbonie zimą 06:00Z. | api/src/Rezerwo.Api/Program.cs (SeedAsync wywoływany przy starcie, linia 34) |
| `api/src/Rezerwo.Api/Infrastructure/SqliteExtensions.cs:13` | SeedAsync: zegar przy starcie hosta | Seed bierze datę z TimeProvider w chwili startu hosta (Program.cs:34). Jeżeli test przestawi Clock przed pierwszym CreateClient, dane seed przesuną się razem z zegarem. Gdy przestawi go po starcie, seed zostaje przy 2026-12-01. | api/src/Rezerwo.Api/Program.cs |
| `api/src/Rezerwo.Api/Infrastructure/SqliteExtensions.cs:125` | SeedAsync: 20 nadchodzących rezerwacji | Przy zegarze 2026-12-01T09:00Z seed wstawia 20 potwierdzonych rezerwacji na 2-6 grudnia, godziny 09, 11, 13, 15 UTC, a sale z linii 135 to i%5+1. Daje to po 4 rezerwacje dla sal 1-5 (Warszawa) w tygodniu 30.11 05:00Z - 07.12 05:00Z. Żadna nie leży blisko granicy 05:00Z/06:00Z, więc wynik jest taki sam dla definicji 00:00 i 06:00. Obliczone z kodu, bez uruchomienia. | api/tests/Rezerwo.Api.Tests/* (każdy test na ApiFactory dostaje te dane) |
| `api/src/Rezerwo.Api/Infrastructure/SqliteExtensions.cs:81` | SeedAsync: 60 rezerwacji historycznych | Seed wstawia 60 rezerwacji historycznych: 56 w pętli (od 1 dnia poprzedniego miesiąca, 1-14 listopada przy domyślnym zegarze, sale 1-4, godziny 09-15 UTC, co dziesiąta anulowana, czyli 6 anulowanych) oraz 4 rezerwacje "MKT Bzura" (sala 6, 17-20 listopada, 09:00Z). Żadna nie leży w tygodniu 30.11-07.12. Test licznika z zegarem w tygodniach listopada dostanie dodatkowe rezerwacje z seeda, więc oczekiwane liczniki muszą je uwzględniać albo użyć daty spoza zakresu seeda. | api/tests/Rezerwo.Api.Tests/* (każdy test na ApiFactory) |
| `api/tests/Rezerwo.Api.Tests/ApiFactory.cs:17` | ApiFactory.Clock (domyślna chwila) | Domyślny zegar to wtorek 2026-12-01T09:00Z, w środku tygodnia finansowego 30.11-07.12. Istniejące testy nie leżą przy granicy, więc zmiana początku tygodnia ich nie dotyka. Testy granic muszą ustawić zegar na poniedziałek 05:59/06:00 czasu biura. | api/tests/Rezerwo.Api.Tests/* (BookingRulesTests, BookingAccessTests, HttpSmokeTests przez new ApiFactory()) |
| `api/tests/Rezerwo.Api.Tests/ApiFactory.cs:27` | ApiFactory: podmiana TimeProvider | Fabryka podmienia TimeProvider na FakeTimeProvider, więc kontroler z wstrzykniętym TimeProvider użyje Clock. Db jest publicznym singletonem (Program.cs:11), więc test może wstawiać rezerwacje przez Db.Open() bez zmian w ApiFactory. | api/tests/Rezerwo.Api.Tests/ApiFactory.cs; Program.cs:11 |
| `api/tests/Rezerwo.Api.Tests/HttpSmokeTests.cs:16` | Seeded_http_endpoints_do_not_return_server_errors | Test woła GET /rooms jako użytkownik 1 (pracownik wg SqliteExtensions.cs:25) i wymaga 200. Dodatkowe pole w JSON go nie zepsuje. Odpowiedź 403 dla pracownika (pytanie 1 w planie, reguła dostępu) zepsułaby ten test i test z linii 36. To zależność od reguły dostępu, bez związku z początkiem tygodnia. | brak (test sam jest wywołującym) |
| `api/tests/Rezerwo.Api.Tests/MaintenanceTests.cs:26` | MaintenanceFactory | Ta fabryka nie podmienia TimeProvider i używa zegara systemowego (Program.cs:10). Test licznika tygodnia na niej byłby niedeterministyczny, więc nowe testy muszą używać ApiFactory. | api/tests/Rezerwo.Api.Tests/MaintenanceTests.cs (tylko ten plik) |
| `api/src/Rezerwo.Api/Program.cs:10` | TimeProvider (rejestracja produkcyjna) | Produkcyjnie działa TimeProvider.System. Kontroler pobierze z niego chwilę dla każdego biura. W testach ApiFactory podmienia go na FakeTimeProvider. | api/tests/Rezerwo.Api.Tests/ApiFactory.cs (RemoveAll<TimeProvider>) |
| `context/foundation/zlote-reguly.md:12` | Złote reguły: brak definicji tygodnia | Grep po context/ za week/tydzień trafia tylko tu (Weekly anonymization). Złote reguły nie definiują tygodnia finansowego, więc nie sprzeczą z regułą 06:00. Reguła tygodnia istnieje tylko w planie i OpenWiki. | brak |
| `web/apps/admin/components/occupancy-caption.ts:8` | occupancyCaption (początek dnia UTC) | Podpis tygodnia liczy od 00:00 UTC daty biura, bez strefy i godziny. Funkcja nie ma importów ani testów, więc nie wpływa dziś na UI. | brak (grep po web/: tylko definicja) |
| `web/apps/admin/components/occupancy-caption.ts:9` | occupancyCaption (poniedziałek przez getUTCDay) | Cofa datę do poniedziałku przez getUTCDay. To definicja tygodnia od poniedziałku 00:00, bez reguły 06:00. | brak |
| `web/apps/admin/components/occupancy-caption.ts:11` | occupancyCaption (koniec = start + 6 dni) | Podpis kończy się w niedzielę. Tydzień finansowy kończy się tuż przed poniedziałkiem 06:00, więc podpis niedziela-końcowa przy dacie nie oddaje godziny końca. | brak |
| `web/packages/date-utils/src/index.ts:12` | toOfficeDate | Zwraca lokalną datę kalendarzową biura. Poniedziałek 05:59 i 06:00 dają ten sam dzień, więc funkcja nie rozstrzyga tygodnia finansowego. Reużycie jej do klucza tygodnia pomyliłoby granicę o 6 godzin. | web/apps/booking/__tests__/date-utils.test.ts (linia 8) |
| `web/packages/api-client/src/index.ts:51` | mapRoom | Mapowanie wybiera konkretne pola i pomija nieznane, więc dodatkowe weekly_booking_count z API nie zmienia obiektu Room. Typ Room (linia 1) nie ma licznika. Klient wysyła domyślnie X-User-Id=1 (linia 71), czyli pracownika. UI licznika jest poza zakresem REZ-101. | web/packages/api-client/src/index.ts (getRooms); web/apps/admin/components/AdminPage.tsx; web/apps/booking/components/BookingPage.tsx |
| `web/packages/api-client/src/index.test.ts:19` | maps rooms and uses the seeded employee as the default user | Test porównuje wynik `getRooms` z dokładnym obiektem bez licznika, a odpowiedź jest zmockowana, więc dodanie pola w API go nie zmienia. UWAGA: ten test jest dziś czerwony w Rooms CI (`Unit`, oczekiwane `office: "Warszawa"`, otrzymane `"1"`). Przyczyna nie ma związku z tygodniem. Nie diagnozuję jej przed W5 (zob. `AGENTS.md` warsztatu). | brak (test sam jest wywołującym) |
| `web/apps/admin/components/AdminPage.tsx:20` | AdminPage: getRooms() | Panel pobiera sale i pokazuje pojemność i stawkę, bez tygodniowego licznika. Wyniki panelu i test admin.test.tsx nie zależą od początku tygodnia. | web/apps/admin/app/page.tsx (przez AdminPage); web/apps/admin/__tests__/admin.test.tsx |

### Ustalenia: bez wpływu (12)

| Plik:wiersz | Symbol | Powód |
|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:61` | RoomsController.Availability: FinanceWeek.LocalDay | Availability liczy granice dnia (LocalDay, a w linii 62 FollowingMidnightUtc), bez wpływu na tydzień. |
| `api/src/Rezerwo.Api/Bookings/RecurrenceSlot.cs:5` | RecurrenceSlot.NextWeeklyOccurrence | Dodaje 7 dni do daty i nie zależy od granicy tygodnia. |
| `api/tests/Rezerwo.Api.Tests/BookingRulesTests.cs:12` | BookingRulesTests.Day | Testy tworzą rezerwacje 1 grudnia (wtorek) na świeżej bazie dla każdego testu. |
| `api/tests/Rezerwo.Api.Tests/BookingAccessTests.cs:24` | Future_booking_delete_uses_expected_access | Rezerwacja na 2026-12-15 10:00Z (wtorek) i testy dostępu nie korzystają z granic tygodnia. |
| `api/tests/Rezerwo.Api.Tests/HttpSmokeTests.cs:27` | Lisbon_room_availability_resolves_office_time_zone | Test sprawdza dostępność dnia (/availability?date=) dla Lizbony, bez tygodnia. |
| `api/tests/Rezerwo.Api.Tests/BusinessRulesTests.cs:24` | Cancellation_within_two_hours_has_half_fee | Test własnego FakeTimeProvider na 2030-01-01 sprawdza opłatę za anulowanie w oknie 2 godzin. |
| `api/tests/Rezerwo.Api.Tests/PricingTests.cs:17` | ChargesStandardHalfHours | Wycena w półgodzinach dla UnixEpoch. |
| `api/src/Rezerwo.Api/Maintenance/MaintenanceService.cs:16` | MaintenanceService.Anonymize | Próg anonimizacji to 12 miesięcy, bez tygodnia. |
| `api/src/Rezerwo.Api/Maintenance/AuditRetention.cs:5` | AuditRetention.Retention | Retencja 4*7 dni to okno 28 dni liczone od chwili, bez kalendarza tygodni. |
| `api/src/Rezerwo.Api/Billing/BillingService.cs:72` | BillingMgr.FindCenters (miesiąc) | Rozliczenie grupuje po miesiącu UTC (strftime('%Y-%m')), bez tygodnia. |
| `web/packages/date-utils/src/index.ts:1` | todayIso | Zwraca datę UTC. |
| `web/apps/booking/__tests__/date-utils.test.ts:5` | booking date utilities | Test formatowania godzin akceptuje 13:00 lub 14:00, nie zależy od strefy ani tygodnia. |

### Przypuszczenia (1)

| Plik:wiersz | Symbol | Przypuszczenie |
|---|---|---|
| `api/db/migrations/001_init.up.sql:6` | ix_bookings_room_time | Indeks (room_id, starts_at_utc, ends_at_utc) obsłuży zapytanie o zakres tygodnia po starts_at_utc. Kolumny są TEXT, więc granice 05:00Z/06:00Z są porównywane leksykograficznie. Format zapisu granicy w parametrze musi zgadzać się z formatem w bazie (przypuszczenie, formatu zapisu Microsoft.Data.Sqlite nie sprawdzałem). Test na pełnej godzinie 06:00 to wychwyci. |

Nieprzeczytane: rezerwo-app/api/lib/Rezerwo.Finance.Weeks.dll: binarna, dekompilacja podana w zadaniu jako fakt potwierdzony; rezerwo-app/api/src/Rezerwo.Api/Billing/BillingController.cs, Maintenance/MaintenanceController.cs, Access/AccessService.cs: nie czytane w całości, tylko wyniki grepa (brak logiki tygodnia w grepie po wzorcach z zadania); rezerwo-app/web/apps/booking/components/BookingPage.tsx: czytane tylko linie widoczne w wynikach grepa (todayIso, formatDate), poza listą kandydatów; rezerwo-app/web/apps/*/app/*, packages/ui: nie czytane (poza listą kandydatów; grep po wzorcach z zadania bez trafień w web/ poza wymienionymi plikami); rezerwo-app/tickets/, README.md, check.sh/ps1, api/db/migrations/002_billing.*: poza listą kandydatów, grep po 'week/monday' w tickets/ bez trafień.

## rezerwo-e2e

### Ustalenia: wpływ zmiany (12)

| Plik:wiersz | Symbol | Skutek | Wywołania |
|---|---|---|---|
| `tests/fixtures/occupancy-response.ts:1` | occupancyAt | 2026-12-13T23:00:00Z to poniedziałek 2026-12-14 00:00 w Warszawie (UTC+1), czyli dokładnie stara granica tygodnia (pon 00:00). Po zmianie o 00:00 w poniedziałek obowiązuje jeszcze tydzień od pon 2026-12-07 06:00 = 2026-12-07T05:00Z do (wył.) 2026-12-14T05:00Z. | brak (grep po repozytorium: żaden plik nie importuje tej fixtury; testMatch w playwright.config.ts obejmuje tylko trzy specyfikacje) |
| `tests/fixtures/occupancy-response.ts:5` | occupancyResponse.rooms[0].bookings_in_week | Oczekiwane 1 wynika ze starej reguły: od 2026-12-13T23:00Z wchodzi tylko rezerwacja 23:00:00Z. Po zmianie tydzień to [2026-12-07T05:00Z, 2026-12-14T05:00Z), obie rezerwacje (22:59:59Z i 23:00:00Z) są w nim, więc wartość wyniesie 2. Pole nazywa się bookings_in_week, a nie weekly_booking_count, i kształt (rooms, source_bookings) różni się od listy Room z GET /rooms. | brak (żaden plik nie importuje occupancyResponse) |
| `tests/fixtures/occupancy-response.ts:7` | occupancyResponse.source_bookings[0] | Rezerwacja 2026-12-13T22:59:59Z (niedziela 23:59:59 w Warszawie) wg starej reguły należy do poprzedniego tygodnia. Po zmianie mieści się w [2026-12-07T05:00Z, 2026-12-14T05:00Z) i jest liczona do bieżącego tygodnia. | brak (żaden plik nie importuje occupancyResponse) |
| `tests/fixtures/occupancy-response.ts:8` | occupancyResponse.source_bookings[1] | Rezerwacja 2026-12-13T23:00:00Z (poniedziałek 2026-12-14 00:00 w Warszawie) wg starej reguły otwiera nowy tydzień, a wg nowej należy jeszcze do tygodnia zaczętego 2026-12-07T05:00Z. Razem z wierszem 7 daje 2 zamiast 1. | brak (żaden plik nie importuje occupancyResponse) |
| `tests/fixtures/admin-kpi.json:7` | nextGroupAt | 2027-01-04T00:00:00+01:00 = 2027-01-03T23:00Z to stary początek następnej grupy (pon 00:00). Po zmianie kolejny tydzień zaczyna się 2027-01-04T06:00+01:00 = 2027-01-04T05:00Z. | brak (żaden plik nie odwołuje się do admin-kpi.json) |
| `tests/support/booking-summary.ts:3` | ledgerBucket | Zakłada tydzień ISO od poniedziałku 00:00 (przesunięcie (getUTCDay()+6)%7 w dół do poniedziałku). ledgerBucket("2026-12-14") daje 2026-12-14, a po zmianie chwile pon 2026-12-14 00:00-05:59 czasu biura należą do tygodnia 2026-12-07. | brak (żaden plik nie importuje ledgerBucket) |
| `tests/support/booking-summary.ts:2` | ledgerBucket (wejście officeDate) | Funkcja przyjmuje samą datę (kotwica 12:00Z), bez godziny i strefy biura, więc nie potrafi wyrazić granicy pon 06:00 ani różnicy Warszawa/Lizbona. Po zmianie wymagałaby chwili i strefy. | brak (żaden plik nie importuje ledgerBucket) |
| `tests/api-rooms.spec.ts:14` | Object.keys(room).sort() toEqual [...] | Test wymaga dokładnie 7 pól Room. Po dodaniu weekly_booking_count (sortowane za office_id) oczekiwana lista musi zawierać nowe pole, jeśli odbiorca z X-User-Id=1 je dostaje. Jeśli plan ukryje pole (pominięcie w JSON), lista może pozostać bez zmian; przy null lub dodanym polu test padnie. | n/d (specyfikacja uruchamiana przez projekt api w playwright.config.ts) |
| `tests/api-rooms.spec.ts:3` | test GET /rooms zwraca uzgodniony zestaw pól sali | W żadnej z trzech specyfikacji nie ma testu wartości weekly_booking_count ani granic tygodnia (Warszawa 05:00Z/04:00Z, Lizbona 06:00Z); e2e sprawdza tylko zestaw pól. Pokrycie granic leży w testach API w rezerwo-app. | n/d (specyfikacja) |
| `playwright.config.ts:23` | ...(apiUrl ? [{ name: "api" ... }] : []) | Projekt api (jedyny dotykający GET /rooms) powstaje tylko gdy ustawiono REZERWO_API_URL. Bez niej zmiana pola nie wpłynie na wynik domyślnego npm test. | n/d (konfiguracja Playwright) |
| `README.md:44` | opis testu kontraktu API | Dokumentacja mówi o dokładnym zestawie pól GET /rooms; po dodaniu weekly_booking_count opis i test trzeba uaktualnić razem. | n/d (dokumentacja) |
| `README.md:22` | REZERWO_API_URL | Test kontraktu API jest pomijany bez tej zmiennej, więc regresję pola trzeba uruchomić jawnie: REZERWO_API_URL=... npm test -- --project api. | n/d (dokumentacja) |

### Ustalenia: bez wpływu (7)

| Plik:wiersz | Symbol | Powód |
|---|---|---|
| `tests/fixtures/admin-kpi.json:5` | selectedGroup | Bez wpływu przy tym zegarze: clock 2027-01-01T10:00+01:00 = 09:00Z (piątek). |
| `tests/fixtures/finance-csv.ts:9` | financeCsv.requestedDate / fileName / expectedRoomRows | Bez wpływu: 2026-12-10 to czwartek. |
| `tests/fixtures/dashboard-calendar.ts:3` | dashboardCalendar.firstDayOfWeek | Bez wpływu: pierwszym dniem tygodnia nadal jest poniedziałek (1). |
| `tests/fixtures/recurring-booking.ts:4` | weeklySeries.occurrences | Bez wpływu: 2026-12-09, 2026-12-16 i 2026-12-23 to środy, odstęp 7 dni zależy od kotwicy, a nie od początku tygodnia; daty bez godzin, nie leżą przy granicy poniedziałek 06:00. |
| `playwright.config.ts:29` | webServer booking/admin | Bez wpływu: projekty booking i admin uruchamiają frontend na danych przykładowych, bez API, więc nie zależą od początku tygodnia ani od pola weekly_booking_count. |
| `tests/admin-rooms.spec.ts:11` | columnheader toHaveText [Sala, Pojemność, Stawka, Wyposażenie] | Bez wpływu na dane tygodnia (brak dat i liczników). |
| `tests/booking.spec.ts:19` | Początek 10:00 / Koniec 11:00 | Bez wpływu: scenariusz na danych przykładowych, godzina 10:00 jest daleko od granicy pon 06:00, test nie wybiera daty ani nie sprawdza liczników. |

### Przypuszczenia (5)

| Plik:wiersz | Symbol | Przypuszczenie |
|---|---|---|
| `tests/fixtures/admin-kpi.json:4` | summaryGroups | Pole `summaryGroups` ma etykiety `2026-P52` i `2026-P53`, a `nextGroup` to `2027-P01`: numery tygodni ISO z prefiksem roku, liczone od poniedziałku. Nie wiadomo, jak nazwać grupy tygodni zaczynających się o 06:00, ani jak aplikacja je tworzy (kodu nie czytałem). |
| `tests/fixtures/finance-csv.ts:4` | content (wiersz 2026-12-14,6) | CSV ma tylko daty, bez godzin, więc nie widać, czy wiersz dotyczy dnia czy tygodnia. Jeżeli to wiersze tygodniowe kluczowane poniedziałkiem, rezerwacje z pon 2026-12-14 00:00-05:59 (Warszawa) przejdą do wiersza 2026-12-07; liczby 4 i 6 mogą się zmienić. Nie wiadomo, kto generuje CSV (kodu nie czytałem). |
| `tests/fixtures/dashboard-calendar.ts:4` | dashboardCalendar.endDateInclusive | Włączny koniec daty sugeruje tydzień pon-niedz. Tydzień finansowy kończy się tuż przed pon 06:00, więc ostatni włączny dzień byłby następnym poniedziałkiem (do 05:59). Niejasne, czy kalendarz pulpitu ma stosować regułę finansową (kodu frontendu nie czytałem; plan wyłącza UI z zakresu). |
| `tests/api-rooms.spec.ts:5` | headers X-User-Id | Rola i biuro użytkownika 1 nie wynikają z tego pliku (kodu aplikacji nie czytałem), a od nich zależy, czy pole weekly_booking_count pojawi się w odpowiedzi (reguła 9 z REZ-100). |
| `tests/api-rooms.spec.ts:13` | pętla po wszystkich salach | Ten sam zestaw kluczy jest wymagany dla każdej sali. Jeśli office manager widzi licznik tylko dla sal swojego biura (pytanie 2 w planie), zestawy pól w jednej liście mogą się różnić i asercja w pętli wymaga rozdzielenia przypadków. Zależy od nieuzgodnionej decyzji o dostępie. |

Nieprzeczytane: rezerwo-e2e/.gitignore (poza zakresem: nie dotyczy tygodnia); rezerwo-e2e/package-lock.json (plik blokady zależności, bez treści testowej).

## rezerwo-reports

### Ustalenia: wpływ zmiany (24)

| Plik:wiersz | Symbol | Skutek | Wywołania |
|---|---|---|---|
| `raport_tygodniowy.py:21` | _week_bounds (monday) | Tydzień liczony od poniedziałku wg dnia kalendarzowego (weekday()), bez godziny. Po zmianie poniedziałek przed 06:00 lokalnie należy jeszcze do poprzedniego tygodnia, a ta funkcja dostaje tylko datę i tego nie rozróżni; trzeba przekazywać chwilę albo cofać datę o 7 dni przed 06:00. | raport_tygodniowy.py:64 (rows_for_report) |
| `raport_tygodniowy.py:22` | _week_bounds (start_local) | Początek tygodnia to poniedziałek 00:00 czasu biura (time.min). Do zmiany na 06:00 (time(6, 0)) w strefie biura; konwersja astimezone(utc) w wierszu 25 zostaje, więc Warszawa da 05:00Z zimą i 04:00Z po 2026-03-29, Lizbona 06:00Z zimą i 05:00Z po zmianie czasu. | raport_tygodniowy.py:64 (rows_for_report) |
| `raport_tygodniowy.py:24` | _week_bounds (end_local) | Koniec tygodnia (wyłącznie) to następny poniedziałek 00:00 lokalnie; po zmianie następny poniedziałek 06:00 lokalnie. Rezerwacje z poniedziałku 00:00-05:59 lokalnie przechodzą z nowego tygodnia do poprzedniego. | raport_tygodniowy.py:64 (rows_for_report) |
| `raport_tygodniowy.py:63` | rows_for_report (local_day) | Domyślny tydzień to data lokalna z bieżącej chwili (.date()). W poniedziałek przed 06:00 data wskazuje poniedziałek, więc po samej podmianie godziny raport pokazałby przyszły tydzień zamiast bieżącego; potrzebne przesunięcie o 6 godzin lub cofnięcie o 7 dni. Przy --tydzien podana data oznacza poniedziałek 06:00 tego dnia, bez konfliktu. | raport_tygodniowy.py:100 (main), tests/test_raport.py (rows_for_report) |
| `raport_tygodniowy.py:65` | rows_for_report (count) | Porównanie start <= booking < end jest półotwarte i zgodne z regułą (06:00 należy do nowego tygodnia). Nie wymaga zmiany, o ile start i end są w UTC. | raport_tygodniowy.py:100 (main) |
| `raport_tygodniowy.py:72` | rows_as_json (nazwa pola) | Eksport JSON nazywa licznik bookings_in_week, a plan REZ-101 nazywa pole API weekly_booking_count. Dwie nazwy tej samej metryki; po zmianie definicji tygodnia warto zdecydować, czy raport zachowuje starą nazwę (testy ją przypinają). | raport_tygodniowy.py:102 (main --json), tests/test_raport.py:95 |
| `raport_tygodniowy.py:92` | main --tydzien help | Opis opcji mówi o dowolnym dniu tygodnia i domyślnie dzisiejszym dniu w strefie biura. Po zmianie jest nieścisły w poniedziałek przed 06:00 (dziś należy wtedy do poprzedniego tygodnia); tekst do aktualizacji. | raport_tygodniowy.py:100 (main) |
| `definicje.md:7` | Week (definicja) | Definicja tygodnia: poniedziałek 00:00 do końca niedzieli w strefie biura. Wprost sprzeczna z nową regułą (poniedziałek 06:00 do tuż przed 06:00 następnego poniedziałku); dokument do aktualizacji. | brak (dokument; README.md:3 i raport_tygodniowy.py go przywołują) |
| `definicje.md:11` | Bookings in a week (definicja) | Definicja liczby rezerwacji w tygodniu powtarza granice poniedziałek 00:00 i koniec niedzieli; do aktualizacji razem z wierszem 7. | brak (dokument) |
| `definicje.md:3` | wymóg spójności z innymi systemami | Dokument wymaga, by inne systemy pokazujące te liczby dawały ten sam wynik. Licznik z GET /rooms (REZ-101) musi więc zgadzać się z raportem; bez zmiany raportu i definicji oba źródła rozjadą się dla rezerwacji w poniedziałek 00:00-05:59 lokalnie. | brak (dokument) |
| `definicje.md:23` | nazwa pola metryki | Definicja każe nazywać pole w API i eksportach bookings_in_week, a plan REZ-101 używa weekly_booking_count. Konflikt nazw do rozstrzygnięcia (zmiana definicji albo nazwy pola). | brak (dokument) |
| `README.md:16` | opis domyślnej daty | Opis mówi, że bez --tydzien używana jest dzisiejsza data lokalna biura. Po zmianie w poniedziałek przed 06:00 bieżący tydzień zaczął się tydzień wcześniej; zdanie do uzupełnienia. | brak (dokument) |
| `README.md:14` | nazwy pól JSON | README podaje pole bookings_in_week w eksporcie JSON; dotyczy tej samej kwestii nazewnictwa co definicje.md:23 (weekly_booking_count w planie). | brak (dokument) |
| `AGENTS.md:5` | reguła testów raportów | Zmiana raportu wymaga testów na bazach in-memory (tests/test_raport.py). Nie zależy od początku tygodnia, ale wiąże proces zmiany. | brak (dokument) |
| `exports/finance_partition.py:4` | _EPOCH | Epoka partycji to poniedziałek 2025-01-06 jako data kalendarzowa; okresy zaczynają się o północy (00:00) poniedziałku, a nie o 06:00. Funkcja przyjmuje date, więc w obecnej postaci nie odwzoruje granicy 06:00. | exports/finance_partition.py:8 |
| `exports/finance_partition.py:8` | partition_key | Klucz partycji liczony jako dni od epoki podzielone przez 7, czyli tydzień poniedziałek 00:00. Nie zgadza się z tygodniem finansowym 06:00 po zmianie. Jedyny wywołujący w repozytorium to tests/test_export_contract.py:3,7,8, brak wywołań produkcyjnych. | tests/test_export_contract.py:3,7,8; brak wywołań produkcyjnych w repozytorium |
| `sql/manager_digest.sql:2` | cutoff.date_from | Początek tygodnia wyliczany z daty :local_today jako poniedziałek (przesunięcie strftime('%w') + 6 mod 7), bez godziny i bez strefy biura. Po zmianie nie obsłuży poniedziałku przed 06:00 ani granicy 06:00. | brak |
| `sql/manager_digest.sql:6` | room_occupancy_day (granica dzienna) | Zlicza z agregatu dziennego (booking_day_local, booking_count) w oknie od date_from do date_from + 7 dni. Granica 06:00 leży wewnątrz dnia, więc przy agregacji dziennej jej nie da się odwzorować; wynik różni się od raportu i API dla rezerwacji w poniedziałek 00:00-05:59. | brak |
| `sql/office_utilization.sql:3` | period_start (date_trunc week) | Okres to date_trunc('week', ...) po konwersji do strefy biura, czyli tydzień od poniedziałku 00:00 lokalnie. Po zmianie granica 06:00 wymaga przesunięcia o 6 godzin przed obcięciem; składnia (date_trunc, AT TIME ZONE, ::date) nie jest SQLite. | brak |
| `sql/room_history.sql:3` | period (strftime %W) | Okres to strftime('%Y-P%W') z dnia lokalnego (booking_day_local), czyli kubełki tygodniowe od poniedziałku 00:00 liczone na agregacie dziennym. Po zmianie rezerwacje z poniedziałku 00:00-05:59 trafiają do złego okresu; granicy 06:00 nie da się wyrazić na danych dziennych. | brak |
| `tests/test_raport.py:43` | test_report_shows_new_week_at_0030_on_monday_office_time | czerwony. Rezerwacje: pt 12-11 09:00Z, pn 12-14 09:00Z, wt 12-15 09:00Z. Nowy tydzień 12-07 trwa od 12-07 05:00Z do 12-14 05:00Z (Warszawa UTC+1). Now 12-13 22:30Z (nd 23:30 lokalnie): w tygodniu 12-07 leży 1 rezerwacja, asercja 1 zielona. Now 12-13 23:30Z to pn 00:30 lokalnie, przed 06:00, więc nadal tydzień 12-07, czyli 1, a asercja (wiersz 54) oczekuje 2: czerwona. Uwaga: naiwna podmiana time.min na 06:00 bez cofania w poniedziałek przed 06:00 dałaby tu 2 i test zostałby zielony mimo błędu; test opisuje starą regułę i trzeba go przepisać na 05:59 i 06:00. | brak (test) |
| `tests/test_raport.py:54` | asercja count_at 23:30Z == 2 | Asercja koduje starą regułę: 00:30 w poniedziałek lokalnie to już nowy tydzień. Po zmianie 00:30 należy jeszcze do poprzedniego tygodnia, wynik 1, oczekiwane 2: czerwony. | brak (test) |
| `tests/test_raport.py:65` | test_boundary_and_dst_week_end_are_local_boundaries | czerwony. Tydzień 12-07: 12-07 05:00Z do 12-14 05:00Z. Rezerwacje 12-13 22:59:59Z i 12-13 23:00:00Z są obie w środku, wynik 2, asercja (wiersz 70) oczekuje 1: czerwony już na pierwszej asercji. Druga część: tydzień 03-23 trwa od 03-23 05:00Z (CET) do 03-30 04:00Z (CEST); 03-29 21:59:59Z i 22:00:00Z są obie w środku, wynik 2, oczekiwane 1: też czerwony. | brak (test) |
| `tests/test_raport.py:11` | database() (schemat testowy) | Schemat in-memory ma tylko offices, rooms, bookings i jedno biuro Europe/Warsaw; brak Lizbony i brak przypadków 05:59/06:00 w poniedziałek, więc nowe reguły (strefa każdego biura, granica 06:00) nie mają pokrycia bez dodania testów. | brak (test) |

### Ustalenia: bez wpływu (14)

| Plik:wiersz | Symbol | Powód |
|---|---|---|
| `raport_tygodniowy.py:62` | rows_for_report (zone) | Strefa pochodzi z offices.time_zone każdego biura osobno, więc Warszawa i Lizbona dostają własne granice bez zmiany tego wiersza. |
| `raport_tygodniowy.py:53` | rows_for_report (bookings query) | Zapytanie bierze tylko status 'confirmed' i starts_at_utc, bez granic tygodnia; zgodne z planem (anulowane nie liczą się, liczy się początek). |
| `raport_tygodniowy.py:12` | _utc | Parsowanie znacznika UTC z SQLite nie zależy od początku tygodnia. |
| `definicje.md:13` | zasady liczenia (start, anulowane, przeszłe) | Reguły liczenia po początku spotkania, bez anulowanych i z przeszłymi nie zależą od granic tygodnia. |
| `README.md:11` | przykład --tydzien 2026-12-07 | Przykład wskazuje poniedziałek 2026-12-07; po zmianie oznacza tydzień od 2026-12-07 06:00 lokalnie. |
| `exports/rolling_activity.py:5` | last_week_activity | Okno kroczące 7 dni od chwili now, bez kalendarzowego początku tygodnia; zmiana reguły tygodnia go nie dotyczy. |
| `sql/data_freshness.sql:3` | seen_last_week | Okno kroczące -7 days od datetime('now'), miara świeżości danych, nie tydzień kalendarzowy. |
| `tests/test_raport.py:36` | test_cancelled_booking_is_not_counted_and_active_empty_room_is_zero | zielony. |
| `tests/test_raport.py:57` | test_report_uses_starts_not_created_at | zielony. |
| `tests/test_raport.py:78` | test_report_without_active_rooms_prints_headers | zielony. |
| `tests/test_raport.py:91` | test_json_export_uses_bookings_in_week | zielony. |
| `tests/test_export_contract.py:6` | test_first_batch_after_holiday_rotates_partition | zielony, o ile partition_key nie zostanie zmieniony. |
| `requirements.txt:2` | tzdata | Pakiet tzdata zapewnia strefy dla ZoneInfo (Europe/Warsaw, Europe/Lisbon); potrzebny także po zmianie. |
| `pytest.ini:3` | testpaths | Zbiera tylko tests/, czyli oba pliki testowe (test_raport.py, test_export_contract.py). |

### Przypuszczenia (3)

| Plik:wiersz | Symbol | Przypuszczenie |
|---|---|---|
| `exports/finance_partition.py:7` | partition_key (konsumenci eksportu) | Czy zewnętrzni odbiorcy plików partycjonowanych (nazwa finance_partition sugeruje tydzień finansowy) oczekują granicy 06:00, nie wynika z repozytorium. Zmiana klucza zmieniłaby przypisanie rezerwacji do partycji, więc wymaga decyzji właściciela eksportu. |
| `sql/manager_digest.sql:5` | room_occupancy_day (schemat spoza repozytorium) | Czy tabela room_occupancy_day trzyma godzinę rezerwacji albo da się ją przeliczyć z podziałem o 06:00, nie wynika z repozytorium (tabeli nie ma w schemacie testów, tests/test_raport.py:11-16). Naprawa wymagałaby zmiany tabeli po stronie dostawcy. |
| `sql/office_utilization.sql:6` | booking_fact (schemat spoza repozytorium) | Źródło booking_fact (kolumny office_time_zone, status) nie należy do schematu SQLite aplikacji ani do schematu testów; dokąd i przez kogo jest uruchamiany ten skrypt, nie wynika z repozytorium. |

Nieprzeczytane: rezerwo-reports/.gitignore (poza listą plików do przeczytania).

## Skutki wspólne dla repozytoriów

1. Licznik w API (REZ-101), raport tygodniowy i `definicje.md` dadzą różne liczby dla rezerwacji z poniedziałku 00:00–05:59, dopóki raport i definicja nie przejmą reguły 06:00.
2. Rezerwacje seedowe leżą z dala od granicy 05:00Z/06:00Z, więc istniejące dane i testy nie wykryją błędu granicy. Potrzebne są testy na 05:59 i 06:00 oraz osobny przypadek Lizbony.
3. Decyzje do podjęcia przez zespół (nie podejmuję ich): która nazwa pola jest obowiązująca, czy zmienić `definicje.md` czy dodać osobną metrykę "tydzień finansowy", czy `OccupancyWindow`, klucz eksportu i partycje mają iść za tygodniem finansowym.

## Zakres i ograniczenia

- Skaner `rezerwo-app` w dwóch wyszukiwaniach po całym `repos/rezerwo-app` zobaczył wiersze z wcześniejszych plików `REZ-101-impact*.md`, choć miał ich nie czytać. Zgłosił to i twierdzi, że oparł pozycje na własnym odczycie kodu. Zgodność pozycji z kodem potwierdził skrypt, ale niezależności od wcześniejszej wersji nie da się udowodnić.
- Pliki nieprzeczytane i poza zakresem są wymienione pod każdym repozytorium. `lib/Rezerwo.Finance.Weeks.dll` przeczytałem osobno przez dekompilację (`csharp-ls`), skanery dostały jej semantykę jako fakt.
- Testów repozytoriów .NET i frontendu nie uruchamiałem.

## Weryfikacja

Agent `verifier` (sonnet) sprawdził wnioski: wszystkie twierdzenia A–D potwierdzone, a jego pięć uwag wprowadziłem do tego pliku (60 rezerwacji historycznych zamiast 56, etykiety grup w `admin-kpi.json`, kolejność walidacji w `BookingService`, aktualizacja sposobu oceny testów, sformułowanie o rezerwacji `23:00:00Z`).

- **Doświadczenie na kopii `rezerwo-reports`** (scratchpad, oryginał nietknięty): `python` 3.12.7 jest, `pytest` nie ma. Testy uruchomił własny skrypt wywołujący funkcje `test_*`, a `capsys` zastąpiła atrapa. Wariant z poprawną implementacją (granice 06:00 oraz data lokalna z chwili cofniętej o 6 godzin): czerwone dokładnie `test_report_shows_new_week_at_0030_on_monday_office_time` i `test_boundary_and_dst_week_end_are_local_boundaries`, reszta zielona, `test_export_contract.py` zielony. Wariant naiwny (tylko `time(6, 0)`): czerwony tylko `test_boundary_and_dst_week_end_are_local_boundaries`, a `test_report_shows_new_week_at_0030_on_monday_office_time` zielony mimo błędu. Część DST testu granic w wariancie naiwnym to rachunek, nie uruchomienie (test pada wcześniej, na pierwszej asercji); w wariancie poprawnym część DST sprawdzono osobno i daje 2 zamiast 1.
- **Seed (`SqliteExtensions.cs`)**: 20 rezerwacji nadchodzących, po 4 dla sal 1–5, od 2026-12-02 09:00Z do 2026-12-06 15:00Z; 0 rezerwacji historycznych w tygodniu 2026-11-30T05:00Z – 2026-12-07T05:00Z. Wynik policzony skryptem Pythona na algorytmie z kodu, bez uruchamiania seeda.
- **Brak wywołań** (`OccupancyCacheKey`, `BookingExportKey`, `RecurrenceSlot`, `AuditRetention`, `occupancyCaption`; `OccupancyWindow` tylko w teście): potwierdzone wyszukiwaniem po całym `repos/`. Wywołań przez refleksję lub DI wyszukiwanie nie wykrywa.
- **E2E**: fixtury i `tests/support` nieimportowane, rachunki dla `occupancy-response.ts` (2 zamiast 1) i `admin-kpi.json` (`2027-01-04T05:00Z`) potwierdzone.
- Numery wierszy w raporcie `verifiera` dla `api-rooms.spec.ts` (38–46) i `playwright.config.ts` (71–73) nie istnieją (pliki mają 24 i 46 wierszy). Treść twierdzeń zgadza się z odczytem plików, a wiersze w tej mapie pochodzą ze skanerów i przeszły sprawdzenie skryptem.
- Niewykonane: testy .NET, testy Playwright, test jednostkowy `api-client` (jest czerwony w Rooms CI z przyczyny niezwiązanej z tygodniem).
