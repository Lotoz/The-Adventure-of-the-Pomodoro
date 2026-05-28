# Estructura del Proyecto - "The adventure of the Pomodoro"

## 📊 Diagrama de Clases y Arquitectura Front

### Arquitectura General del Sistema

```mermaid
graph TB
    subgraph Frontend["Frontend (Vue.js)"]
        App["App.vue"]
        Views["Views<br/>(Battle, Bestiary, Camp, Dashboard, etc)"]
        Components["Components<br/>(Timer, Heroes, Tasks, etc)"]
        Stores["Stores (Pinia)<br/>(Auth, Counter)"]
        App --> Views
        App --> Components
        Views --> Stores
        Components --> Stores
    end

    subgraph Backend["Backend (Spring Boot)"]
        subgraph Controllers["Controllers"]
            HC["HeroController"]
            BC["BestiaryController"]
            CombC["CombatController"]
            TC["TaskController"]
            PC["PomodoroController"]
            PrC["ProfileController"]
            TavC["TavernController"]
            WC["WorldController"]
        end

        subgraph Services["Services"]
            HS["HeroService"]
            BS["BestiaryService"]
            CombS["CombatService"]
            TS["TaskService"]
            PS["PomodoroService"]
            PrS["ProfileService"]
            TavS["TavernService"]
            WS["WorldService"]
        end

        subgraph Repositories["Repositories"]
            PersonRepo["PersonRepository"]
            UserRepo["UserRepository"]
            TaskRepo["TaskRepository"]
            BestRepo["BestiaryRepository"]
            FHRepo["FallenHeroRepository"]
            PomRepo["PomodoroConfigRepository"]
            WPRepo["WorldProgressRepository"]
        end

        subgraph Entities["Entities"]
            Person["Person<br/>(Abstract)"]
            Hero["Hero<br/>(Abstract)"]
            Beast["Beast<br/>(Abstract)"]
            User["User"]
            Task["Task"]
            Bestiary["Bestiary"]
            PomodoroConfig["PomodoroConfiguration"]
            WorldProgress["WorldProgress"]
            FallenHero["FallenHero"]
        end

        HC --> HS
        BC --> BS
        CombC --> CombS
        TC --> TS
        PC --> PS
        PrC --> PrS
        TavC --> TavS
        WC --> WS

        HS --> PersonRepo
        BS --> BestRepo
        CombS --> PersonRepo
        TS --> TaskRepo
        PS --> PomRepo
        PrS --> UserRepo
        TavS --> PersonRepo
        WS --> WPRepo

        PersonRepo --> Person
        UserRepo --> User
        TaskRepo --> Task
        BestRepo --> Bestiary
        FHRepo --> FallenHero
        PomRepo --> PomodoroConfig
        WPRepo --> WorldProgress
    end

    Frontend -->|API Calls| Controllers
```

### Modelo de Datos - Jerarquía de Entidades

```mermaid
graph TD
    Person["<b>Person</b><br/>Abstract Class<br/>---<br/>id, name, life, lifeMax<br/>armor, level, totalArmor<br/>state, stun, inActivateTeam<br/>poisoned, poisonTurns"]
    
    Hero["<b>Hero</b><br/>Abstract Class"]
    Beast["<b>Beast</b><br/>Abstract Class"]
    
    Warrior["<b>Warrior</b><br/>- Ataque: 2 dados<br/>- Especialidad: Daño físico"]
    Wizard["<b>Wizard</b><br/>- Ataque: Max+Min de 3 dados<br/>- Habilidad: Magic<br/>- Bono: -20% daño vs Goblins"]
    Cleric["<b>Cleric</b><br/>- Ataque: Aleatorio<br/>- Especialidad: Curación"]
    Elf["<b>Elf</b><br/>- Ataque: Especializado<br/>- Especialidad: Agilidad"]
    Dwarf["<b>Dwarf</b><br/>- Ataque: Potente<br/>- Especialidad: Defensa"]
    
    Goblins["<b>Goblins</b><br/>- Ataque: 0-92 aleatorio<br/>- Debilidad: Wizard"]
    Naga["<b>Naga</b><br/>- Ataque: Especializado<br/>- Debilidad: Fire"]
    Orcus["<b>Orcus</b><br/>- Ataque: Potente<br/>- Boss principal"]
    Sorcerer["<b>Sorcerer</b><br/>- Ataque: Max+Medio de 3 dados<br/>- Habilidad: Magic<br/>- Bono: +20% vs Dwarf"]
    
    Magic["<b><<interface>><br/>Magic</b><br/>---<br/>+ applicationStun()"]
    
    Person --> Hero
    Person --> Beast
    Hero --> Warrior
    Hero --> Wizard
    Hero --> Cleric
    Hero --> Elf
    Hero --> Dwarf
    Beast --> Goblins
    Beast --> Naga
    Beast --> Orcus
    Beast --> Sorcerer
    
    Wizard -.->|implements| Magic
    Sorcerer -.->|implements| Magic
```

