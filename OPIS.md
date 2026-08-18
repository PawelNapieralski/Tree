# Drzewo projektów — jak to działa (opis techniczny)

Krótki opis architektury aplikacji, którą zbudowałem do zarządzania moimi
projektami biznesowymi. Poniżej dla kogoś, kto zna się na informatyce.

## Co to jest

Jednoplikowa aplikacja webowa (`index.html`) — cały front-end w jednym pliku:
HTML + CSS + „vanilla" JavaScript, bez frameworka (bez Reacta, bez buildu, bez
`npm install` do działania). Otwiera się jako zwykła strona. Renderuje
hierarchiczne drzewo projektów (sekcje → węzły → podgałęzie) z edycją inline,
statusami, przenoszeniem gałęzi i paskami postępu.

Stan aplikacji to jeden obiekt JavaScript (`appData` + słowniki statusów,
rozwinięć itd.), serializowany do JSON.

## Gdzie mieszkają dane — dwie warstwy

1. **localStorage** — natychmiastowy zapis lokalny w przeglądarce. Działa
   offline, zero zależności. To warstwa „cache".
2. **Google Drive** — trwały, współdzielony między urządzeniami magazyn.
   Dane lądują jako jeden plik `drzewo-projektow.json` na moim Dysku.

Zapis jest dwustopniowy: każda zmiana → `localStorage` od razu → Drive z
debounce (~1.2 s po ostatniej zmianie), żeby nie zasypywać API przy szybkim
klikaniu. Przy starcie aplikacja pobiera stan z Drive i nadpisuje lokalny.

## Autoryzacja — to była najciekawsza część

Dostęp do Drive przez **OAuth 2.0**, konkretnie przez Google Identity Services
(`google.accounts.oauth2.initTokenClient`) + `gapi.client.drive` (Drive API v3).

Kluczowe decyzje:

- **Typ klienta: Web application, bez client secret.** Aplikacja czysto
  przeglądarkowa nie ma backendu, więc nie przechowuje żadnego sekretu.
  W kodzie jest tylko jawny Client ID — to nie jest tajne.
- **Scope: `drive.file`** — najwęższy możliwy. Aplikacja widzi
  **wyłącznie pliki, które sama utworzyła**, nie ma wglądu w resztę Dysku.
  Nawet gdyby coś przeciekło, nie ma dostępu do niczego innego.
- **Token flow zamiast auth-code flow** — bo nie ma backendu, który mógłby
  bezpiecznie wymienić kod na token. Token żyje w pamięci karty, nie jest
  nigdzie zapisywany na stałe.
- Aplikacja jest w **trybie testowym** OAuth (nie przechodziła weryfikacji
  Google — niepotrzebna dla prywatnego użytku jednego usera). Konsekwencja:
  token wygasa co 7 dni i trzeba raz kliknąć „połącz" ponownie.

## Zapis na Drive

Update pliku idzie jako **multipart PATCH** na
`/upload/drive/v3/files/{id}?uploadType=multipart` — jedno żądanie niosące
metadane + treść JSON. Znalezienie istniejącego pliku: `files.list` z zapytaniem
`name='drzewo-projektow.json' and trashed=false`. Jeśli nie istnieje —
`files.create`.

## Model współbieżności — świadome uproszczenie

„Last write wins". Brak merge'owania, brak lockowania. Dla jednego użytkownika
na jednym urządzeniu naraz to wystarcza. Ograniczenie: równoczesna edycja na
dwóch urządzeniach = jedno nadpisze drugie. Świadomy trade-off — pełny CRDT/
merge byłby przerostem formy nad treścią dla tego przypadku.

## Hosting

Statyczny plik na **GitHub Pages** (repo prywatne). Zero serwera, zero kosztów.
Jedyny wymóg od strony OAuth: adres, spod którego serwowana jest strona
(origin GitHub Pages), musi być dopisany w „Authorized JavaScript origins"
w Google Cloud Console — inaczej Google odrzuca żądanie tokenu.

## Stack, w skrócie

- Front: HTML/CSS/vanilla JS, jeden plik, brak buildu
- Ikony: Tabler Icons (webfont z CDN)
- Auth: Google Identity Services (OAuth 2.0, token flow, scope `drive.file`)
- API: Google Drive API v3 (`gapi.client`)
- Persystencja: localStorage (cache) + Drive (źródło prawdy)
- Hosting: GitHub Pages (repo prywatne)

## Co bym zrobił inaczej przy większej skali

- Gdyby użytkowników było wielu: prawdziwy backend + baza zamiast Drive.
- Gdyby edycja z wielu urządzeń naraz była realna: wersjonowanie pola
  `modifiedTime` z Drive i wykrywanie konfliktów, albo przejście na CRDT.
- Token 7-dniowy w trybie testowym bywa upierdliwy — weryfikacja aplikacji
  w Google zdjęłaby to ograniczenie.
