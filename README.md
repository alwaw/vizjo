# vizjo: strona internetowa (wersja 3: księga znaku i poradnik)

Statyczna strona (HTML, CSS, JS) do publikacji na GitHub Pages. Nie wymaga instalacji ani budowania. Treści pochodzą z makiety Karoliny z 8.12.2026 („vizjo — co wdrażamy w makiecie”).

Strona ma zostać upubliczniona w nowym roku. Do tego czasu na podglądzie widać **notatki dla wykonawcy** (żółte ramki) i **miejsca do uzupełnienia** (przerywana ramka).

## Struktura

```
index.html                  strona główna: hero, misja, „W czym możemy pomóc?”, 12 usług w 4 kategoriach,
                            modele rozliczeń, jak pracujemy, realizacje, O nas (skrót), FAQ (skrót), kontakt
uslugi.html                 przegląd usług
uslugi/*.html               12 podstron usług (w tym nowe: fotografia, szkolenia-konsultacje)
cennik.html                 pakiety social media (1500 / 1800 / 2400 zł netto), pozostałe usługi, modele rozliczeń
o-nas.html                  O mnie + wykształcenie, Zespół, Sprzęt (#sprzet)
faq.html                    pytania w 5 grupach
kontakt.html                dane kontaktowe i formularz (Formspree)
projekt-ue.html             opis projektu z Funduszy Europejskich (uzupełniony)
polityka-prywatnosci.html   projekt polityki prywatności (do weryfikacji)
404.html                    strona błędu
poradnik.html               lista tekstów poradnika
poradnik/                   wpisy poradnika (na razie jeden, z przykładowym tekstem)
_szablony/                  UKRYTE szablony, niepodlinkowane, z noindex (zob. niżej)
css/style.css               wszystkie style + czcionki
js/main.js                  menu mobilne
fonts/                      Abril Fatface i Marcellus z księgi znaku, hostowane lokalnie (bez Google Fonts, zgodnie z RODO)
img/                        6 zdjęć (dwa „braz-*” już przekolorowane na bordo), logo vizjo w 4 wariantach (SVG), pasek logotypów UE, favicon z sygnetu
sitemap.xml, robots.txt     dla wyszukiwarek (bez _szablony)
.nojekyll                   wyłącza Jekyll na GitHub Pages (potrzebne m.in. dla folderu _szablony)
```

## Publikacja

1. Na GitHubie utwórz repozytorium **`vizjo`**.
2. Wgraj **zawartość** tego folderu (nie sam folder) do katalogu głównego repozytorium. Plik `.nojekyll` jest ukryty. Jeśli go nie widać, utwórz go ręcznie: *Add file → Create new file*, nazwa `.nojekyll`, pusta treść.
3. *Settings → Pages → Build and deployment*: *Deploy from a branch*, gałąź `main`, folder `/ (root)`.
4. Strona będzie pod adresem `https://TWOJ-LOGIN.github.io/vizjo/`.

Po publikacji podmień tymczasowy adres `https://TWOJ-LOGIN.github.io/vizjo/` we wszystkich plikach (*Replace in Files*). Przy innej nazwie repozytorium albo własnej domenie zmień też ścieżki `/vizjo/` w `404.html` (przy własnej domenie na `/`).

**Własna domena:** *Settings → Pages → Custom domain*, ustaw DNS u rejestratora według instrukcji GitHuba i zaznacz *Enforce HTTPS*.

---

## Informacje dla wykonawcy

### Zasady od Karoliny

- Struktura z podstronami zostaje. Plik `vizjo-makieta.html` był źródłem **treści**, nie układu. W razie rozbieżności między plikiem a dokumentem decyduje plik.
- Wszystko z makiety ma się znaleźć na stronie. **Nie wybieramy i nie skracamy.**
- Strona trafia do instytucji, która rozlicza dofinansowanie, więc **nie podajemy liczb ani wyników**, których nie możemy potwierdzić. Nie ma też opinii klientów ani wymyślonych historii.

### Pasek logotypów UE (obowiązkowy)

Musi być na samej górze każdej podstrony, nad treścią, widoczny bez przewijania, **tylko w wersji pełnokolorowej** (`img/strip.png`). Kliknięcie prowadzi do opisu projektu. Logo vizjo nie może być większe od flagi UE. Nie przesuwaj go niżej i nie zmieniaj na wersję jednobarwną.

### Księga znaku (wdrożona w wersji 3)

- **Kolory:** bordo `#590016`, krem `#faf9f6` (tło), grafit `#232626` (tekst, stopka, menu mobilne). Zmienne są w `:root` na górze `css/style.css`.
- **Kroje:** Abril Fatface tylko w krótkich nagłówkach, hasłach i cenach (klasa `.sf`); Marcellus we wszystkich tekstach i cytatach (klasa `.qt`). Oba mają jedną grubość, więc bez pogrubień; wyróżniamy kolorem bordo.
- **Logo:** w `img/`: `logo.svg` (nagłówek), `logo-negatyw.svg` (grafitowe tło: menu mobilne, stopka), `logo-mono.svg` (zapas), `sygnet.svg` (samo oko; z niego favicon). Bez zmiany kolorów, proporcji i cieni.
- **Logo a flaga UE:** wysokość logo jest ograniczona w CSS (`.logo img`) do wysokości flagi UE w pasku. Pełne logo jest jednak szersze od flagi. Jeśli opiekun projektu uzna, że liczy się też szerokość, w nagłówku podmień `logo.svg` na `sygnet.svg`. **Do potwierdzenia z opiekunem projektu.**

### Poradnik (wdrożony w wersji 3, układ „spokojna lektura”)