### Relaciones de Datos

```mermaid
graph LR
    User["<b>User</b><br/>PK: username<br/>password, email<br/>masterName"]
    
    Task["<b>Task</b><br/>id, name<br/>description, date<br/>completed"]
    
    Person["<b>Person</b><br/>(Heroes & Beasts)<br/>Warrior, Wizard<br/>Goblins, Sorcerer, etc"]
    
    PomodoroConfig["<b>PomodoroConfiguration</b><br/>workDuration: 25min<br/>shortBreak: 5min<br/>longBreak: 15min<br/>cycles: 4"]
    
    WorldProgress["<b>WorldProgress</b><br/>currentZone<br/>currentStage<br/>Zonas: INITIAL<br/>FOREST, LAVA<br/>INFINITE"]
    
    FallenHero["<b>FallenHero</b><br/>name, heroClass<br/>level, deathReason<br/>fallenAt (timestamp)"]
    
    Bestiary["<b>Bestiary</b><br/>name, zone<br/>description, photo<br/>team"]
    
    User -->|1:N| Task
    User -->|1:1| PomodoroConfig
    User -->|1:N| Person
    User -->|1:1| WorldProgress
    User -->|1:N| FallenHero
    Person -->|references| Bestiary
```

### Flujo de Combate

```mermaid
graph TD
    Start["Inicio de Combate<br/>(Hero vs Beast)"]
    
    HeroTurn["Turno del Hero"]
    HeroAtk["Hero lanza dados<br/>y calcula ataque"]
    HeroDmg["Calcula daño:<br/>dmg = max(1, ataque - armor)"]
    
    BeastTurn["Turno de la Bestia"]
    BeastAtk["Beast lanza dados<br/>y calcula ataque"]
    BeastDmg["Calcula daño:<br/>dmg = max(1, ataque - armor)"]
    
    Check{"¿Alguien<br/>muere?"}
    Victory["Victoria"]
    Defeat["Derrota"]
    Continue["Siguiente turno"]
    
    Special1["Wizard vs Goblins<br/>-20% daño"]
    Special2["Sorcerer vs Dwarf<br/>+20% daño"]
    Magic["Magic Stun<br/>Posible aturdimiento"]
    
    Start --> HeroTurn
    HeroTurn --> HeroAtk
    HeroAtk --> Special1
    HeroAtk --> Magic
    Special1 --> HeroDmg
    HeroDmg --> BeastTurn
    
    BeastTurn --> BeastAtk
    BeastAtk --> Special2
    BeastAtk --> Magic
    Special2 --> BeastDmg
    BeastDmg --> Check
    
    Check -->|Hero muere| Defeat
    Check -->|Beast muere| Victory
    Check -->|Continúa| Continue
    Continue --> HeroTurn
```

### Sistema Pomodoro

