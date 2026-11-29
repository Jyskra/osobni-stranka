# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility, Snapshot) | 19/19 kontrol prošlo | 20/20 kontrol prošlo |
| WAVE | 0 chyb, 0 chyb kontrastu | 0 chyb, 0 chyb kontrastu |
| Test klávesnicí | Tab zvýraznil „Přejít na obsah“, Enter přeskočil navigaci a další Tab zvýraznil e-mail. | Tab zvýraznil „Přejít na obsah“, Enter přeskočil navigaci a další Tab zvýraznil e-mail. |

Nu Html Checker při kontrole aktuálního `index.html` našel 0 chyb a 0 upozornění.

V NVDA jsem ověřil čtení úvodu a pohyb po tabulce dovedností. Čtečka přečetla hodnoty i jejich záhlaví.

Při šířce 320 CSS px se stránka vešla bez vodorovného posouvání. Při zoomu 200 % a 400 % nic nezmizelo ani se nepřekrývalo. Po zvětšení rozestupů zůstal text čitelný.

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Snímek herní mapy byl v alt textu označený jako lobby. | Porovnání obrázku s atributem `alt` v HTML. | `3d909c6` | 1.1.1 |
| Cíl odkazu „Přejít na obsah“ nebyl přímo zaostřitelný. | Kontrola cílového prvku `main` v HTML. Přidal jsem `tabindex="-1"`. | `2fa759e` | 2.4.1 |
| Alt text fotky fitka uváděl jen název pobočky. | Porovnání fotky a jejího popisu v HTML. | `a59d006` | 1.1.1 |

## Test media rules

| Nastavení | Co se změnilo | V pořádku |
| --- | --- | --- |
| Šířka 320 CSS px | Menu, tabulka a e-mail se vešly bez vodorovného posouvání. | Ano |
| `prefers-color-scheme: dark` | Pozadí a karty ztmavly, text a odkazy zesvětlily. | Ano |
| `prefers-contrast: more` | Zmizel přechod na pozadí, karty dostaly výrazný okraj a odkazy zůstaly podtržené. | Ano |
| `prefers-reduced-motion: reduce` | Vypnula se animace karet, přechod u odkazů a plynulé rolování. | Ano |
| `prefers-reduced-transparency: reduce` | Karty dostaly neprůhledné pozadí a vypnulo se rozostření za nimi. | Ano |
| `forced-colors: active` | Text, odkazy, okraje karet a obrys zaostřeného odkazu používají systémové barvy. | Ano |
| Tmavý režim + vyšší kontrast | Pozadí je černé, text bílý, odkazy světle modré a obrys při zaostření žlutý. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

