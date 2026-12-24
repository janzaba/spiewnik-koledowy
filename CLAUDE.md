# Śpiewnik kolędowy

Śpiewnik kolęd z akordami w LaTeX (pakiet `songs`, opcja `chorded`, 2 kolumny).

## Struktura
- `spiewnik.tex` — plik główny (preambuła, układ strony, indeks tytułów `titleidx` → `cbtitle`).
- `title.tex` — strona tytułowa (używa `files/lilijka.jpg`).
- `czesci_stale.tex` — części stałe mszy (Panie zmiłuj się, Święty, Baranku Boży) na melodie kolęd.
- `koledy.tex` — wszystkie kolędy.
- `songidx/` — źródła narzędzia `songidx` (z pakietu songs) do generowania indeksu.
- `spiewnik.pdf` — aktualny wynik kompilacji (commitowany).

## Format piosenki
```latex
\beginsong{Tytuł}[sr={na melodię \textbf{...}}]
\beginverse
	\[G]Tekst z \[D]akordami
\endverse
\beginchorus ... \endchorus
\endsong
```
Akordy w notacji polskiej: małe litery = moll (`a`, `e7`, `fis`), `h` zamiast B.
`\chordsoff` wyłącza akordy dla kolejnych zwrotek.

## Kompilacja
```sh
pdflatex spiewnik.tex
# indeks (obecnie wyłączony w spiewnik.tex — \showindex zakomentowany):
cd songidx && make && ./songidx ../cbtitle.sxd ../cbtitle.sbx && cd ..
pdflatex spiewnik.tex
```
Pliki pomocnicze LaTeX i indeksy są w `.gitignore`.

## Układ stron
Pakiet `songs` nie dzieli kolędy krótszej niż kolumna, a dłuższa zawsze zaczyna nową stronę. Kolejność w `koledy.tex` jest dobrana pod minimalną liczbę stron (11); po zmianach sprawdzić PDF pod kątem pustych kolumn. Odstępy zmniejszone przez `\versesep` i `\baselineadj` w `spiewnik.tex`.

## Licencja
CC BY-NC-SA 4.0 (`LICENSE`), z wyłączeniami opisanymi w `README.md`: teksty tradycyjne są w domenie publicznej, `songidx/` jest na GPL, lilijka to znak ZHR. Nie dodawać pełnych tekstów utworów chronionych prawem autorskim.