```mermaid
graph TB
    Config["Configuración Pomodoro<br/>- Trabajo: 25 min<br/>- Descanso corto: 5 min<br/>- Descanso largo: 15 min<br/>- Ciclos: 4"]
    
    Cycle["Ciclo Pomodoro"]
    
    Work["Fase WORK (25 min)<br/>- Usuario trabaja<br/>- Crea o completa tareas"]
    ShortBreak["Fase BREAK (5 min)<br/>- Descanso corto<br/>- Recuperación"]
    LongBreak["Fase LONG_BREAK (15 min)<br/>- Descanso largo<br/>- Después de 4 ciclos"]
    
    Reward["Recompensa de Combate<br/>- XP al completar tarea<br/>- Recursos de combate<br/>- Progreso en el mundo"]
    
    Config --> Cycle
    Cycle --> Work
    Work --> ShortBreak
    ShortBreak --> Cycle
    Cycle -->|cada 4 ciclos| LongBreak
    LongBreak --> Cycle
    Work --> Reward
```

---

## 📚 Diagrama de Clases Java del Backend

### Diagrama de Clases UML - Entidades (Person Hierarchy)

```mermaid
classDiagram
    class Person {
        <<abstract>>
        - Long id
        - String name
        - int life
        - int lifeMax
        - int armor
        - int totalArmor
        - int level
        - boolean state
        - boolean stun
        - int timeStun
        - boolean poisoned
        - int poisonTurns
        - User user
        + receiveHeal(int healAmount) void
        + receiveDamage(int damage) int
        # throwDices()* int
        + attack(Person enemy)* int
    }

    class Hero {
        <<abstract>>
        # throwDices() int
        + attack(Person enemy) int
        + levelUp() void
    }

    class Beast {
        <<abstract>>
        # throwDices() int
        + attack(Person enemy) int
    }

    class Warrior {
        + throwDices() int
    }

    class Wizard {
        + throwDices() int
        + attack(Person enemy) int
    }

    class Cleric {
        + throwDices() int
        + healTarget() void
    }

    class Elf {
        + throwDices() int
    }

    class Dwarf {
        + throwDices() int
    }

    class Goblins {
        + throwDices() int
    }

    class Naga {
        + throwDices() int
        + applyPoison(Person target) void
    }

    class Orcus {
        + throwDices() int
        + reduceArmor(Person target) void
    }

    class Sorcerer {
        + throwDices() int
        + attack(Person enemy) int
    }

    class Magic {
        <<interface>>
        + applicationStun(Person person)* void
    }

    Person <|-- Hero
    Person <|-- Beast
    
    Hero <|-- Warrior
    Hero <|-- Wizard
    Hero <|-- Cleric
    Hero <|-- Elf
    Hero <|-- Dwarf
    
    Beast <|-- Goblins
    Beast <|-- Naga
    Beast <|-- Orcus
    Beast <|-- Sorcerer
    
    Wizard --|> Magic
    Sorcerer --|> Magic
```

### Diagrama de Clases - Entidades Complementarias

```mermaid
classDiagram
    class User {
        - String username (PK)
        - String password
        - String email
        - String masterName
        - List~Task~ tasks
        - PomodoroConfiguration pomodoroConfig
        + Constructors
    }

    class Task {
        - Long id (PK)
        - String name
        - String description
        - LocalDate date
        - boolean completed
        - User user (FK)
    }

    class PomodoroConfiguration {
        - Long id (PK)
        - int workDurationMinutes
        - int shortBreakDurationMinutes
        - int longBreakDurationMinutes
        - int cyclesBeforeLongBreak
        - TypeCycle typeCycle
        - boolean active
        - User user (FK)
    }

    class WorldProgress {
        - Long id (PK)
        - ZoneType currentZone
        - Integer currentStage
        - User user (FK)
    }

    class FallenHero {
        - Long id (PK)
        - String name
        - String heroClass
        - Integer level
        - String deathReason
        - LocalDateTime fallenAt
        - User user (FK)
    }

    class Bestiary {
        - Long id (PK)
        - String name
        - String zone
        - String description
        - String photo
        - String team
    }

    class TypeCycle {
        <<enumeration>>
        WORK
        BREAK
        LONG_BREAK
    }

    class ZoneType {
        <<enumeration>>
        INITIAL
        FOREST
        LAVA
        INFINITE
    }

    User "1" --> "*" Task : owns
    User "1" --> "1" PomodoroConfiguration : has
    User "1" --> "*" WorldProgress : has
    User "1" --> "*" FallenHero : has
    
    PomodoroConfiguration "*" --> "1" TypeCycle : uses
    WorldProgress "*" --> "1" ZoneType : tracks
```

