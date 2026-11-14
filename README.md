# Minecraft Workshop

A Minecraft-style web application for crafting armor and tools, enchanting items, brewing potions, and repairing or combining equipment at an anvil.

**Stack:** Java 17+, Spring Boot, HTML, CSS, JavaScript.

## Design Patterns

- **Abstract Factory** — iron and diamond armor families.
- **Factory Method** — pickaxes, axes, and shovels.
- **Strategy** — enchantment rules and costs.
- **Adapter** — integration with the legacy brewing system.
- **Builder** — step-by-step anvil orders.
- **Facade** — coordination of workshop operations, resources, and XP.

## Run

```bash
cd minecraft
mvn spring-boot:run
```

Open **http://localhost:8080/**.

## Tests

```bash
mvn test
```

52 tests, including four dedicated tests per design pattern.

Progress is stored in memory and resets when the server restarts. Gameplay rules are simplified for this educational project.
