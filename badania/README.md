# Materiały do badań — szablony

Status: planowanie. Brak wyników eksperymentów.

`katalog-przypadkow.csv` służy do zapisania stanu rzeczywistego i oczekiwań przed badaniem. Przypadki pilotażowe i końcowe należy rozróżniać. Docelowo roboczo 10 przypadków problemowych i 5 bezpiecznych, do potwierdzenia po pilotażu.

`wyniki.csv` zapisuje wykrycia i decyzje wydania oddzielnie. Narzędzie, które zakończyło się błędem, nie otrzymuje automatycznie wyniku „brak problemów”. Nierozstrzygnięte zgłoszenia pozostają jawne. Dodatkowe rzeczywiste podatności nie są z definicji fałszywymi alarmami.

`czasy.csv` służy do porównania tego samego poprawnego commitu z kontrolami i bez nich. Zapisać warunki pamięci podręcznej, czas kolejki i czas wykonania. Surowe raporty, wersje i bazy muszą pozwalać wyjaśnić wyniki.

Pliki zawierają wyłącznie nagłówki. Nie zawierają przykładowych wyników, które można pomylić z pomiarami. CSV używa UTF-8 i separatora średnikowego.