### Diagrama de Servicios y Repositorios

```mermaid
graph LR
    subgraph Controllers["Controllers"]
        HC["HeroController<br/>/api/heroes"]
        BC["BestiaryController<br/>/api/bestiario"]
        CombC["CombatController<br/>/api/combat"]
        TC["TaskController<br/>/api/tareas"]
        PC["PomodoroController<br/>/api/pomodoro"]
        PrC["ProfileController<br/>/api/auth"]
        TavC["TavernController<br/>/api/tavern"]
        WC["WorldController<br/>/api/world"]
    end

    subgraph Services["Services"]
        HS["HeroService<br/>getAllAliveHeroes()<br/>toggleHeroActiveStatus()"]
        BS["BestiaryService<br/>getAllEntries()<br/>getEntriesByTeam()"]
        CombS["CombatService<br/>executeFullRound()"]
        TS["TaskService<br/>getAllTasks()<br/>createTask()"]
        PS["PomodoroService<br/>getConfig()<br/>finishPomodoroCycle()"]
        PrS["ProfileService<br/>updateProfile()"]
        TavS["TavernService<br/>getDailyTavernOffers()<br/>recruitHero()"]
        WS["WorldService<br/>travelToNextZone()<br/>generateBeastWave()"]
    end

    subgraph Repositories["Repositories & Entities"]
        PersonRepo["PersonRepository"]
        UserRepo["UserRepository"]
        TaskRepo["TaskRepository"]
        BestRepo["BestiaryRepository"]
        FHRepo["FallenHeroRepository"]
        PomRepo["PomodoroConfigRepository"]
        WPRepo["WorldProgressRepository"]
        
        Person["Person Entity<br/>(Hero/Beast)"]
        User["User Entity"]
        Task["Task Entity"]
        Bestiary["Bestiary Entity"]
        FallenHero["FallenHero Entity"]
        PomodoroConfig["PomodoroConfiguration"]
        WorldProgress["WorldProgress"]
    end

    HC --> HS
    BC --> BS
    CombC --> CombS
    TC --> TS
    PC --> PS
    PrC --> PrS
    TavC --> TavS
    WC --> WS

    HS --> PersonRepo
    BS --> BestRepo
    CombS --> PersonRepo
    TS --> TaskRepo
    PS --> PomRepo
    PrS --> UserRepo
    TavS --> PersonRepo
    WS --> WPRepo

    PersonRepo --> Person
    UserRepo --> User
    TaskRepo --> Task
    BestRepo --> Bestiary
    FHRepo --> FallenHero
    PomRepo --> PomodoroConfig
    WPRepo --> WorldProgress
```

### Diagrama de DTOs - Request y Response

```mermaid
classDiagram
    class TaskRequest {
        - String titulo
        - String description
        - boolean completada
        - LocalDate date
    }

    class TaskResponse {
        - Long id
        - String titulo
        - String description
        - boolean completada
        - LocalDate date
    }

    class PomodoroSettingsRequest {
        - int workDurationMinutes
        - int shortBreakDurationMinutes
        - int longBreakDurationMinutes
        - int cyclesBeforeLongBreak
    }

    class PomodoroConfigResponse {
        - int workDurationMinutes
        - int shortBreakDurationMinutes
        - int longBreakDurationMinutes
        - int cyclesBeforeLongBreak
        - TypeCycle typeCycle
        - boolean active
    }

    class HeroCampDto {
        - Long id
        - String name
        - String heroClass
        - int level
        - int life
        - int lifeMax
        - int armor
        - boolean stun
        - boolean poisoned
        - boolean inActivateTeam
    }

    class CombatStateResponse {
        - CombatStatus status
        - ZoneType currentZone
        - Integer currentStage
        - List~FighterStateDto~ heroes
        - List~FighterStateDto~ beasts
        - List~String~ combatLogs
    }

    class FighterStateDto {
        - Long id
        - String name
        - String type
        - String fighterClass
        - int currentLife
        - int maxLife
        - int armor
        - boolean isStunned
        - boolean isPoisoned
        - boolean isAlive
    }

    class BestiaryResponse {
        - Long id
        - String name
        - String zone
        - String description
        - String photo
        - String team
    }

    class FallenHeroResponse {
        - Long id
        - String name
        - String heroClass
        - Integer level
        - String deathReason
        - String fallenDate
    }

    TaskRequest <|-- TaskResponse
    PomodoroSettingsRequest <|-- PomodoroConfigResponse
    CombatStateResponse "1" --> "*" FighterStateDto
```

