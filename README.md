# Chess School Passes – karnety i ewidencja obecności

Projekt zaliczeniowy z przedmiotu **Programowanie aplikacji biznesowych**.

**Autor:** Nikita Semenukha, nr albumu 247506 (projekt indywidualny)

> Projekt jest w trakcie realizacji. Termin oddania: 22 stycznia 2027 r.

## 1. Opis systemu

System obsługuje sprzedaż karnetów i ewidencję obecności w szkole szachowej, która prowadzi stacjonarne zajęcia indywidualne i grupowe.

Z systemu korzystają dwie grupy użytkowników:

- **Administrator szkoły** definiuje rodzaje karnetów (np. „8 zajęć grupowych / 30 dni”), sprzedaje je uczniom z rejestracją płatności gotówką lub przelewem, zamraża i anuluje karnety oraz przegląda raporty.
- **Trener** po zajęciach zaznacza obecność całej grupy, a system sam odlicza zajęcia z właściwego karnetu i pilnuje jego ważności.

Rozwiązywany problem: dziś szkoła nie ma żadnej ewidencji karnetów ani obecności na zajęciach stacjonarnych. Nie wiadomo, ile zajęć zostało uczniowi, kto ma nieważny karnet i ile szkoła zarobiła w danym miesiącu.

Aplikacja jest modułem mojego systemu szkoły szachowej. Dane uczniów, trenerów, grup i zajęć pochodzą z tego systemu i są tu dostępne tylko do odczytu. W tym projekcie ładuję je z pliku `data.sql`.

## 2. Model danych

```mermaid
erDiagram
    PASS_TYPE ||--o{ STUDENT_PASS : "rodzaj"
    STUDENT ||--o{ STUDENT_PASS : "posiada"
    STUDENT_PASS ||--o{ PASS_FREEZE : "zamrożenia"
    STUDENT_PASS ||--o{ ATTENDANCE : "odliczenia"
    LESSON ||--o{ ATTENDANCE : "obecności"
    STUDENT ||--o{ ATTENDANCE : "obecności"
    COACH ||--o{ STUDENT_GROUP : "prowadzi"
    COACH ||--o{ LESSON : "prowadzi"
    STUDENT_GROUP ||--o{ LESSON : "zajęcia"
    STUDENT_GROUP }o--o{ STUDENT : "członkowie"

    PASS_TYPE {
        bigint id PK
        varchar name
        varchar kind "INDIVIDUAL / GROUP"
        int lessons_count "null = bez limitu"
        int validity_days
        int price_amount "w groszach"
        char currency
        boolean on_sale
        bigint version
    }
    STUDENT_PASS {
        bigint id PK
        varchar student_id FK
        bigint pass_type_id FK
        varchar coach_id FK "karnet indywidualny"
        varchar group_id FK "karnet grupowy"
        int lessons_total "kopia z chwili sprzedaży"
        int price_amount "kopia z chwili sprzedaży"
        date start_date
        date end_date
        varchar payment_method "CASH / TRANSFER"
        timestamp paid_at
        timestamp cancelled_at
        bigint version
    }
    PASS_FREEZE {
        bigint id PK
        bigint student_pass_id FK
        date date_from
        date date_to
        varchar reason
    }
    ATTENDANCE {
        bigint id PK
        varchar lesson_id FK
        varchar student_id FK
        varchar status "PRESENT / EXCUSED / ABSENT"
        bigint student_pass_id FK "null = nic nie odliczono"
    }
    STUDENT {
        varchar id PK
        varchar first_name
        varchar last_name
    }
    COACH {
        varchar id PK
        varchar first_name
        varchar last_name
    }
    STUDENT_GROUP {
        varchar id PK
        varchar name
        varchar coach_id FK
    }
    LESSON {
        varchar id PK
        timestamp starts_at
        int duration_minutes
        varchar coach_id FK
        varchar kind "INDIVIDUAL / GROUP"
        varchar student_id FK
        varchar group_id FK
        varchar status "SCHEDULED / COMPLETED / CANCELLED"
    }
```

**Encje główne (pełny CRUD):** rodzaj karnetu, karnet ucznia, zamrożenie, obecność.

**Encje słownikowe (tylko odczyt, dane z systemu szkoły):** uczeń, trener, grupa, zajęcia. Identyfikatory tych encji są tekstowe, bo tak zapisuje je system szkoły.

Kilka decyzji projektowych:

