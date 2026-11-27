# Pip uczy angielskiego 🐥

Prosta aplikacja do nauki angielskiego dla dziecka (ok. 7 lat). Interfejs po polsku, maskotka Pip, mnóstwo zabaw, animacji i nagród. Jeden plik HTML, bez frameworków, bez serwera i bez zbierania danych.

## Co jest w środku

- **Słówka:** 24 grupy (ok. 220 słówek) z obrazkiem, polskim tłumaczeniem, wymową zapisaną polskimi literami i czytaniem na głos.
- **Zdania:** ponad 100 zdań układanych z klocków, w tym tryb **„Ze słuchu”**.
- **Rozmowy:** 8 scenek (sklep, szkoła, urodziny, babcia…), w których dziecko odpowiada po angielsku.
- **Gry:** quiz, memory, balony, „Pip mówi”, kolorowanie, literki, łapanie, luki w zdaniach, pytania i odpowiedzi.
- **Historyjki** z wyborem zakończenia, animowany **Dzień Pipa**, wizytówka **„O mnie”**, rymowanki.
- **Mapa przygody** z 17 wyspami, gwiazdki, naklejki, prezent dnia i seria dni.
- **Szafa i pokój Pipa:** ubranka, dodatki i meble kupowane za gwiazdki.
- **Panel dla rodzica** (zabezpieczony zadaniem z mnożenia): postępy, słówka do powtórki, wykres ostatnich 7 dni, ustawienia (poziom trudności, tłumaczenia, wymowa, dźwięk), reset.
- Powtórki rozłożone w czasie: trudniejsze słówka pojawiają się częściej.
- Działa na telefonie, tablecie i komputerze, w jasnym i ciemnym motywie, szanuje ustawienie ograniczenia animacji.

## Uruchomienie

Wystarczy otworzyć `index.html` w przeglądarce. Do instalacji jako aplikacja (PWA) i pracy offline plik musi być serwowany przez HTTPS lub `localhost`.

### Publikacja na GitHub Pages

1. Utwórz repozytorium i wgraj wszystkie pliki z tego folderu do gałęzi `main`.
2. W repozytorium: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, wybierz `main` i katalog `/ (root)`.
3. Po chwili aplikacja będzie pod adresem `https://TWOJA-NAZWA.github.io/NAZWA-REPOZYTORIUM/`.
4. Na telefonie otwórz adres i wybierz „Dodaj do ekranu głównego”.

### Lokalnie z serwerem

```bash
python3 -m http.server 8080
# potem: http://localhost:8080
```

## Pliki

| Plik | Opis |
| --- | --- |
| `index.html` | Cała aplikacja (HTML, CSS i JavaScript) |
| `manifest.webmanifest` | Dane do instalacji jako aplikacja |
| `sw.js` | Cache do pracy offline |
| `icon.svg` | Ikona aplikacji |

## Dane i prywatność

Postępy (gwiazdki, naklejki, wyniki, ubranka, imię z „O mnie”) zapisują się tylko w `localStorage` przeglądarki na danym urządzeniu. Nic nie jest wysyłane na żaden serwer. Zmiana przeglądarki lub urządzenia oznacza nowy zapis. Reset jest w panelu dla rodzica.

Z internetu pobierane są wyłącznie czcionki z Google Fonts (Baloo 2, Nunito). Bez nich aplikacja używa czcionek systemowych.

## Głos

Czytanie na głos korzysta z syntezy mowy przeglądarki (`speechSynthesis`), więc jakość i dostępność angielskiego głosu zależą od urządzenia. Dźwięk można wyłączyć przyciskiem w pasku u góry lub w panelu rodzica.

## Jak dodać słówka i zdania

Wszystko jest w jednym skrypcie w `index.html`:

- **Słówka:** tablica `CATS`, wpis `['angielskie','polskie','obrazek','wymowa']`. Obrazek musi być unikalny w całej aplikacji.
- **Zdania:** tablica `SENTS`, wpis `{ w:['The','dog','is','big'], text:'The dog is big.', pl:'Pies jest duży.', pic:'🐶' }`.
- **Rozmowy:** tablica `SCENES`. **Wyspy na mapie:** tablica `LEVELS`.

## Licencja

MIT. Szczegóły w pliku `LICENSE`. Obrazki to emoji systemowe, więc wyglądają inaczej na różnych urządzeniach.