[Specifikace WCAG 2.2](https://www.w3.org/TR/WCAG22/)

### 1. Vnímatelnost

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč se nevztahuje |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny čtyři obrázky mají alternativní text podle svého obsahu. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje nahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje nahrané video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje nahrané video se zvukem. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje nahrané video se zvukem. |
| 1.3.1 | Info and Relationships | A | Splněno | Sekce mají nadpisy a tabulka používá `caption` a záhlaví `th` se `scope`. Záhlaví jsem ověřil v NVDA. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá pořadí čtení. Změna počtu sloupců pořadí karet nemění. |
| 1.3.3 | Sensory Characteristics | A | Nevztahuje se | Stránka nemá pokyny, které by odkazovaly jen na tvar, polohu nebo zvuk. |
| 1.3.4 | Orientation | AA | Splněno | Stránka nemá omezení orientace a rozložení se přizpůsobuje šířce okna. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka nemá vstupní pole pro osobní údaje. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené a fokus má obrys. Dají se poznat i podle tvaru, nejen podle barvy. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka sama nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Nejslabší spočítaný kontrast textu nebo odkazů v běžném světlém a tmavém režimu je přibližně 8,2 : 1. WAVE nenašel chybu kontrastu. |
| 1.4.4 | Resize Text | AA | Splněno | Při zoomu 200 % a 400 % zůstal text čitelný a obsah se nepřekrýval. |
| 1.4.5 | Images of Text | AA | Splněno | Nadpisy, popisky a údaje v tabulce jsou běžný HTML text. Obrázky slouží jako ilustrace. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 CSS px se stránka vešla bez vodorovného posouvání. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Obrys fokusu má v běžném světlém a tmavém režimu vůči přilehlému pozadí kontrast alespoň 3 : 1. |
| 1.4.12 | Text Spacing | AA | Splněno | Po zvětšení řádkování a mezer za odstavci, mezi slovy i písmeny zůstal text čitelný bez překryvů a ořezání. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Najetí myší ani zaostření nezobrazuje žádný další obsah. |

### 2. Ovladatelnost

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč se nevztahuje |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Na odkazy se dá přejít přes Tab a aktivovat je Enterem. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus lze z odkazu posunout dál přes Tab nebo zpět přes Shift + Tab. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednopísmenné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nedává uživateli časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Animace karet trvá 180 ms. Stránka nemá dlouhý automatický pohyb ani automaticky aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka nemá blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | První odkaz „Přejít na obsah“ přeskočí navigaci. Další Tab vybere e-mail v hlavním obsahu. |
| 2.4.2 | Page Titled | A | Splněno | Prvek `title` uvádí jméno a účel stránky. |
| 2.4.3 | Focus Order | A | Splněno | Fokus prochází odkazem na obsah, navigací a kontaktem v pořadí podle HTML. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů označují cílovou sekci nebo uvádějí e-mailovou adresu. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web se skládá z jedné stránky. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy jako „O mně“, „Dovednosti“ a „Kontakt“ popisují obsah jednotlivých sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | Vybraný odkaz má při ovládání klávesnicí viditelný obrys díky `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) | AA | Splněno | Stránka nemá plovoucí hlavičku ani překryv, který by mohl zakrýt zaostřený odkaz. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje složitá gesta ani použití více prstů. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Běžné HTML odkazy se aktivují při dokončení kliknutí. Stránka nemá vlastní akce na stisk tlačítka myši. |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název každého odkazu vychází z jeho viditelného textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Ovládání nevyužívá pohyb zařízení. |
| 2.5.7 | Dragging Movements | AA | Nevztahuje se | Žádná funkce nevyžaduje přetahování. |
| 2.5.8 | Target Size (Minimum) | AA | Splněno | Mezi položkami navigace je mezera 0,75 rem. Na úzké obrazovce jsou na samostatných řádcích. E-mail je odkaz uvnitř textu. |

### 3. Srozumitelnost

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč se nevztahuje |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Jazyk dokumentu je nastavený pomocí `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Souvislé pasáže jsou česky. Cizí výrazy jsou názvy her nebo odborné termíny. |
| 3.2.1 | On Focus | A | Splněno | Při zaostření se zobrazí obrys. Odkaz se aktivuje až po stisku Enteru nebo kliknutí. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje formuláře ani ovládací prvky pro zadávání hodnot. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jedinou stránku a jednu hlavní navigaci. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web nemá více stránek s opakovanými ovládacími prvky. |
| 3.2.6 | Consistent Help | A | Nevztahuje se | Web má jedinou stránku. Kontakt se neopakuje na více stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nezpracovává vstup uživatele ani chyby ve formulářích. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá pole, do kterých by uživatel zadával údaje. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neověřuje žádná zadaná data. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Na stránce nelze provést právní či finanční transakci ani měnit uložená data. |
| 3.3.7 | Redundant Entry | A | Nevztahuje se | Stránka nemá proces, ve kterém by uživatel opakovaně zadával údaje. |
| 3.3.8 | Accessible Authentication (Minimum) | AA | Nevztahuje se | Web nemá přihlašování. |

### 4. Robustnost

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč se nevztahuje |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Odkazy jsou nativní prvky `a` s `href` a textem. Prohlížeč předává jejich roli a název čtečce. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka negeneruje dynamické stavové zprávy. |