# Dayform 4.1 — Tava treniņu telpa

Latviska, instalējama tīmekļa lietotne (PWA). Nav nepieciešams Node.js, npm, API atslēgas, maksas pakalpojumi vai datubāze. Programmas dati ir `data.js`, saskarne un taimeri — `app.js`, dizains — `style.css`.

## Publicēšana GitHub Pages

1. Izveido GitHub repozitoriju, piemēram, `dayform`.
2. Atarhivē ZIP failu. Augšupielādē **visus tā satura failus tieši repozitorija saknē**, nevis jaunā mapē. Pārliecinies, ka `index.html`, `manifest.webmanifest`, `sw.js`, `style.css`, `data.js`, `app.js` un ikonas atrodas vienā līmenī. `.nojekyll` ir iekļauts; ja failu augšupielādē ar pārlūku, tā neesamība šim projektam netraucē.
3. GitHub repozitorijā atver **Settings → Pages → Build and deployment → Source: Deploy from a branch**. Izvēlies `main` un `/(root)`; saglabā.
4. Kad GitHub Pages pabeidz publicēšanu, sadaļā Pages parādās HTTPS saite, piemēram, `https://TAVS-LIETOTAJVARDS.github.io/dayform/`. Nosūti to lietotājai.
5. Android: atver saiti Chrome → izvēlne → Instalēt lietotni / Pievienot sākuma ekrānam. iPhone: atver saiti Safari → Kopīgot → Pievienot sākuma ekrānam (ja parādās opcija, ieslēdz atvēršanu kā tīmekļa lietotni). Pēc pirmās veiksmīgās ielādes lietotni var lietot arī bez interneta.

GitHub Pages ir statiska vietne: nav automātiskas mākoņa sinhronizācijas, servera trenera piekļuves vai fona push paziņojumu. Dati glabājas lokāli ierīcē, nevis publiskajā repozitorijā. Regulāri eksportē rezerves kopiju. Treneris var pielāgot plānu savā pārlūkā, eksportēt **tikai plānu**, un lietotāja to importē, saglabājot vēsturi. Nekad neaugšupielādē personīgos treniņu datu eksportus publiskā repozitorijā.

## Pārbaude datorā pirms publicēšanas

Atver termināli repozitorija mapē un (ja Python ir instalēts) palaid `python -m http.server 8080`, Windows arī `py -m http.server 8080`. Pārlūkā atver `http://localhost:8080/`. Tieša `index.html` atvēršana nav piemērota bezsaistes servisa darbinieka testēšanai.

## Lietošana

- Šodienas skats automātiski izvēlas ierīces vietējo nedēļas dienu. Kalendārā var izvēlēties citus datumus.
- Sadaļā Plāns iestati sešu nedēļu cikla sākumu. Sākot treniņu, tiek saglabāts konkrētās dienas plāns. Adaptācijas un atjaunošanās nedēļās darba piegājieni tiek samazināti, tāpat kā izvēloties nogurumu. Pārējās progresijas izmaiņas veic apzināti redaktorā. Mazs piegājienu skaits tiek noapaļots līdz veselam skaitlim.
- Katram vingrinājumam ir norādīts sākotnējais piegājienu/atkārtojumu vai noturēšanas diapazons, puses un atpūtas ilgums. Atver dienas treniņu, un katrai sērijai jau būs aizpildīts mērķis. Maini skaitli tieši rindā un spied ✓, kad sērija patiešām izpildīta; taimeris nav obligāts. Poga ▶ palaiž attiecīgās sērijas taimeri, un pabeidzot sēriju automātiski sākas atpūta, ja tā paredzēta. Poga + Sērija pievieno sēriju, − noņem pēdējo nepabeigto sēriju. Iestatījumos var mainīt arī atpūtas ilgumu. Ja plānā ir diapazons, taimeris pēc noklusējuma sākas ar mazāko vērtību. Abām pusēm vai virzieniem atpūta sākas tikai pēc pēdējās puses. Y–T–W ir trīs pozīcijas.
- Temps: skaitliskiem tempiem automātiski pārslēdzas fāzes; X ir eksplozīvas kustības signāls, un pāreju apstiprina lietotāja, nevis fiksēts X ilgums. Vingrinājumiem bez skaitliska tempa atkārtojumu apstiprina manuāli. 3-2-3 aktīvās mobilitātes temps: ieņem pozīciju, noturi, atgriezies. Bird dog: 2 sekunžu noturēšana. Plankiem pieejams gan atpakaļskaitīšanas taimeris, gan hronometrs.
- Trešdienas jogas secībā ir divi pilni apļi ar 60 s atpūtu starp tiem; starp pozām pēc vajadzības ir 10–15 s (taimeris pēc noklusējuma 10 s, var izlaist vai pagarināt). Karstā joga aizstāj, nevis papildina, parasto jogu. Sestdienas pliometrija nav obligāta un netiek automātiski atbloķēta. Svētdien var atzīmēt atjaunošanos arī bez vingrinājumiem.
- Progress ietver piegājienus, atkārtojumus, ilgumu, planku noturēšanas rekordus, koplaiku, līdzsvara laikus, svaru (ja lietots), grūtību, enerģiju, patiku un piezīmes par mobilitāti/lokanību/spēku.
- Vingrinājumu apraksti, muskuļi, aprīkojums un variantu ieteikumi papildina iesniegto treniņu plānu. Tie nav individuāla medicīniska konsultācija. Pagaidu kategoriju ikonas ir vizuāli apzīmējumi, nevis individuālas kustības ilustrācijas. Video saites ved uz ārēju demonstrāciju meklēšanu; konkrēti video nav pārbaudīti un nav iekļauti bezsaistes paketē.
- Iestatījumos: tumšais režīms, skaņa, atgādinājumi atvērtā lietotnē, datu un plāna eksports/imports. Taimeru skaņas, fona darbība un paziņojumi var atšķirties ierīcēs. Precīzai fāžu vadībai turi lietotni atvērtu un ekrānu aktīvu. Ja atver lietotni vēlāk, pārbaudi, vai reģistrētais piegājiens tiešām izpildīts.

## Ikonas

`icon-180.png` (iOS), `icon-192.png`, `icon-512.png`, `icon-maskable.png` (Android) un `icon-1024.png` (augstas izšķirtspējas ikona). Izmantots iepriekš izveidotais jogas pozas dizains.

## Atjaunināšana

Mainot failus nākotnē, maini `CACHE` versiju failā `sw.js`, lai pēc atjauninājuma ielādētos jaunie resursi. Nedzēs lietotnes vietnes datus, ja vēlies saglabāt vēsturi; pirms būtiskām izmaiņām eksportē datus.

## 4.2 — Kustību shēmas
- Visām 118 sākotnējām vingrinājumu definīcijām ir lokāli SVG zīmējumi; kustīgiem vingrinājumiem ir pārslēdzamas pozas un atskaņojama animācija, statiskiem — noturēšanas pozas ilustrācija. Vienādu kustību variācijām var būt kopīga ilustrācija. Shēmas nav precīzs 3D vai profesionāli pārbaudīts tehnikas video; animāciju ātrums nenosaka treniņa tempu. Ja nepieciešams, izmanto aprakstu un video meklēšanas saiti.
- Vingrinājuma ilustrācija atveras, pieskaroties sīktēlam vai informācijas pogai. Pielāgotiem vingrinājumiem paliek kategorijas ikona.
- `motion.js` ir iekļauts bezsaistes kešatmiņā. Esošā lokālā datu atslēga nav mainīta.
