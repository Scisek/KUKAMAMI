# kukamami

Zestaw gier przeglądarkowych w czystym HTML/CSS/JS — bez serwera, bez konta,
bez zewnętrznych bibliotek. Każda gra to jeden samodzielny plik.

## Gry

| Plik | Gra | Opis |
|---|---|---|
| `index.html` | **Menu** | Ekran startowy z wyborem gry i rekordami |
| `mahjong.html` | **Mahjong** | Pasjans mahjongowy: 13 układów, kampania 26 poziomów, wyzwanie dnia, losowy układ spośród zapisanych, 4 trudności, monety i osiągnięcia |
| `kulki.html` | **Kulki** | Lines 98 na planszy 9×9: linie 5+ znikają, podgląd kolejnych kulek, cofanie ruchu |
| `pasjans.html` | **Pasjans** | Klondike: dobieranie po 1 lub po 3, cofanie, podpowiedź, autodokończenie |
| `sudoku.html` | **Sudoku** | Generator plansz z jednoznacznym rozwiązaniem, 4 poziomy, notatki, podpowiedzi |
| `gra-2048.html` | **2048** | Łączenie płytek; strzałki/WASD i gesty przesunięcia na telefonie |

Wszystkie gry działają dotykiem na telefonie i zapisują rekordy oraz
rozpoczęte partie w `localStorage` przeglądarki.

## Wrzucenie na GitHub Pages

### Sposób 1: przez stronę GitHuba (bez gita)

1. Utwórz nowe repozytorium na https://github.com/new
   (np. `kukamami`, publiczne, bez README).
2. W repozytorium kliknij **uploading an existing file** (albo
   **Add file → Upload files**) i przeciągnij **zawartość** tego katalogu:
   `index.html`, `mahjong.html`, `kulki.html`, `pasjans.html`, `sudoku.html`,
   `gra-2048.html`, `README.md` i `.nojekyll`.
   Ważne: pliki mają leżeć w głównym katalogu repozytorium, nie w podfolderze.
   Jeśli przeglądarka nie pokazuje `.nojekyll` (plik ukryty), włącz pokazywanie
   plików ukrytych albo utwórz go w repozytorium ręcznie: **Add file → Create
   new file**, nazwa `.nojekyll`, pusta treść.
3. Zatwierdź (**Commit changes**).
4. Wejdź w **Settings → Pages**. W sekcji **Build and deployment** wybierz
   **Deploy from a branch**, gałąź `main`, folder `/ (root)` i kliknij **Save**.
5. Po chwili (zwykle do minuty) strona będzie pod adresem
   `https://<twoja-nazwa>.github.io/<repozytorium>/`.

### Sposób 2: przez git

```bash
git clone https://github.com/<twoja-nazwa>/<repozytorium>.git
cd <repozytorium>
# skopiuj tu zawartość tego katalogu (index.html itd.)
git add .
git commit -m "kukamami"
git push
```

Potem włącz Pages tak jak w kroku 4 powyżej. Aktualizacje: podmieniasz pliki
i robisz kolejny commit + push; Pages odświeży się samo.

## Dodawanie kolejnej gry

kukamami jest przygotowana na rozbudowę:

1. Dodaj plik nowej gry do tego katalogu, np. `waz.html`
   (samodzielny HTML, bez zewnętrznych zależności; na górze link
   `← kukamami` do `index.html`).
2. W `index.html` dopisz jeden wpis do listy `GRY` na początku skryptu:

```js
{nazwa:"Wąż", plik:"waz.html", ikona:"🐍",
 opis:"Krótki opis gry.",
 rekord:function(){ const r=liczba("gry-waz-rekord");
   return r?"🏆 Rekord: "+r+" pkt":""; }},
```

3. Jeśli gra zapisuje rekord, użyj klucza `localStorage` z prefiksem `gry-`,
   np. `gry-waz-rekord`, żeby nie kolidował z innymi grami.

Karta w menu pojawi się automatycznie.

## Uwagi

- **Postęp jest lokalny**: rekordy i rozpoczęte partie zapisują się
  w przeglądarce konkretnego urządzenia. Na innym telefonie/komputerze
  albo po wyczyszczeniu danych przeglądarki gry zaczną od zera.
  Nie ma kont ani wspólnych rankingów — GitHub Pages to hosting statyczny.
- Gry działają też lokalnie: wystarczy otworzyć `index.html` w przeglądarce
  albo uruchomić `python3 -m http.server` w tym katalogu.
- Plik `.nojekyll` wyłącza przetwarzanie Jekyll na GitHub Pages,
  dzięki czemu pliki serwowane są dokładnie tak, jak leżą w repozytorium.
