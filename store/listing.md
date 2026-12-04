# Google Play – teksty i odpowiedzi do formularzy

Limity Google Play: nazwa 30 znaków, krótki opis 80 znaków, pełny opis 4000 znaków.

---

## 🇵🇱 Polski (pl-PL) – język domyślny

**Nazwa aplikacji** (30 znaków)
```
Tankvia: spalanie, koszty auta
```

**Krótki opis** (76 znaków; bez myślnika – Google ostrzegał przed półpauzą)
```
Tankowania, spalanie, ładowanie EV, serwisy i przypomnienia w jednym miejscu
```

**Pełny opis**
```
Tankvia to prosty i czytelny dziennik Twojego samochodu. Zapisuj tankowania, sprawdzaj realne spalanie, pilnuj terminów serwisów i miej pełną kontrolę nad kosztami auta – bez zakładania konta.

⛽ TANKOWANIA I SPALANIE
• Data, godzina, stacja, rodzaj paliwa, ilość, cena i koszt – wpisz dowolne dwie wartości, trzecia wyliczy się sama
• Dokładne spalanie metodą „do pełna” – po każdym tankowaniu i średnio
• Ile kilometrów przejechałeś od poprzedniego tankowania
• Stacje w pobliżu jednym przyciskiem (GPS)
• Zdjęcie dystrybutora lub paragonu: kwota, litry i cena (a z paragonu także data, stacja i paliwo) wpisują się same
• Zdjęcia paragonów i faktur – także w formacie HEIC

⚡ AUTA ELEKTRYCZNE I HYBRYDY PLUG-IN
• Ładowanie w domu, w pracy, AC i szybkie DC
• Zużycie energii w kWh/100 km, poziom baterii przed i po, moc ładowania
• Ile oszczędzasz w porównaniu z autem spalinowym

🔧 SERWIS I KOSZTY
• Serwisy, naprawy, opony, przeglądy, ubezpieczenie, podatki, leasing, parking, autostrady, myjnia i inne
• Pole „Ważne do” – np. koniec polisy OC – aplikacja sama doda przypomnienie

🔔 PRZYPOMNIENIA
• Terminy według daty lub przebiegu
• Powiadomienia 7 dni przed terminem i w dniu terminu

📈 TRENDY I RAPORTY
• Wykresy spalania, cen paliwa i miesięcznych wydatków
• Koszt na 1 km i na 100 km, porównanie cen na stacjach
• Gdzie tankować? – Twoje stacje od najtańszej, różnica na pełnym baku, historia cen i mapa
• Raport historii pojazdu do PDF – przyda się przy sprzedaży auta

👓 WYGODA
• Lupa: powiększenie całej aplikacji do 200%
• Wiele samochodów, wiele walut, jednostki km/L lub mile/galony
• Jasny i ciemny motyw – do wyboru lub automatycznie
• Kopia zapasowa i eksport do CSV (Excel)

🔒 PRYWATNOŚĆ
Samochody, wpisy i zdjęcia są zapisywane na Twoim telefonie. Nie musisz zakładać konta. Ceny paliwa z odczytanych paragonów i dystrybutorów udostępniasz anonimowo i tylko za zgodą. Mapy, trasy i wyszukiwanie stacji korzystają z usług internetowych – szczegóły w polityce prywatności.
```

---

## 🇬🇧 English (en-US / en-GB)

**App name** (21 chars)
```
Tankvia: car costs
```

**Short description** (79 chars)
```
Fill-ups, fuel economy, EV charging, service and reminders – all about your car
```

**Full description**
```
Tankvia is a simple, clear logbook for your car. Record fill-ups, see your real fuel economy, keep track of service dates and stay on top of every car cost – no account needed.

⛽ FILL-UPS AND FUEL ECONOMY
• Date, time, station, fuel grade, amount, price and cost – enter any two, the third is calculated
• Accurate full-to-full consumption – per fill-up and on average
• Distance driven since the previous fill-up
• Nearby stations with one tap (GPS)
• Photo of the pump or the receipt: amount, litres and price (plus date, station and fuel from a receipt) filled in for you
• Photos of receipts and invoices – including HEIC

⚡ ELECTRIC CARS AND PLUG-IN HYBRIDS
• Home, workplace, public AC and DC fast charging
• Energy use in kWh/100 km (or mi/kWh), battery level before and after, charging power
• How much you save compared with a combustion car

🔧 SERVICE AND COSTS
• Service, repairs, tyres, inspections, insurance, tax, lease, parking, tolls, car wash and more
• “Valid until” field – e.g. insurance expiry – adds a reminder automatically

🔔 REMINDERS
• Due by date or by odometer
• Notifications 7 days before and on the due date

📈 TRENDS AND REPORTS
• Charts of consumption, fuel prices and monthly spending
• Cost per km and per 100 km, fuel prices by station
• Where to fill up? – your stations from the cheapest, the difference on a full tank, price history and a map
• Vehicle history report as PDF – handy when selling your car

👓 COMFORT
• Magnifier: enlarge the whole app up to 200%
• Multiple cars, 20 currencies, km/L or miles/gallons
• Light and dark theme – your choice or automatic
• Backup and CSV export (Excel)

🔒 PRIVACY
Your cars, entries and photos are stored on your phone. No account needed. Fuel prices from scanned receipts and pumps are shared anonymously and only if you agree. Maps, routes and station search use online services – see the privacy policy.
```