- Statusu karnetu (aktywny, oczekujący, zamrożony, wygasły, wykorzystany, anulowany) nie zapisuję w bazie. Wyliczam go z dat, zamrożeń i obecności, więc nie potrzebuję zadania uruchamianego cyklicznie.
- Liczba wykorzystanych zajęć też jest wyliczana z tabeli obecności. Dzięki temu odwołanie zajęć automatycznie zwraca je na karnet.
- Unikalna para (zajęcia, uczeń) w tabeli obecności gwarantuje na poziomie bazy, że te same zajęcia nie zostaną odliczone dwa razy.
- Cena i liczba zajęć są kopiowane do karnetu w chwili sprzedaży, więc późniejsza zmiana cennika nie zmienia już sprzedanych karnetów.

## 3. Uruchomienie i testy

Wymagania: Java 21. Maven nie jest potrzebny, bo projekt zawiera wrapper.

```bash
git clone https://github.com/NikitaSemenukha/chess-school-passes.git
cd chess-school-passes
./mvnw spring-boot:run
```

Testy:

```bash
./mvnw test
```

## 4. Adresy i dane logowania

| Co | Adres |
| --- | --- |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| Konsola H2 | http://localhost:8080/h2-console |

Użytkownicy testowi:

| Login | Hasło | Rola |
| --- | --- | --- |
| `admin` | `admin` | ADMIN: karnety, sprzedaż, raporty |
| `trener` | `trener` | TRENER: zaznaczanie obecności na swoich zajęciach |

## 5. Operacja biznesowa: zaznaczenie obecności na zajęciach

Trener wysyła jednym żądaniem listę uczniów z ich statusami. W jednej transakcji system:

1. dla każdego ucznia wybiera karnet, który jest aktywny, właściwego rodzaju (grupowy na zajęcia grupowe, indywidualny na indywidualne), ważny w dniu zajęć, niezamrożony i ma niewykorzystane zajęcia; jeśli pasuje kilka, wybiera ten, który wygasa najwcześniej;
2. przy statusie `PRESENT` i `ABSENT` (nieobecność bez usprawiedliwienia) odlicza jedne zajęcia, przy `EXCUSED` niczego nie odlicza;
3. przy ponownym zaznaczeniu poprawia istniejący wpis: zmiana na nieobecność usprawiedliwioną zwraca zajęcia na karnet.

Jeżeli choć jeden uczeń nie ma ważnego karnetu, cała operacja zostaje odrzucona i w bazie nic się nie zmienia. Trener może zaznaczać obecność tylko na swoich zajęciach i nie może tego robić dla zajęć odwołanych.

Przykładowe żądanie:

```http
PUT /api/lessons/{lessonId}/attendance
Content-Type: application/json

{
  "entries": [
    { "studentId": "s-anna-nowak",   "status": "PRESENT" },
    { "studentId": "s-jan-kowalski", "status": "EXCUSED" }
  ]
}
```

Przykładowa odpowiedź błędu (409):

```json
{
  "type": "about:blank",
  "title": "Brak ważnego karnetu",
  "status": 409,
  "detail": "Uczeń Jan Kowalski nie ma ważnego karnetu grupowego na dzień 12.01.2027"
}
```

### Pozostałe reguły biznesowe

- **Sprzedaż karnetu:** jeśli uczeń ma jeszcze aktywny karnet, nowy zaczyna się dzień po jego zakończeniu (przedłużenie).
- **Zamrożenie:** łącznie najwyżej 14 dni na karnet, bez nakładania się okresów; ważność karnetu przesuwa się o liczbę dni zamrożenia. Na zamrożonym karnecie nie można zaznaczyć obecności.
- **Anulowanie:** możliwe tylko wtedy, gdy nie wykorzystano żadnych zajęć.
- **Odwołanie zajęć:** zajęcia odliczone za odwołane zajęcia wracają na karnet.

### Raporty i wyszukiwanie

- przychód w wybranym miesiącu według metody płatności;
- frekwencja grupy w procentach;
- karnety wygasające w ciągu 7 dni lub z jednymi pozostałymi zajęciami;
- wyszukiwanie ucznia po fragmencie nazwiska.

## 6. Elementy rozszerzone

- **Logowanie i role w Spring Security:** role ADMIN i TRENER z różnymi uprawnieniami.
- **Blokada optymistyczna (`@Version`):** przy równoczesnej edycji tego samego karnetu druga zmiana dostaje odpowiedź 409.

## 7. Technologie

Java 21, Spring Boot 4, Spring Data JPA, H2, Bean Validation, Spring Security, springdoc-openapi (Swagger UI), JUnit 5, Mockito, MockMvc, Maven.

## 8. Wykorzystanie AI

Korzystałem z asystenta AI (Claude) przy analizie wymagań i projektowaniu modelu danych, przy redagowaniu tego README oraz przy szkicach kodu i danych testowych. Każdy fragment wygenerowany z pomocą AI przejrzałem, zmodyfikowałem tam, gdzie było trzeba, i rozumiem, jak działa. Reguły biznesowe wynikają z potrzeb mojej szkoły szachowej.