### Diagrama de Mappers

```mermaid
graph LR
    subgraph Entities["Entities"]
        Task["Task Entity"]
        Pomodoro["PomodoroConfiguration"]
        Bestiary["Bestiary Entity"]
    end

    subgraph Mappers["Mappers"]
        TM["TaskMapper<br/>toDto"]
        PM["PomodoroMapper<br/>toDto"]
        BM["BestiaryMapper<br/>toDto"]
    end

    subgraph DTOs["Response DTOs"]
        TR["TaskResponse"]
        PR["PomodoroConfigResponse"]
        BR["BestiaryResponse"]
    end

    Task -->|TaskMapper.toDto| TM
    Pomodoro -->|PomodoroMapper.toDto| PM
    Bestiary -->|BestiaryMapper.toDto| BM

    TM --> TR
    PM --> PR
    BM --> BR
```

### Resumen de Endpoints API

```mermaid
graph TB
    subgraph Tasks["📋 Tareas"]
        T1["GET /api/tareas"]
        T2["POST /api/tareas"]
        T3["PATCH /api/tareas/{id}"]
        T4["POST /api/tareas/borrar"]
    end

    subgraph Heroes["🗡️ Héroes"]
        H1["GET /api/heroes/activos"]
        H2["GET /api/heroes/todos"]
        H3["POST /api/heroes/toggle-active/{id}"]
    end

    subgraph Pomodoro["⏱️ Pomodoro"]
        P1["GET /api/pomodoro/config"]
        P2["PUT /api/pomodoro/settings"]
        P3["PUT /api/pomodoro/state"]
        P4["POST /api/pomodoro/finish"]
    end

    subgraph Combat["⚔️ Combate"]
        C1["POST /api/combat/execute-round"]
        C2["GET /api/combat/state"]
        C3["GET /api/combat/cementerio"]
    end

    subgraph Tavern["🏆 Taberna"]
        Ta1["GET /api/tavern/offers"]
        Ta2["POST /api/tavern/recruit"]
        Ta3["DELETE /api/tavern/dismiss/{heroId}"]
    end

    subgraph World["🌍 Mundo"]
        W1["POST /api/world/travel"]
        W2["POST /api/world/retreat"]
    end

    subgraph Bestiary["📚 Bestiario"]
        B1["GET /api/bestiario"]
        B2["GET /api/bestiario/bando/{team}"]
    end

    subgraph Profile["👤 Perfil"]
        Pr1["PUT /api/auth/profile"]
        Pr2["PUT /api/auth/password"]
    end

    style Tasks fill:#e1f5ff
    style Heroes fill:#f3e5f5
    style Pomodoro fill:#fff3e0
    style Combat fill:#ffebee
    style Tavern fill:#e8f5e9
    style World fill:#f1f8e9
    style Bestiary fill:#fce4ec
    style Profile fill:#e0f2f1
```

---

## 🗄️ Diagrama de Base de Datos (JPA Entity-Relational)

### Esquema Relacional Completo

