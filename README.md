# FRK.04 Trainer

Mobilny symulator egzaminu praktycznego FRK.04, oparty na React i Vite. Aplikacja działa bez logowania i bez własnego backendu.

## Katalog arkuszy

Aplikacja zawiera 15 kart ćwiczeniowych:

- **1 arkusz referencyjny (czerwiec 2024):** manicure biologiczny i pielęgnacja parafinowa dłoni. Kryteria R.1–R.6 oraz akceptowane odpowiedzi opracowano na podstawie udostępnionego pliku „FRK.04-01-24.06-SG — Zasady oceniania” (36 kryteriów).
- **10 rekonstrukcji tematów archiwalnych (2021–2026):** pielęgnacja twarzy, sonoforeza, pielęgnacja stóp, masaż twarzy u klientki w ciąży, depilacja woskiem z kartridża, zabieg antycellulitowy z ultradźwiękami i owijaniem ciała, pedicure biologiczny, pielęgnacja aparaturowa twarzy, mikrodermabrazja z sonoforezą oraz masaż chińskimi bańkami.
- **4 dodatkowe moduły szkoleniowe FRK.04:** pielęgnacja skóry naczyniowej, manicure klasyczny i regenerująca pielęgnacja dłoni, peeling kawitacyjny z darsonwalizacją oraz stylizacja brwi i rzęs.

Czternaście kart archiwalnych i modułowych jest oznaczonych jako **rekonstrukcje szkoleniowe**, a nie oficjalne klucze CKE. Szczegółowe oficjalne klucze oceniania tych sesji nie były dostępne w materiałach źródłowych. Każda rekonstrukcja ma autorską rubrykę 18 kryteriów rozmieszczonych w sekcjach R.1–R.6. Nie należy przedstawiać jej jako dokładnego oficjalnego schematu oceniania CKE.

## Przebieg ćwiczenia

1. Wybierz kompletny scenariusz klienta.
2. Zapoznaj się z opisem i celem zadania.
3. Przejdź kolejno przez sekcje R.1–R.6, zaznaczając jedną lub kilka odpowiedzi zgodnie z poleceniem.
4. Przed wysłaniem możesz sprawdzić i zmienić odpowiedzi.
5. Po sprawdzeniu całej karty zobaczysz wynik, prawidłowe odpowiedzi i wyjaśnienia błędów.

Limit czasu wynosi 120 minut i można go wyłączyć. Historia podejść jest zapisywana lokalnie w przeglądarce. Arkusz referencyjny z czerwca 2024 r. jest oceniany w skali 36 kryteriów; próg 27/36 wynika z udostępnionego klucza. W rekonstrukcjach stosowany jest wyraźnie oznaczony próg szkoleniowy 75%, który nie jest przedstawiany jako oficjalny próg zaliczenia CKE.

## Uruchomienie

```bash
npm install
npm run dev
```

## Budowanie projektu

```bash
npm run build
```

## Źródła i pochodzenie treści

- Udostępniony klucz oceniania: „FRK.04-01-24.06-SG”, plik `frk4_cz24_klucz1.pdf`.
- Udostępnione notatki analityczne: „Analitika i klucze CKE — FRK.04 (styczeń 2027)”.
- Pozostałe tematy sesji oparto na podsumowaniach archiwalnych. Jeśli nie był dostępny odpowiedni oficjalny plik „Zasady oceniania”, warianty odpowiedzi i objaśnienia opracowano jako materiał szkoleniowy.

## Ważne

Przeciwwskazania, czasy ekspozycji, parametry urządzeń i zgodność preparatów należy zawsze sprawdzać w treści konkretnego zadania oraz w instrukcji producenta. Jest to niezależny projekt edukacyjny, a nie oficjalny produkt CKE.

## Układ źródeł

Kod aplikacji znajduje się w edytowalnych plikach w katalogu `src/` (`main.jsx`, `style.css`). Konfiguracja Vite znajduje się w katalogu głównym repozytorium. Archiwalny plik ZIP pozostaje kopią zapasową.
