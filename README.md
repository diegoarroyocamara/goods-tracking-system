# goods-tracking-system
GTS (Goods Tracking System) — Piattaforma cloud basata su IoT per il monitoraggio ambientale e logistico in tempo reale di merci fragili e sensibili.

## Struttura del progetto (Gradle + Spring Boot MVC)
- `src/main/java/it/univr/gts/model/` — Classi del Model (entità di dominio)
- `src/main/java/it/univr/gts/repository/` — Interfacce Repository (DB / JPA)
- `src/main/java/it/univr/gts/controller/` — Controller Spring MVC
- `src/main/resources/templates/` — View HTML (Thymeleaf)
- `src/test/java/it/univr/gts/` — Test automatici (JUnit 5)

## Comandi utili
- **Compilare ed eseguire i test:** `./gradlew build` (Windows: `.\gradlew.bat build`)
- **Eseguire solo i test:** `./gradlew test`
- **Avviare l'applicazione su `localhost:8080`:** `./gradlew bootRun` (Windows: `.\gradlew.bat bootRun`)

## Workflow Git (Gitflow)
- `main`: contiene solo le release ufficiali taggate (non fare commit diretti).
- `develop`: branch principale di integrazione.
- `feature/<nome>`: branch temporanei creati da `develop` per ogni nuova funzionalità.