```mermaid
erDiagram
    USUARIOS ||--o{ TAREAS : crea
    USUARIOS ||--o{ PERSONS : posee
    USUARIOS ||--o{ GRAVEYARD : registra
    USUARIOS ||--|| POMODORO_CONFIGURATIONS : configura
    USUARIOS ||--|| WORLD_PROGRESS : avanza
    
    TAREAS {
        BIGINT id PK
        VARCHAR name
        TEXT description
        DATE date
        BOOLEAN completed
        VARCHAR user_username FK
    }
    
    USUARIOS {
        VARCHAR username PK
        VARCHAR password
        VARCHAR email
        VARCHAR masterName
    }
    
    PERSONS {
        BIGINT id PK
        VARCHAR name
        INT life
        INT lifeMax
        INT armor
        INT totalArmor
        INT level
        BOOLEAN state
        BOOLEAN stun
        INT timeStun
        BOOLEAN poisoned
        INT poisonTurns
        VARCHAR person_type "DISCRIMINATOR"
        VARCHAR user_username FK
    }
    
    POMODORO_CONFIGURATIONS {
        BIGINT id PK
        INT workDurationMinutes
        INT shortBreakDurationMinutes
        INT longBreakDurationMinutes
        INT cyclesBeforeLongBreak
        VARCHAR typeCycle "ENUM: WORK, BREAK, LONG_BREAK"
        BOOLEAN active
        VARCHAR user_username FK
    }
    
    WORLD_PROGRESS {
        BIGINT id PK
        VARCHAR currentZone "ENUM: INITIAL, FOREST, LAVA, INFINITE"
        INT currentStage
        VARCHAR user_username FK
    }
    
    GRAVEYARD {
        BIGINT id PK
        VARCHAR name
        VARCHAR heroClass
        INT level
        VARCHAR deathReason
        DATETIME fallenAt
        VARCHAR user_username FK
    }
    
    BESTIARY {
        BIGINT id PK
        VARCHAR name
        VARCHAR zone
        TEXT description
        VARCHAR photo
        VARCHAR team "hero o beast"
    }
```

### Descripción Detallada de Tablas y Relaciones

```mermaid
graph TB
    subgraph Core["📌 Tabla Central: USUARIOS (usuarios)"]
        USU["<b>USUARIOS</b><br/>---<br/>username VARCHAR PK<br/>password VARCHAR<br/>email VARCHAR<br/>masterName VARCHAR"]
    end

    subgraph Personajes["🗡️ Tabla de Personajes: PERSONS (persons)"]
        PER["<b>PERSONS</b><br/>---<br/>id BIGINT PK<br/>name VARCHAR<br/>life INT (0-200)<br/>lifeMax INT<br/>armor INT<br/>totalArmor INT<br/>level INT<br/>state BOOLEAN (vivo/muerto)<br/>stun BOOLEAN<br/>timeStun INT<br/>poisoned BOOLEAN<br/>poisonTurns INT<br/>user_username VARCHAR FK<br/>person_type VARCHAR<br/>(Discriminador: Warrior, Wizard, etc)"]
    end

    subgraph Tareas["📋 Tabla de Tareas: TAREAS (tareas)"]
        TAR["<b>TAREAS</b><br/>---<br/>id BIGINT PK<br/>name VARCHAR<br/>description TEXT<br/>date DATE<br/>completed BOOLEAN<br/>user_username VARCHAR FK"]
    end

    subgraph Pomodoro["⏱️ Tabla Pomodoro: POMODORO_CONFIGURATIONS"]
        POM["<b>POMODORO_CONFIGURATIONS</b><br/>---<br/>id BIGINT PK<br/>workDurationMinutes INT 25<br/>shortBreakDurationMinutes INT 5<br/>longBreakDurationMinutes INT 15<br/>cyclesBeforeLongBreak INT 4<br/>typeCycle VARCHAR<br/>(WORK|BREAK|LONG_BREAK)<br/>active BOOLEAN<br/>user_username VARCHAR FK"]
    end

    subgraph Mundo["🌍 Tabla Mundo: WORLD_PROGRESS"]
        MUN["<b>WORLD_PROGRESS</b><br/>---<br/>id BIGINT PK<br/>currentZone VARCHAR<br/>(INITIAL|FOREST|LAVA|INFINITE)<br/>currentStage INT 1-10<br/>user_username VARCHAR FK"]
    end

    subgraph Cementerio["⚰️ Tabla Cementerio: GRAVEYARD"]
        GRA["<b>GRAVEYARD</b><br/>---<br/>id BIGINT PK<br/>name VARCHAR<br/>heroClass VARCHAR<br/>level INT<br/>deathReason VARCHAR<br/>fallenAt DATETIME<br/>user_username VARCHAR FK"]
    end

    subgraph Referencias["📚 Tabla Referencia: BESTIARY"]
        BES["<b>BESTIARY</b><br/>---<br/>id BIGINT PK<br/>name VARCHAR<br/>zone VARCHAR<br/>description TEXT<br/>photo VARCHAR URL<br/>team VARCHAR<br/>(hero|beast)"]
    end

    USU -->|1:N| TAR
    USU -->|1:N| PER
    USU -->|1:1| POM
    USU -->|1:1| MUN
    USU -->|1:N| GRA

    style Core fill:#e3f2fd
    style Personajes fill:#f3e5f5
    style Tareas fill:#e8f5e9
    style Pomodoro fill:#fff3e0
    style Mundo fill:#f1f8e9
    style Cementerio fill:#ffebee
    style Referencias fill:#fce4ec
```

