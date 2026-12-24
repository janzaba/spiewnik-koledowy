# Śpiewnik kolędowy

Śpiewnik polskich kolęd z akordami na gitarę, przygotowany dla harcerzy z Duszpasterstwa ZHR w Opolu. Zawiera części stałe mszy śpiewane na melodie kolęd oraz ponad 20 kolęd i pastorałek.

Śpiewnik jest napisany w LaTeX-u z pakietem [`songs`](https://songs.sourceforge.net/). Gotowy plik do druku to **[`spiewnik.pdf`](spiewnik.pdf)**: format A4, dwie kolumny, akordy nad tekstem.

## Jak używać

- **Chcesz tylko zaśpiewać albo wydrukować:** pobierz [`spiewnik.pdf`](spiewnik.pdf).
- **Chcesz coś zmienić lub dodać kolędę:** edytuj pliki `.tex` (opis niżej) i skompiluj śpiewnik ponownie.

## Struktura repozytorium

| Plik / katalog | Zawartość |
|---|---|
| `spiewnik.tex` | Plik główny: ustawienia strony, pakiety, kolejność części |
| `title.tex` | Strona tytułowa |
| `czesci_stale.tex` | Części stałe mszy (Panie zmiłuj się, Święty, Baranku Boży) |
| `koledy.tex` | Wszystkie kolędy, w kolejności, w jakiej są w śpiewniku |
| `files/` | Grafiki (lilijka na stronę tytułową) |
| `songidx/` | Narzędzie do generowania spisu treści (z pakietu `songs`) |
| `spiewnik.pdf` | Skompilowany śpiewnik |

## Jak skompilować

Potrzebna jest dystrybucja LaTeX-a z pakietami `songs`, `polski` i `babel`. Na macOS najprościej zainstalować [MacTeX](https://www.tug.org/mactex/), na Linuksie TeX Live, a na Windowsie MiKTeX.

```sh
pdflatex spiewnik.tex
pdflatex spiewnik.tex   # drugi raz, żeby uzupełnić odnośniki
```

Wynik trafia do `spiewnik.pdf`. Pliki pomocnicze (`.aux`, `.log`, `.out` itd.) są ignorowane przez gita.

### Spis treści (opcjonalnie)

Spis treści jest obecnie wyłączony: polecenie `\showindex` w `spiewnik.tex` jest zakomentowane. Żeby go włączyć:

```sh
cd songidx && make && cd ..          # jednorazowo: zbudowanie narzędzia
pdflatex spiewnik.tex
./songidx/songidx cbtitle.sxd cbtitle.sbx
pdflatex spiewnik.tex
```

## Jak dodać kolędę

Każda kolęda w `koledy.tex` wygląda tak:

```latex
\beginsong{Tytuł kolędy}
\beginverse
	\[D]Pierwsza linijka \[A7]z akordami
	\[D]nad właściwymi \[G]sylabami.
\endverse
\chordsoff            % kolejne zwrotki już bez akordów
\beginverse
	Druga zwrotka...
\endverse
\beginchorus
	Refren...
\endchorus
\endsong
```

Zasady:
- Akord `\[X]` stawiamy **bezpośrednio przed sylabą**, na którą przypada, także w środku wyrazu, np. `nie\[B]bieskiej`.
- Stosujemy notację polską: małe litery oznaczają akordy molowe (`a`, `e7`, `fis`), `h` to H-dur, a `B` to B-dur (czyli B♭).
- Akordy wpisujemy tylko w pierwszej zwrotce, a resztę wyłączamy przez `\chordsoff`.
- Dodatkowe opcje: kapodaster `\capo{II}`, diagram chwytu `\gtab{g/D}{XX0333}` w bloku `\ifchorded ... \fi`, powtórzenie `\lrep ... \rrep`.

**Kolejność kolęd ma znaczenie dla układu stron.** Pakiet `songs` nie dzieli krótkiej kolędy między kolumny, a dłuższa niż kolumna zawsze zaczyna się od nowej strony. Obecna kolejność jest dobrana tak, żeby śpiewnik zajął jak najmniej stron (teraz 11). Po dodaniu kolędy obejrzyj PDF i w razie potrzeby przestaw kolejność, żeby nie zostawały puste kolumny.

## Praca z repozytorium

```sh
git clone git@github.com:janzaba/spiewnik-koledowy.git
cd spiewnik-koledowy

# ... zmiany w plikach .tex ...
pdflatex spiewnik.tex && pdflatex spiewnik.tex

git add koledy.tex spiewnik.pdf
git commit -m "Dodaj kolędę …"
git push
```

Skompilowany `spiewnik.pdf` commitujemy razem ze zmianami w źródłach, żeby w repo zawsze była aktualna wersja do pobrania.

## Licencja

Ten śpiewnik (wybór i układ kolęd, opracowanie akordów, skład w LaTeX-u) jest udostępniony na licencji **[Creative Commons Uznanie autorstwa – Użycie niekomercyjne – Na tych samych warunkach 4.0 (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pl)**. Pełny tekst jest w pliku [`LICENSE`](LICENSE).

W skrócie:
- ✅ **Wolno** za darmo kopiować, drukować, śpiewać i przerabiać śpiewnik na własny użytek, w drużynie, na mszy czy obozie.
- ✅ **Wolno** udostępniać go dalej i tworzyć własne wersje, jeśli podasz autora i udostępnisz je na tej samej licencji.
- ❌ **Nie wolno** wykorzystywać go komercyjnie, np. sprzedawać śpiewnika ani jego przeróbek.

Wyłączenia, których licencja nie obejmuje:
- Teksty i melodie kolęd tradycyjnych są w domenie publicznej i każdy może z nich korzystać bez ograniczeń. Licencja dotyczy tylko tego opracowania.
- Katalog `songidx/` to narzędzie autorstwa Kevina W. Hamlena, rozpowszechniane na licencji GNU GPL (wersja 2 lub nowsza).
- Lilijka na stronie tytułowej jest znakiem Związku Harcerstwa Rzeczypospolitej i nie jest objęta tą licencją.

© Jan Żaba