---

## Pliki do wgrania (folder `store/`)

| Pole w konsoli | Plik |
|---|---|
| Ikona aplikacji (512×512) | `store/icon-512.png` |
| Grafika (1024×500) | `store/feature-graphic-pl.png` / `store/feature-graphic-en.png` |
| Zrzuty ekranu telefonu (2–8 szt.) | `store/screenshots/pl/*.png` / `store/screenshots/en/*.png` |
| Pakiet aplikacji (AAB) | `dist/Tankvia-<wersja>.aab` |
| Polityka prywatności (URL) | `https://hofi9014.github.io/refuelling/privacy.html` |

---

## Podpowiedzi do formularzy w konsoli

**Kategoria:** Auto i pojazdy (Auto & Vehicles). **Tagi:** np. „Spalanie”, „Koszty samochodu”.

**Reklamy:** Nie – dopóki w aplikacji nie ma reklam. Zmień na „Tak” razem z pierwszą wersją, która je zawiera.

**Dostęp do aplikacji:** Wszystkie funkcje są dostępne bez logowania.

**Grupa docelowa:** 18+ (aplikacja dla kierowców). Nie jest skierowana do dzieci.

**Klasyfikacja treści (kwestionariusz IARC):** kategoria „Narzędzia / Użyteczność”. Na wszystkie pytania o przemoc, seks, wulgaryzmy, hazard, substancje itp. – „Nie”. Użytkownicy nie rozmawiają ze sobą i nie pokazują innym swojej lokalizacji. Mogą jednak anonimowo udostępniać ceny paliw z nazwą i położeniem stacji, więc na pytanie o udostępnianie treści użytkowników odpowiedz zgodnie z tym opisem.

**Bezpieczeństwo danych (Data safety):**
Ostrożna propozycja dla wersji 2.2 i nowszych (sprawdzone 1.12.2026; przed wysłaniem porównaj z pytaniami w konsoli – za odpowiedzi odpowiada deweloper).
- *Czy aplikacja zbiera lub udostępnia dane użytkownika?* → **Tak.** Dla Google „zbieranie” to każde wysłanie danych poza telefon, także do usług zewnętrznych i przez biblioteki.

| Dane w formularzu | Skąd | Zbierane | Udostępniane | Efemeryczne | Opcjonalne | Cel |
|---|---|---|---|---|---|---|
| Lokalizacja dokładna i przybliżona | Stacje w pobliżu, „Gdzie tankować?”, „Moja lokalizacja” (zaokrąglenie do 100 m to nadal lokalizacja dokładna: obszar poniżej 3 km²) | tak | tak | nie | tak | Funkcje aplikacji |
| Historia wyszukiwania w aplikacji | Wpisany początek i cel podróży (Nominatim) | tak | tak | nie | tak | Funkcje aplikacji |
| Inne treści użytkowników | Ceny za zgodą (Supabase); nazwy stacji do wyszukania na mapie (Nominatim) | tak | tak | nie | tak | Funkcje aplikacji |
| Identyfikatory urządzenia lub inne | ML Kit (odczyt zdjęć) | tak | nie | nie | tak | Analityka |
| Informacje o aplikacji i jej działaniu: diagnostyka | ML Kit: wydajność, kody błędów | tak | nie | nie | tak | Analityka |
| Aktywność w aplikacji: interakcje | ML Kit: zdarzenia i użycie funkcji | tak | nie | nie | tak | Analityka |

- Wiersze ML Kit to ostrożne przypisanie: Google nie podaje gotowych odpowiedzi i nie wymienia osobno naszej biblioteki. „Opcjonalne” zaznacz tylko, jeśli ML Kit nie wysyła nic bez użycia odczytu (strony Google tego nie rozstrzygają) – w razie wątpliwości wybierz „wymagane”. Zdjęcia i odczytany tekst nie trafiają do Google.
- *Czy dane są szyfrowane podczas przesyłania?* → Tak (wszystkie usługi używają HTTPS).
- *Czy użytkownik może poprosić o usunięcie danych?* → Nie: nie ma takiej procedury, a anonimowych cen nie da się powiązać z osobą. Dane w telefonie użytkownik usuwa sam.
- Przed włączeniem reklam formularz trzeba uzupełnić o dane zbierane przez bibliotekę reklamową.

**Aplikacje dotyczące finansów / zdrowia / rządowe:** Nie dotyczy.