### Definiciones SQL Generadas por JPA

```sql
-- Tabla de Usuarios
CREATE TABLE usuarios (
    username VARCHAR(255) PRIMARY KEY,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    master_name VARCHAR(255)
);

-- Tabla de Personajes (Estrategia SINGLE_TABLE con discriminador)
CREATE TABLE persons (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    life INT NOT NULL,
    life_max INT NOT NULL,
    armor INT NOT NULL,
    total_armor INT NOT NULL,
    level INT DEFAULT 1,
    state BOOLEAN DEFAULT true,
    stun BOOLEAN DEFAULT false,
    time_stun INT DEFAULT 0,
    poisoned BOOLEAN DEFAULT false,
    poison_turns INT DEFAULT 0,
    user_username VARCHAR(255) NOT NULL,
    person_type VARCHAR(31) NOT NULL,
    FOREIGN KEY (user_username) REFERENCES usuarios(username),
    INDEX idx_user_person (user_username),
    INDEX idx_person_type (person_type)
);

-- Tabla de Tareas
CREATE TABLE tareas (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    date DATE,
    completed BOOLEAN DEFAULT false,
    user_username VARCHAR(255) NOT NULL,
    FOREIGN KEY (user_username) REFERENCES usuarios(username),
    INDEX idx_user_task (user_username),
    INDEX idx_task_date (date)
);

-- Tabla de Configuración Pomodoro
CREATE TABLE pomodoro_configurations (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    work_duration_minutes INT DEFAULT 25,
    short_break_duration_minutes INT DEFAULT 5,
    long_break_duration_minutes INT DEFAULT 15,
    cycles_before_long_break INT DEFAULT 4,
    type_cycle VARCHAR(50) DEFAULT 'WORK',
    active BOOLEAN DEFAULT true,
    user_username VARCHAR(255) NOT NULL UNIQUE,
    FOREIGN KEY (user_username) REFERENCES usuarios(username)
);

-- Tabla de Progreso del Mundo
CREATE TABLE world_progress (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    current_zone VARCHAR(50) DEFAULT 'INITIAL',
    current_stage INT DEFAULT 1,
    user_username VARCHAR(255) NOT NULL UNIQUE,
    FOREIGN KEY (user_username) REFERENCES usuarios(username)
);

-- Tabla de Héroes Caídos (Cementerio)
CREATE TABLE graveyard (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    hero_class VARCHAR(255),
    level INT,
    death_reason VARCHAR(500),
    fallen_at DATETIME,
    user_username VARCHAR(255) NOT NULL,
    FOREIGN KEY (user_username) REFERENCES usuarios(username),
    INDEX idx_user_graveyard (user_username),
    INDEX idx_fallen_date (fallen_at)
);

-- Tabla de Bestiario (Referencia de datos)
CREATE TABLE bestiary (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL UNIQUE,
    zone VARCHAR(255),
    description TEXT,
    photo VARCHAR(500),
    team VARCHAR(50)
);

-- Índices adicionales para optimización
CREATE INDEX idx_person_alive ON persons(state);
CREATE INDEX idx_person_user_active ON persons(user_username, state);
CREATE INDEX idx_task_completed ON tareas(completed);
CREATE INDEX idx_world_zone ON world_progress(current_zone);
```

### Relaciones y Constraints

