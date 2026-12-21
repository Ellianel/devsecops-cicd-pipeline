# Materiały do badań — szablony

Status: Faza 1 — zapisano 3 wstępne pomiary bazowe (bez_kontroli) w czasy.csv (commit f585117, run 50809405006). Pliki katalog-przypadkow.csv i wyniki.csv pozostają pustymi szablonami (brak wyników eksperymentów wykrywalności).

`katalog-przypadkow.csv` służy do zapisania stanu rzeczywistego i oczekiwań przed badaniem. Przypadki pilotażowe i końcowe należy rozróżniać. Docelowo roboczo 10 przypadków problemowych i 5 bezpiecznych, do potwierdzenia po pilotażu.

`wyniki.csv` zapisuje wykrycia i decyzje wydania oddzielnie. Narzędzie, które zakończyło się błędem, nie otrzymuje automatycznie wyniku „brak problemów”. Nierozstrzygnięte zgłoszenia pozostają jawne. Dodatkowe rzeczywiste podatności nie są z definicji fałszywymi alarmami.

`czasy.csv` służy do porównania tego samego poprawnego commitu z kontrolami i bez nich. Zapisać warunki pamięci podręcznej, czas kolejki i czas wykonania. Surowe raporty, wersje i bazy muszą pozwalać wyjaśnić wyniki.

Metodologia liczenia kolumn czasowych w `czasy.csv`: `czas_kolejki_s` = `job.started_at - job.created_at`, `czas_wykonania_potoku_s` = `job.completed_at - job.started_at`, `czas_testow_s` = krok `dotnet test`, `czas_budowania_s` = suma `dotnet restore --locked-mode` + `dotnet build` + `docker build`. Puste pola w kolumnach skanerów oznaczają brak danej kontroli w wariancie `bez_kontroli`; właściwe sparowane pomiary (10× bez kontroli vs 10× z kontrolami na jednym commicie) zaplanowano w Fazie 5.

Pliki `katalog-przypadkow.csv` i `wyniki.csv` zawierają wyłącznie nagłówki. Nie zawierają przykładowych wyników, które można pomylić z pomiarami. CSV używa UTF-8 i separatora średnikowego (`;`).