- Gdzie jest podlinkowany: menu (między Cennikiem a O nas), sekcja na stronie głównej po FAQ, stopka (kolumna „Informacje”), a na stronie usługi powiązanej z wpisem linijka „Z poradnika: …”.
- `poradnik.html`: lista 5 tytułów. Gotowy wpis jest linkiem; pozostałe mają ramkę „tekst w przygotowaniu”.
- `poradnik/dzien-zdjeciowy.html`: wpis z **przykładowym tekstem** (do podmiany na tekst Karoliny). Układ: tytuł, lead, zdjęcie, spis treści z boku, śródtytuły, ramka z listą, cytat, bordowa ramka z usługą na końcu, „Czytaj dalej”.
- **Bez dat publikacji, bez „najnowszych”, bez zapisu na newsletter.**
- **Nowy wpis:** skopiuj `poradnik/dzien-zdjeciowy.html` pod nową nazwą, podmień tytuł, lead, zdjęcie, spis treści i treść (każdy śródtytuł ma `id="s1"`, `s2`… do spisu treści), w ramce na końcu ustaw usługę. Potem w `poradnik.html` zamień kartę z ramką „tekst w przygotowaniu” na link i dopisz adres do `sitemap.xml`.
- Jeśli teksty nie będą gotowe na start strony: usuń link „Poradnik” z menu (nagłówek i menu mobilne na każdej stronie), sekcję `id="poradnik"` ze strony głównej i link w stopce.

### Do zrobienia przed startem

| Co | Gdzie | Status |
|---|---|---|
| Linki do realizacji Wysmashmy to i Kobieta w zmianie | `index.html`, sekcja `#realizacje`; zamień `<article class="card rtile">` na `<a class="card rtile" href="…">` i usuń „link wkrótce” | czekamy na Karolinę |
| Miniatury realizacji | `index.html`: w `.rthumb` zamiast napisu wstaw `<img src="img/…" alt="…">` | czekamy |
| Galeria vizjo („Zobacz zdjęcia”) | skopiuj `_szablony/realizacja.html`, np. jako `realizacje/vizjo.html`; kafelek vizjo prowadzi teraz tymczasowo na Instagram | czekamy na zdjęcia |
| Ceny „od” dla usług z adnotacją „wycena po rozmowie” | `cennik.html`, karty usług, podstrony usług | Karolina ustali później |
| Identyfikator Formspree | `kontakt.html`: zamień `TWOJ_ID_FORMSPREE` | do zrobienia |
| Regulamin | stopka (teraz bez linku) | do decyzji |
| Polityka prywatności | `polityka-prywatnosci.html`: projekt do weryfikacji, uzupełnij pola w ramkach | do weryfikacji |
| Rezultaty projektu UE | `projekt-ue.html`: zaktualizuj pod koniec projektu | później |

### Realizacje

Sekcja na stronie głównej ma dobrze wyglądać przy 1, 2, 3 i 6 kafelkach. Układ już to obsługuje: kafelki są wyśrodkowane i zawijają się do kolejnego wiersza. Każdy kafelek ma swój typ odnośnika i podpis:

| Podpis | Dokąd prowadzi |
|---|---|
| Zobacz profil | do konkretnego posta albo rolki na Instagramie |
| Zobacz stronę | do gotowej strony klienta, którą zrobiłyśmy |
| Zobacz zdjęcia | do naszej podstrony z galerią (identyfikacja, druk, gadżety) |

Kafelek klienta publikujemy dopiero po jego **pisemnej zgodzie**.

### Ukryte podstrony (`_szablony/`)

Portfolio na razie ukrywamy: nie ma go w menu, stopce ani w `sitemap.xml`, ma `noindex`. Bez podstron „w budowie”.

- `_szablony/portfolio.html`: pełna lista realizacji (podgląd przy 6 kafelkach)
- `_szablony/realizacja.html`: szablon podstrony realizacji (tytuł, opis, galeria)

Gdy będą treści, przenieś plik do katalogu głównego (np. `portfolio.html`), popraw ścieżki `../` na właściwe, usuń `noindex`, dodaj link w menu i stopce, dopisz adres do `sitemap.xml`.

### Ceny i zasady (wpisane)

- Pakiety social media: Start 1500, Standard 1800, Premium 2400 zł netto/miesiąc. To ceny od stycznia 2027, pokazujemy je od razu. Dzień nagraniowy z montażem: 1000 zł netto.
- Gadżety: wycena indywidualna. Pozostałe usługi, w tym Fotografia i Szkolenia: wycena po rozmowie.
- Wszystkie ceny netto + 23% VAT, faktura VAT 23%.
- 30% zaliczki przy projektach, 1 runda poprawek, 1 miesiąc wypowiedzenia, minimum 3 miesiące przy social mediach, pakiet godzin od 40 h ważny 2 miesiące, start w ciągu 48 godzin, działamy na Śląsku.

### Jak wyłączyć ramki przed startem

W `css/style.css` na samym dole:

1. **Notatki dla wykonawcy:** odkomentuj `.dev{display:none!important}` albo usuń elementy `<aside class="dev">` z plików.
2. **Ramki „do uzupełnienia”:** gdy wszystko będzie gotowe, zamień regułę `.todo{…}` na pustą `.todo{}`.

### Edycja

Menu i stopka powtarzają się w każdym pliku, więc zmiany w nich wprowadzaj w całym projekcie (*Replace in Files*). Strona jest responsywna: poniżej 1100 px menu zwija się do przycisku „Menu”, a poniżej 760 px pojawia się dolny pasek „Zadzwoń / Umów rozmowę”. Zdjęcia: JPG, do ok. 1200 px szerokości, te same nazwy plików.
