# Polityka bezpieczeństwa repozytorium (`SECURITY.md`)

## 1. Charakter projektu

Niniejsze repozytorium stanowi środowisko badawcze pracy inżynierskiej pt. *„Projekt i implementacja potoku CI/CD z automatycznymi kontrolami bezpieczeństwa dla aplikacji konteneryzowanych oraz ocena skuteczności wykrywania podatności”* (autor: **Michał Niekłań**, Szkoła Wyższa im. Pawła Włodkowica w Płocku).

Zamieszczona aplikacja referencyjna **HelpDesk IT** (ASP.NET Core MVC, .NET 10) jest kontrolowanym obiektem badań pochodzącym z projektu przedmiotowego (`Ellianel/HelpDesk-IT`, zamrożony snapshot z commitu `0969b72`, oznaczony w tym repozytorium tagiem `baseline-v1.0.0` na commicie `1edab60`).

## 2. Izolacja wariantów eksperymentalnych

- Wszystkie kontrolowane przypadki testowe z celowo wprowadzonym problemem bezpieczeństwa tworzone będą wyłącznie na osobnych, izolowanych gałęziach **`exp/case-XX-...`**, odbitych bezpośrednio od zamrożonego punktu bazowego **`baseline-v1.0.0`**.
- Gałęzie eksperymentalne **nigdy nie są scalane** do gałęzi `main`, nie są publikowane jako gotowe obrazy w rejestrze GHCR i nie mogą trafiać do zwykłego wdrożenia.
- Warianty podatne uruchamiane są wyłącznie w odizolowanym środowisku laboratoryjnym (np. port `127.0.0.1:8080`, brak wystawiania bazy danych na interfejs zewnętrzny).

## 3. Sekrety i dane testowe

- W repozytorium oraz eksperymentach wykrywania sekretów **nigdy nie używa się prawdziwych haseł, tokenów API, kluczy prywatnych ani danych osobowych**.
- Wszystkie przypadki z kategorii sekretów wykorzystują wyłącznie **syntetyczne atrapy** oznaczane jako testowe.
- Plik `.env` jest ignorowany przez `.gitignore` — w repozytorium znajduje się jedynie szablon `.env.example`.

## 4. Bezpieczeństwo samego potoku (*Security OF the pipeline*)

- Zewnętrzne akcje GitHub Actions są przypinane wyłącznie po pełnym **40-znakowym identyfikatorze SHA commitu** (nigdy po zmiennych tagach typu `@v4` lub `@latest`).
- Zadania budujące i skanujące działają z minimalnymi uprawnieniami (`permissions: contents: read`) oraz z wyłączonym zapisywaniem tokenu w repozytorium (`persist-credentials: false`).
- Publikacja obrazu (planowana w Fazie 3) będzie odizolowana w osobnym zadaniu uruchamianym wyłącznie dla zaufanej gałęzi `main` po pozytywnym przejściu bramki polityki w modelu ***fail-closed*** (błąd skanera lub brak raportu = wstrzymanie publikacji).

## 5. Zgłaszanie problemów

W przypadku zauważenia przypadkowego ujawnienia wrażliwych danych lub niezamierzonego błędu konfiguracji w tym repozytorium prosimy o niezwłoczny kontakt z autorem poprzez funkcję **Issues** (bez publikowania poufnych treści).
