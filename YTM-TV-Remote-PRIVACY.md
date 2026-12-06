# YTM TV Remote - Privacy Policy

**Last updated: December 6, 2026**

YTM TV Remote is an independent Chrome extension for controlling the user's compatible Android TV device running the separate YTM TV Bridge module. It is not affiliated with Google, YouTube or YouTube Music.

## Data processed

- **Local device information:** the TV device's local IPv4 address, subnet prefix and locally generated device identifiers, used to find and connect to the TV device. These values may be stored in `chrome.storage.sync` and may be synchronized between the user's Chrome installations by Google Chrome.
- **The current YouTube Music tab:** only when the user explicitly selects "Send to TV", the extension accesses the active tab's YouTube Music URL, its video ID, optional playlist/radio ID, playlist position and radio-start parameter, and the media element's playback position. These values are sent to the user's TV device to open the selected recording at the indicated moment. The extension does not continuously monitor other tabs, gather browsing history, read cookies or collect passwords.
- **Playback information:** the extension receives the current song title, artist, artwork, queue, volume and playback time from the TV device, for display and control.
- **Preferences:** the optional "pause source after transfer" setting can be saved through Chrome Sync.

## Where the data goes

Playback commands and status are exchanged **directly with the TV device over local HTTP**. HTTP is not encrypted. The TV Bridge local API has no authentication token; other devices with network access to the TV device may be able to control playback. Only use it on a trusted local network.

The extension does not run its own cloud backend, ads or analytics. Track artwork is requested directly by Chrome from Google/YouTube HTTPS image services, which may receive ordinary technical request data (including IP address). Google Chrome may process synchronized extension settings under the user's Chrome Sync preferences and Google's privacy terms.

The developer does not sell personal data, use it for advertising or profiling, or use it for creditworthiness or lending. Data is used only for the stated playback features. No remotely hosted JavaScript is executed. The use of information received from Google APIs will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Retention and deletion

Extension settings remain in Chrome storage until the user clears them or removes the extension, subject to Chrome Sync settings. Playback state is obtained from the TV device as needed while the popup is open; it is not uploaded to a developer-owned cloud database. The separate Android TV Bridge module may retain local configuration until its app data is cleared or the module is removed.

## Permissions

- `storage`: store and optionally synchronize device connectivity data and user preferences.
- `activeTab`: access the current YouTube Music tab only after the user acts.
- `scripting`: read the active tab's playback position or optionally pause that same tab after transfer.
- `http://*/*`: discover and communicate with the TV device's dynamically assigned local IPv4 address over HTTP.

## Contact

For privacy inquiries, use the developer contact information shown on the Chrome Web Store publisher profile.

---

# YTM TV Remote - Polityka prywatności

**Ostatnia aktualizacja: 6 grudnia 2026 r.**

YTM TV Remote jest niezależnym rozszerzeniem Chrome służącym do sterowania YouTube Music na własnym dekoderze Android TV z zainstalowanym modułem YTM TV Bridge. Projekt nie jest powiązany z Google, YouTube ani YouTube Music.

## Przetwarzane dane

- **Sieć lokalna:** adres IPv4 i prefiks podsieci dekodera oraz wygenerowane lokalnie identyfikatory urządzenia służące do wykrywania i łączenia z TV. Mogą być zapisywane przez `chrome.storage.sync` i synchronizowane między komputerami przy użyciu Chrome Sync.
- **Aktywna karta YouTube Music:** tylko po wyraźnym kliknięciu "Puść na TV" rozszerzenie odczytuje adres URL aktywnej karty, identyfikator nagrania, opcjonalny identyfikator playlisty/radia, pozycję w playliście i parametr uruchomienia radia oraz aktualną pozycję odtwarzania. Dane są wysyłane do wskazanego dekodera. Rozszerzenie nie monitoruje stale innych kart, nie gromadzi historii przeglądania, haseł ani plików cookie.
- **Odtwarzanie:** z dekodera pobierane są tytuł, wykonawca, okładka, kolejka, głośność i czas odtwarzania potrzebne do wyświetlenia sterowania.
- **Preferencje:** ustawienie opcjonalnego zatrzymania muzyki w Chrome po transferze może być synchronizowane przez Chrome Sync.

## Dokąd trafiają dane?

Polecenia i status są wymieniane **bezpośrednio z dekoderem przez HTTP w sieci lokalnej**. HTTP nie jest szyfrowane. Lokalny serwer YTM TV Bridge nie wymaga tokenu, dlatego inne urządzenia mające dostęp do dekodera przez sieć mogą sterować odtwarzaniem. Korzystaj wyłącznie z zaufanej sieci lokalnej.

Rozszerzenie nie ma własnego serwera chmurowego, reklam ani analityki. Miniatury pobierane są bezpośrednio przez Chrome z usług HTTPS Google/YouTube, które mogą otrzymywać typowe dane techniczne zapytań (np. adres IP). Chrome Sync podlega ustawieniom użytkownika i zasadom Google.

Twórca nie sprzedaje danych, nie wykorzystuje ich do reklamy, profilowania, oceny zdolności kredytowej ani udzielania pożyczek. Dane wykorzystywane są tylko do opisanych funkcji. Rozszerzenie nie wykonuje skryptów JavaScript z zewnętrznych serwerów. Korzystanie z danych z Google API jest zgodne z Chrome Web Store User Data Policy, w tym z Limited Use.

## Przechowywanie i usuwanie

Ustawienia pozostają w pamięci Chrome do czasu ich usunięcia lub odinstalowania rozszerzenia, z uwzględnieniem Chrome Sync. Stan odtwarzania pobierany jest w razie potrzeby przy otwartym panelu i nie trafia do bazy danych twórcy. Oddzielny moduł Android TV może przechowywać własne ustawienia do czasu odinstalowania albo wyczyszczenia danych aplikacji.

## Uprawnienia

- `storage` - zapisywanie i ewentualna synchronizacja ustawień połączenia i preferencji.
- `activeTab` - dostęp do aktywnej karty YouTube Music po świadomym działaniu użytkownika.
- `scripting` - odczyt czasu odtwarzania na aktywnej karcie lub opcjonalna pauza po transferze.
- `http://*/*` - wyszukiwanie i komunikacja HTTP z dekoderem o dynamicznym adresie IPv4 w sieci lokalnej.

## Kontakt

W sprawach prywatności można skorzystać z danych kontaktowych wydawcy podanych w Chrome Web Store.
