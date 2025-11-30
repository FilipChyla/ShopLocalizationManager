# ShopLocalizationManager

Kompleksowa aplikacja Spring Boot tworzona w zespole o solidnej metodyce pracy SZPONT[^szpont] do zarządzania lokalizacjami sklepów, produktami oraz wpisami. Projekt zawiera warstwę prezentacji (Thymeleaf), serwisy biznesowe, repozytoria oparte na Spring Data JPA, mechanizmy bezpieczeństwa oraz testy jednostkowe i integracyjne.
[^szpont]: **SZPONT** – *Solidny, Zwinny, Profesjonalny, Odpowiedzialny, Nonszalancki, Trwały*

---

## Najważniejsze informacje (w skrócie)

- Język: Java
- Framework: Spring Boot
- Budowanie: Gradle
- Szablony: Thymeleaf
- Testy: JUnit

---

## Funkcjonalności

- Zarządzanie sklepami (CRUD)
- Zarządzanie produktami (CRUD, lokalizacje produktów)
- Zarządzanie wpisami powiązanymi ze sklepami
- Rejestracja i uwierzytelnianie użytkowników (Spring Security)
- Walidacja formularzy (np. unikalna nazwa użytkownika)

---

## Wymagania środowiskowe

- Docker

---

## Struktura projektu (ważniejsze katalogi)

- `src/main/java/edu/chylaozgaoldakowski/location_manager` - kod źródłowy aplikacji
  - `annotation` - własne adnotacje (np. `UniqueUsername`)
  - `config` - konfiguracje (np. `SecurityConfig`)
  - `entry` - encje, serwisy i kontrolery dla wpisów
  - `product` - encje, serwisy i kontrolery dla produktów
  - `shop` - encje, serwisy i kontrolery dla sklepów
  - `user` - encje i serwisy użytkowników, zabezpieczenia
  - `validation` - walidatory niestandardowe
- `src/main/resources/templates` - szablony Thymeleaf
- `src/test/java` - testy jednostkowe i integracyjne
- `build.gradle`, `gradlew` - konfiguracja budowania projektu

---

## Uruchamianie i konfiguracja bazy danych

Do uruchomienia należy utworzyć pliki `.env` oraz `application.properties`.

Zalecane zawartości dla plików:
`.env`:

```
DB_USER=myuser
DB_PASSWORD=secret
POSTGRES_DB=mydatabase
DB_URL=jdbc:postgresql://localhost:5432/mydatabase
```

`application.properties` w folderze `ShopLocalizationManager\src\main\resources`:
```
spring.jpa.hibernate.ddl-auto=update
spring.datasource.driver-class-name=org.postgresql.Driver
```

Aby program działał należy uruchomić kontener poprzez wywołanie danej komendy w głównym folderze:
`docker compose up`
---

## Licencja

Projekt zawiera plik `LICENSE` w repozytorium — proszę zapoznać się z nim, aby poznać warunki użycia i dystrybucji.

---

## Autorzy

- Filip Chyła 👾🏎️
- Maciej Ołdakowski 🕶️🦆
- Jan Ożga 💻👀
