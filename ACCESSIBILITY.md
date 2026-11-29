# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse 13.6.0 (Accessibility) | 100/100 | 100/100 |
| WAVE 3.3.4.0 | 0 Errors, 0 Contrast Errors, 0 Alerts | 0 Errors, 0 Contrast Errors, 0 Alerts |
| W3C Nu HTML Checker | 0 chyb a varování | 0 chyb a varování |
| Test klávesnicí v Edge | Tab a přeskočení fungovaly. Odkazy na sekce ponechaly fokus na body a zobrazený odkaz pro přeskočení překryl část nadpisu. | Tab, Shift+Tab a Enter fungují. Fokus je vidět a aktivace přesune fokus na cíl. Odkaz pro přeskočení se zobrazí nad nadpisem. |

V Edge prošlo také přiblížení na 200 % a 400 % a zkouška rozestupů textu při šířce 320 CSS px. Strom přístupnosti Edge obsahuje hlavní nadpis, text úvodu, pojmenovanou tabulku i záhlaví řádků a sloupců. Samostatný poslech úvodu a tabulky v systémové čtečce zůstal nedokončený.

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Klikací plochy navigačních a kontaktního odkazu měly jen 17 CSS px na výšku. Po úpravě mají nejméně 24 CSS px. | Měření rozměrů v Edge | `6f1d125` | 2.5.8 |
| Po aktivaci odkazu O mně byl aktivním prvkem body místo cílové sekce. Interní odkazy nyní předávají fokus na cílové sekce. | Aktivace klávesou Enter a kontrola aktivního prvku | `92cd699` | 2.4.3 |
| Zobrazený odkaz pro přeskočení překrýval část textu hlavního nadpisu. Po přesunu do toku stránky je naměřený překryv nulový. | První Tab a měření překryvu v Edge | `0d558a8` | 1.4.13 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| Šířka okna | Při šířkách 320, 700, 1024 a 1440 CSS px se navigace přeskupí a projekty přejdou z jednoho sloupce do dvou a tří bez vodorovného posuvu. | Ano |
| prefers-color-scheme: dark | Stránka použije tmavé pozadí, světlý text a tmavé schéma ovládacích prvků prohlížeče. | Ano |
| prefers-contrast: more | Karty mají silnější okraje a barvy jsou kontrastnější. | Ano |
| prefers-reduced-motion: reduce | Animace karet a přechod odkazů se vypnou a posouvání je okamžité. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí a rozostření se vypne. | Ano |
| forced-colors: active | Okraje karet a obrys fokusu používají systémovou barvu textu. | Ano |
| Tmavý režim a vyšší kontrast | Stránka současně použije černé pozadí, bílý text a silnější okraje. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

[Specifikace WCAG 2.2](https://www.w3.org/TR/WCAG22/)

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Tři tematické obrázky mají výstižný alt. Dekorativní zátiší má prázdný alt. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka nemá zvukové ani obrazové záznamy. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka nemá předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka nemá předtočená synchronizovaná média. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka nemá živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka nemá předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Nadpisy, seznam navigace, hlavní obsah a tabulka jsou v sémantickém HTML. Tabulka má popisek a záhlaví s atributem scope. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá čtení od úvodu ke kontaktu a pořadí projektů zůstává stejné i v mřížce. |
| 1.3.3 | Sensory Characteristics | A | Nevztahuje se | Stránka neobsahuje instrukce založené na tvaru, poloze, barvě nebo zvuku. |
| 1.3.4 | Orientation | AA | Splněno | Rozložení reaguje na šířku a stránka orientaci zařízení nijak nezamyká. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka nemá formulář se vstupem osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené a fokus má viditelný obrys. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text a odkazy mají ve světlé i tmavé paletě kontrast nad 4,5 : 1 i vůči nejméně příznivé barvě přechodu. |
| 1.4.4 | Resize Text | AA | Splněno | Při přiblížení na 200 % se text zalamuje a obsah i odkazy zůstávají dostupné. |
| 1.4.5 | Images of Text | AA | Splněno | Text stránky je v HTML. Obsah ani pokyny nejsou sdělovány textem v obrázku. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 CSS px i při zkoušce 400% přiblížení se stránka vejde bez vodorovného posuvu. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje tabulky i obrys fokusu překračují kontrast 3 : 1 v obou barevných schématech. |
| 1.4.12 | Text Spacing | AA | Splněno | Při řádkování 1,5, odstavcích 2 em, rozteči písmen 0,12 em a slov 0,16 em se obsah vejde i při 320 CSS px. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Odkaz pro přeskočení se po zaostření zobrazí před nadpisem a nic nepřekryje. Hover pouze mění podtržení. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Odkazy lze projít klávesou Tab a aktivovat Enterem. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Tab a Shift+Tab umožní odejít z každého prvku. Stránka nemá modální dialogy. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá vlastní jednopísmenné zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Úvodní pohyb karet trvá 200 ms a proběhne jednou. Stránka nemá automaticky aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka nebliká. Karty se při načtení jen krátce posunou. |
| 2.4.1 | Bypass Blocks | A | Splněno | První Tab zobrazí odkaz Přejít na obsah. Enter přesune fokus do hlavního obsahu. |
| 2.4.2 | Page Titled | A | Splněno | Titulek Štěpán Jakubec – osobní stránka popisuje stránku. |
| 2.4.3 | Focus Order | A | Splněno | Tab prochází od přeskočení přes navigaci ke kontaktu. Aktivace interního odkazu zaostří zvolenou sekci. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů pojmenovávají cílové sekce a odkaz na GitHub pojmenovává cíl. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má jedinou stránku. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy O mně, Projekty, Dovednosti a Kontakt popisují obsah sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | Každý ověřený odkaz při ovládání klávesnicí zobrazí obrys fokusu. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá překrývající pevnou hlavičku ani lištu. Odkaz pro přeskočení se zobrazuje v toku stránky. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková gesta ani kreslení trajektorie. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Nativní odkazy používají běžnou aktivaci při uvolnění tlačítka a stránka nezachytává stisk. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné názvy odkazů používají jejich viditelný text. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyžaduje pohyb zařízení ani jeho uživatele. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nemá přetahovatelné prvky. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci i kontaktu mají nejméně 24 × 24 CSS px. Odkaz pro přeskočení má výšku přes 24 CSS px díky řádku a odsazení. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek používá lang=cs. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Souvislý text je český. HTML, CSS a GitHub jsou technické zkratky a vlastní název. |
| 3.2.1 | On Focus | A | Splněno | Samotný fokus nemění stránku ani neotevírá nové okno. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá vstupní ovládací prvky. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jedinou stránku. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web má jedinou stránku. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Na webu s jedinou stránkou se pomoc neopakuje mezi stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nepřijímá uživatelský vstup. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nepřijímá uživatelský vstup. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nemá formulář ani vstupní chyby. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neumožňuje právní či finanční operaci, odeslání testu ani změnu uložených dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nemá vícekrokový proces ani opakovaný vstup údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlášení. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní odkazy mají roli odkazu a název z textu. Prohlížeč předává nadpisy, oblasti a záhlaví tabulky. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nevytváří stavová hlášení. |