```mermaid
graph TD
    subgraph Relations["Relaciones entre Tablas"]
        R1["<b>USUARIOS → PERSONS</b><br/>Tipo: 1:N<br/>user_username → personas de un usuario<br/>Cascade Delete: Si"]
        R2["<b>USUARIOS → TAREAS</b><br/>Tipo: 1:N<br/>Múltiples tareas por usuario<br/>Cascade Delete: Si"]
        R3["<b>USUARIOS → POMODORO_CONFIGURATIONS</b><br/>Tipo: 1:1<br/>Una configuración por usuario<br/>Unique: Si"]
        R4["<b>USUARIOS → WORLD_PROGRESS</b><br/>Tipo: 1:1<br/>Un progreso por usuario<br/>Unique: Si"]
        R5["<b>USUARIOS → GRAVEYARD</b><br/>Tipo: 1:N<br/>Histórico de caídas<br/>Cascade Delete: Si"]
        R6["<b>BESTIARY</b><br/>Tipo: Referencia<br/>Tabla independiente de datos maestros<br/>No tiene FK"]
    end

    subgraph Constraints["Restricciones"]
        C1["NOT NULL en:<br/>- persons.name<br/>- persons.life, lifeMax<br/>- tareas.name<br/>- bestiary.name"]
        C2["UNIQUE en:<br/>- usuarios.username PK<br/>- pomodoro_configurations.user_username<br/>- world_progress.user_username<br/>- bestiary.name"]
        C3["DEFAULT VALUES:<br/>- persons.level = 1<br/>- persons.state = true<br/>- tareas.completed = false<br/>- pomodoro_configurations.typeCycle = WORK"]
        C4["FOREIGN KEYS:<br/>- Todos apuntan a usuarios.username<br/>- Cascade Delete habilitado<br/>- On Update: CASCADE"]
    end

    style Relations fill:#e3f2fd
    style Constraints fill:#f3e5f5
```

### Vista de Datos por Estrategia de Herencia

```
TABLA: persons (SINGLE_TABLE Inheritance)
┌─────────────┬──────────┬──────────┬─────────────┐
│ Columna     │ Tipo     │ Null     │ Descripción │
├─────────────┼──────────┼──────────┼─────────────┤
│ id          │ BIGINT   │ NOT NULL │ PK          │
│ person_type │ VARCHAR  │ NOT NULL │ Discriminador│
│             │          │          │ 'Warrior'   │
│             │          │          │ 'Wizard'    │
│             │          │          │ 'Cleric'    │
│             │          │          │ 'Elf'       │
│             │          │          │ 'Dwarf'     │
│             │          │          │ 'Goblins'   │
│             │          │          │ 'Naga'      │
│             │          │          │ 'Orcus'     │
│             │          │          │ 'Sorcerer'  │
├─────────────┼──────────┼──────────┼─────────────┤
│ Atributos comunes a todos los personajes   │
├─────────────┼──────────┼──────────┼─────────────┤
│ name        │ VARCHAR  │ NOT NULL │ Nombre      │
│ life        │ INT      │ NOT NULL │ Vida actual │
│ life_max    │ INT      │ NOT NULL │ Vida máxima │
│ armor       │ INT      │ NOT NULL │ Armadura    │
│ total_armor │ INT      │ NOT NULL │ Armadura max│
│ level       │ INT      │ NULL     │ Nivel       │
│ state       │ BOOLEAN  │ NOT NULL │ Vivo/Muerto │
│ stun        │ BOOLEAN  │ NOT NULL │ Aturdido    │
│ time_stun   │ INT      │ NULL     │ Duración    │
│ poisoned    │ BOOLEAN  │ NOT NULL │ Envenenado  │
│ poison_turns│ INT      │ NULL     │ Duración    │
└─────────────┴──────────┴──────────┴─────────────┘
```

### Volumen Estimado de Datos

```mermaid
pie title "Distribución de Personajes por Tipo"
    "Warrior" : 25
    "Wizard" : 15
    "Cleric" : 15
    "Elf" : 10
    "Dwarf" : 10
    "Goblins" : 15
    "Naga" : 5
    "Orcus" : 3
    "Sorcerer" : 2
```

