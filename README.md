# CryptoDashboard

Każdy zarejestrowany użytkownik dostaje 10 000 wirtualnych USD i może handlować kryptowalutami po rzeczywistych cenach pobieranych z CoinGecko. Aplikacja liczy wartość portfela i P&L oraz prowadzi globalny ranking inwestorów.

## Funkcjonalności

### Dla każdego (publiczne)

- Rynek: lista śledzonych kryptowalut z aktualną ceną i zmianą 24h
- Szczegóły coina: wykres historii cen (Chart.js) ładowany dynamicznie przez AJAX
- Ranking: top inwestorów posortowany według wartości portfela
- Czat ogólny: odczyt bez logowania, pisanie po zalogowaniu

### Dla zalogowanego użytkownika

- Rejestracja i logowanie (ASP.NET Core Identity)
- Handel: kupno za USD i sprzedaż dowolnej ilości (transakcje atomowe w bazie)
- Portfel: saldo, posiadane coiny, średnia cena zakupu, P&L per coin i łącznie
- Wysyłanie wiadomości na czat

### Dla administratora

- CRUD coinów z uploadem logo (PNG, JPG, GIF, WebP, max 2 MB)
- Zarządzanie użytkownikami: reset portfela (czyści transakcje i holdingi, przywraca startowe 10 000 USD)
- Ustawienia strony: edycja nazwy aplikacji, tagline'a i tekstu stopki bez zmian w kodzie
- Ręczne odświeżanie cen (oprócz automatycznego w tle)

### W tle

- Automatyczne pobieranie cen z CoinGecko co 10 minut (konfigurowalne)

## Stack technologiczny

| Warstwa | Technologia |
|---|---|
| Backend | ASP.NET Core 8 MVC |
| ORM | Entity Framework Core 8 |
| Baza danych | SQLite (plik `crypto.db`) |
| Auth | ASP.NET Core Identity (role: `Admin`, `User`) |
| Frontend | Bootstrap 5.3, własne media queries |
| JavaScript | Chart.js 4 (CDN), vanilla JS, fetch API |
| Cache | IMemoryCache (ustawienia strony) |
| Zadania w tle | BackgroundService + PeriodicTimer |
| Zewnętrzne API | CoinGecko (darmowe, bez klucza) |

## Wymagania

- .NET SDK 8.0 ([pobierz](https://dotnet.microsoft.com/download/dotnet/8.0))
- Połączenie z internetem (ceny z CoinGecko)
- Dowolne IDE: Visual Studio 2022 17.8+, VS Code lub Rider

## Uruchomienie krok po kroku

1. Sklonuj repozytorium:

```bash
git clone https://github.com/vilotek/Mini-CryptoStack.git
cd Mini-CryptoStack
```

2. Sprawdź, czy masz narzędzie EF (`dotnet ef --version`). Jeśli nie, zainstaluj je globalnie:

```bash
dotnet tool install --global dotnet-ef
```

3. Przywróć pakiety NuGet:

```bash
dotnet restore
```

4. Wygeneruj migrację bazy (tylko raz):

```bash
dotnet ef migrations add InitialCreate
```

Jeśli aktualizujesz starszą wersję i masz już plik `crypto.db`, usuń go (oraz folder `Migrations/`) przed wygenerowaniem nowej migracji.

5. Uruchom aplikację:

```bash
dotnet run
```

Przy pierwszym uruchomieniu aplikacja zastosuje migrację (utworzy `crypto.db`), doda 6 początkowych coinów (BTC, ETH, SOL, ADA, DOGE, XRP), utworzy konto admina i po około 5 sekundach pobierze pierwsze ceny z CoinGecko.

6. Otwórz w przeglądarce adres z konsoli (zwykle `https://localhost:7XXX`). Poczekaj kilkanaście sekund na pierwsze ceny i odśwież stronę.

## Konto admina

Po pierwszym uruchomieniu dostępne jest konto administratora:

- Email: `admin@dashboard.local`
- Hasło: `Admin123!`

Po zalogowaniu w nawigacji pojawi się link "Admin" prowadzący do panelu. Hasło jest zapisane w `DbInitializer.cs`, bo to projekt edukacyjny. W prawdziwym wdrożeniu należy przenieść je do User Secrets lub zmiennych środowiskowych.

## Struktura projektu

```
CryptoDashboard/
├── Controllers/              # kontrolery MVC
│   ├── HomeController.cs     # lista coinów
│   ├── CoinController.cs     # szczegóły, kupno i sprzedaż, dane do wykresu (JSON)
│   ├── PortfolioController.cs
│   ├── RankingController.cs
│   ├── ChatController.cs
│   └── AdminController.cs    # [Authorize(Roles="Admin")]
├── Models/                   # encje
│   ├── ApplicationUser.cs    # IdentityUser + VirtualBalance + StartingBalance
│   ├── Coin.cs
│   ├── PricePoint.cs         # historia cen
│   ├── Holding.cs            # ile czego użytkownik posiada
│   ├── Transaction.cs        # historia transakcji
│   ├── ChatMessage.cs
│   ├── SiteSetting.cs        # edytowalne teksty
│   └── Enums/TransactionType.cs
├── Data/
│   ├── AppDbContext.cs       # IdentityDbContext + DbSety + konfiguracja
│   └── DbInitializer.cs      # seed ról, admina, coinów i ustawień
├── Services/
│   ├── CoinGeckoService.cs   # HttpClient + zapis PricePoint
│   ├── PriceUpdateService.cs # BackgroundService z PeriodicTimer
│   ├── TradingService.cs     # BuyAsync / SellAsync (transakcyjne)
│   ├── PortfolioService.cs   # snapshot portfela + ranking
│   └── SiteSettingsService.cs # ustawienia z cache
├── Views/                    # widoki Razor (Shared, Home, Coin, Portfolio, Ranking, Chat, Admin)
├── wwwroot/
│   ├── css/site.css          # własne style
│   └── uploads/              # logo coinów
├── Program.cs                # konfiguracja, DI, pipeline
├── appsettings.json          # connection string i ustawienia gry
├── DOCUMENTATION.md          # dokumentacja techniczna
├── USER_MANUAL.md            # instrukcja użytkownika
└── README.md
```

## Konfiguracja

W pliku `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=crypto.db"
  },
  "Game": {
    "StartingBalanceUsd": 10000,
    "PriceRefreshMinutes": 10
  },
  "CoinGecko": {
    "BaseUrl": "https://api.coingecko.com/api/v3/"
  }
}
```

| Klucz | Opis |
|---|---|
| `Game:StartingBalanceUsd` | Saldo nowego użytkownika i saldo po resecie portfela przez admina |
| `Game:PriceRefreshMinutes` | Co ile minut serwis w tle pobiera ceny |
| `CoinGecko:BaseUrl` | Adres bazowy API CoinGecko |
## Autor

Kornel Kopek, [LinkedIn](https://www.linkedin.com/in/kornel-kopek-96a3a639a/)
