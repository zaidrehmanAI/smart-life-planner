# Smart Life Planner – Pakistan Trip Planner & Monthly Budget Manager

A menu-driven Python 3.10+ application with two integrated modules:

1. **Pakistan Trip Planner** – plans trips from a budget, destination, travellers, days/nights and preferences, explains shortages, and calculates alternatives.
2. **Monthly Budget Manager** – tracks planned vs actual spending, savings and overspending for household or personal budgets.

Both modules validate inputs, persist data in JSON, and produce professional **reportlab** PDF reports **only after the user confirms** a plan or budget. A Pytest suite covers calculations, boundaries and file handling.

> **Disclaimer:** all destination costs in `data/destinations.json` are **estimates**, not guaranteed market prices.

---

## Table of Contents
1. [Problem Statement](#1-problem-statement)
2. [Features](#2-features)
3. [System Diagrams](#3-system-diagrams)
4. [Folder Structure](#4-folder-structure)
5. [Python Concepts Used](#5-python-concepts-used)
6. [Collections Used and Why](#6-collections-used-and-why)
7. [Calculation Assumptions](#7-calculation-assumptions)
8. [Installation and Execution](#8-installation-and-execution)
9. [Testing](#9-testing)
10. [PDF Generation](#10-pdf-generation)
11. [Developer Configuration](#11-developer-configuration)
12. [Sample Outputs](#12-sample-outputs)

---

## 1. Problem Statement
Planning a trip in Pakistan or a monthly budget is usually done by guesswork. People do not know *why* a trip is unaffordable, what the cheapest fix is, or whether their month's spending is under control. Smart Life Planner calculates costs precisely, classifies feasibility, **dynamically** computes realistic alternatives, tracks spending, and produces a shareable PDF.

## 2. Features
**Trip Planner:** 9+ destinations, separate days and nights (zero-night trips supported), room calculation by capacity, emergency allowance, feasibility classification, five optimization strategies plus ranking, safe modification with confirm/cancel, day-wise itinerary, PDF report.

**Budget Manager:** Home & Kitchen and Personal Finance templates, custom categories, add/update/remove categories and expenses, totals, remaining balance, category and overall overspending, savings and savings %, report and PDF.

**Platform:** JSON persistence, corrupted-file recovery, `deque` activity history, unique PDF filenames, developer footer on every PDF page.

---

## 3. System Diagrams

### 3.1 Layered Architecture
The app is split into layers so that data storage, business logic, and the user interface stay separate.

```mermaid
flowchart TB
    subgraph UI["Presentation Layer"]
        MAIN["main.py<br/>SmartLifePlanner (menus, input loops)"]
    end

    subgraph SVC["Service / Business Logic Layer"]
        TP["TripPlanner"]
        TC["TripCostCalculator"]
        FC["TripFeasibilityChecker"]
        TO["TripOptimizer"]
        BM["MonthlyBudgetManager"]
        RG["ReportGenerator"]
    end

    subgraph MOD["Model Layer"]
        DEST["Destination"]
        TRIP["Trip / TripPlan"]
        EXP["Expense"]
        BUD["Budget"]
    end

    subgraph UTL["Utilities Layer"]
        VAL["validators.py"]
        CALC["calculations.py"]
        DM["DataManager"]
    end

    subgraph OUT["Output / Storage"]
        PDF["PDFReportGenerator<br/>(reportlab)"]
        JSON[("JSON files<br/>data/ and config/")]
        REP[("reports/*.pdf")]
    end

    MAIN --> TP & BM & RG
    TP --> TC & FC & TO
    TO --> TC & FC
    TC --> CALC
    TP & BM --> VAL
    TP & BM & RG --> DM
    TP --> DEST & TRIP
    BM --> EXP & BUD
    DM <--> JSON
    RG --> PDF --> REP
    PDF --> JSON
```

### 3.2 Main Menu Flow
```mermaid
flowchart TD
    START([Start]) --> LOAD["Load data: destinations, trips, budgets, developer config"]
    LOAD --> MENU{"Main Menu"}
    MENU -->|1| TRIP["Pakistan Trip Planner submenu"]
    MENU -->|2| BUDGET["Monthly Budget Manager submenu"]
    MENU -->|3| REPORTS["View Previous Reports"]
    MENU -->|4| DEV["Developer Information"]
    MENU -->|5| EXIT["Save data and exit"]
    MENU -->|"Invalid input"| ERR["Show error message"]
    ERR --> MENU
    TRIP --> MENU
    BUDGET --> MENU
    REPORTS --> MENU
    DEV --> MENU
    EXIT --> END([End])
```

### 3.3 Submenu Structure
```mermaid
flowchart LR
    ROOT["Main Menu"] --> T["1. Trip Planner"]
    ROOT --> B["2. Budget Manager"]
    ROOT --> R["3. Previous Reports"]
    ROOT --> D["4. Developer Info"]
    ROOT --> X["5. Exit"]

    T --> T1["Create new trip plan"]
    T --> T2["View current plan and feasibility"]
    T --> T3["Modify plan"]
    T --> T4["View alternatives"]
    T --> T5["View itinerary"]
    T --> T6["Confirm and save plan"]
    T --> T7["Generate PDF"]
    T --> T8["Back"]

    B --> B1["Create monthly budget"]
    B --> B2["Manage categories"]
    B --> B3["Manage expenses"]
    B --> B4["View summary and overspending"]
    B --> B5["Confirm, save, PDF"]
    B --> B6["Load saved budget"]
    B --> B7["Back"]
```

### 3.4 Class Diagram – Trip Module
```mermaid
classDiagram
    class Destination {
        -str name
        -str region
        -str category
        -int transport_per_person
        -int room_cost_per_night
        -int food_per_person_day
        -int activities_cost
        -int misc_cost
        -int room_capacity
        -set travel_categories
        -set accommodation_types
        +from_dict(data) Destination
        +to_dict() dict
        +is_valid() bool
        +supports(category, accommodation) bool
    }

    class Trip {
        -Destination destination
        -str departure_city
        -int travellers
        -int days
        -int nights
        -int budget
        -str travel_category
        -str transport_pref
        -str accommodation_pref
        +to_dict() dict
        +copy_with(**changes) Trip
    }

    class CostBreakdown {
        <<namedtuple>>
        transport
        rooms
        accommodation
        food
        activities
        misc
        subtotal
        emergency
        total
        per_person
    }

    class TripCostCalculator {
        -float emergency_rate
        +calculate(trip) CostBreakdown
        +rooms_required(travellers, capacity) int
    }

    class TripFeasibilityChecker {
        +check(total, budget) str
        +difference(total, budget) int
        +is_affordable(total, budget) bool
    }

    class TripOptimizer {
        -TripCostCalculator calculator
        -TripFeasibilityChecker checker
        +min_budget_needed(trip) int
        +max_travellers(trip) int
        +feasible_durations(trip) list
        +alternative_destinations(trip) list
        +adjust_preferences(trip) list
        +rank(options) list
    }

    class TripPlanner {
        -dict destinations
        -Trip confirmed_plan
        -Trip draft_plan
        -deque history
        +create_plan(inputs) Trip
        +propose_change(**changes) Trip
        +confirm_change() void
        +cancel_change() void
        +generate_itinerary() list
        +save_confirmed() void
    }

    Trip "1" --> "1" Destination
    TripCostCalculator ..> Trip : reads
    TripCostCalculator ..> CostBreakdown : returns
    TripFeasibilityChecker ..> CostBreakdown : classifies
    TripOptimizer o-- TripCostCalculator
    TripOptimizer o-- TripFeasibilityChecker
    TripPlanner o-- TripCostCalculator
    TripPlanner o-- TripFeasibilityChecker
    TripPlanner o-- TripOptimizer
    TripPlanner "1" o-- "*" Destination
    TripPlanner "1" o-- "0..2" Trip : confirmed and draft
```

### 3.5 Class Diagram – Budget, Reports and PDF
```mermaid
classDiagram
    class Expense {
        -int expense_id
        -str category
        -float amount
        -str description
        -date expense_date
        +to_dict() dict
        +from_dict(data) Expense
    }

    class Budget {
        -str month
        -str budget_type
        -float total_available
        -dict planned
        -list expenses
        +add_category(name, planned) void
        +update_category(name, planned) void
        +remove_category(name) void
        +total_planned() float
        +total_actual() float
        +remaining() float
        +savings() float
        +savings_percent() float
        +unallocated() float
        +overspent_categories() list
    }

    class HomeKitchenBudget {
        +DEFAULT_CATEGORIES
    }
    class PersonalFinanceBudget {
        +DEFAULT_CATEGORIES
    }

    class MonthlyBudgetManager {
        -dict budgets
        -deque recent_activity
        +create_budget(month, type, total) Budget
        +add_expense(...) Expense
        +update_expense(id, ...) void
        +delete_expense(id) void
        +category_report() dict
        +save() void
        +load() void
    }

    class ReportGenerator {
        +trip_summary(plan, breakdown) dict
        +budget_summary(budget) dict
        +new_report_id() str
        +record_report(path) void
    }

    class PDFReportGenerator {
        -dict developer_info
        -Path reports_dir
        +generate_trip_pdf(summary) Path
        +generate_budget_pdf(summary) Path
        -unique_filename(prefix) Path
        -draw_footer(canvas, doc) void
    }

    class DataManager {
        +load_json(path, default) object
        +save_json(path, data) bool
        +ensure_dir(path) void
        +load_developer_config() dict
    }

    class SmartLifePlanner {
        +run() void
        -trip_menu() void
        -budget_menu() void
        -reports_menu() void
        -developer_info() void
    }

    Budget <|-- HomeKitchenBudget
    Budget <|-- PersonalFinanceBudget
    Budget "1" o-- "*" Expense
    MonthlyBudgetManager "1" o-- "*" Budget
    ReportGenerator ..> Budget
    ReportGenerator --> PDFReportGenerator
    PDFReportGenerator ..> DataManager
    MonthlyBudgetManager ..> DataManager
    SmartLifePlanner o-- MonthlyBudgetManager
    SmartLifePlanner o-- ReportGenerator
```

### 3.6 Trip Planner Workflow
```mermaid
flowchart TD
    A([Create trip plan]) --> B["Enter budget"]
    B --> V1{"Valid positive number?"}
    V1 -->|No| B
    V1 -->|Yes| C["Enter travellers"]
    C --> V2{"Integer between 1 and MAX_TRAVELLERS?"}
    V2 -->|No| C
    V2 -->|Yes| D["Enter days and nights"]
    D --> V3{"days >= 1, 0 <= nights <= days?"}
    V3 -->|No| D
    V3 -->|Yes| E["Choose departure city, category, preferences, destination or type"]
    E --> V4{"Destination known and cost data valid?"}
    V4 -->|No| E
    V4 -->|Yes| F["TripCostCalculator.calculate"]
    F --> G["TripFeasibilityChecker.check"]
    G --> H{"Status"}
    H -->|"Within or Exactly Within"| I["Show breakdown, remaining budget"]
    H -->|"Over Budget"| J["Show shortage and TripOptimizer alternatives"]
    I --> K{"Confirm plan?"}
    J --> L{"Modify plan?"}
    L -->|Yes| M["Dynamic modification flow"]
    L -->|No| K
    M --> F
    K -->|Yes| N["Save to trips.json, enable PDF"]
    K -->|No| O["Keep as draft, no PDF"]
    N --> P([Back to submenu])
    O --> P
```

### 3.7 Cost Calculation Pipeline
```mermaid
flowchart LR
    IN["Trip inputs"] --> T["Transport<br/>cost_pp x travellers"]
    IN --> R["Rooms<br/>ceil(travellers / capacity)"]
    R --> ACC["Accommodation<br/>room_cost x rooms x nights"]
    IN --> FOOD["Food<br/>food_pp_day x travellers x days"]
    IN --> ACT["Activities + Misc"]
    T --> SUB(("Subtotal"))
    ACC --> SUB
    FOOD --> SUB
    ACT --> SUB
    SUB --> EM["Emergency allowance<br/>subtotal x rate"]
    SUB --> TOT(("TOTAL"))
    EM --> TOT
    TOT --> PP["Cost per person<br/>total / travellers"]
    TOT --> CMP["Budget - total"]
    NIGHTS{"nights = 0?"} -.->|"accommodation = 0"| ACC
```

### 3.8 Feasibility Classification
```mermaid
flowchart TD
    S([Total estimated cost incl. emergency]) --> C{"Compare with budget"}
    C -->|"total < budget"| W["WITHIN BUDGET<br/>remaining = budget - total"]
    C -->|"total == budget"| E["EXACTLY WITHIN BUDGET<br/>remaining = 0"]
    C -->|"total > budget"| O["OVER BUDGET<br/>shortage = total - budget"]
    O --> OPT["Run TripOptimizer"]
```

Boundary examples used in tests: budget = total (exact), total - 1 (over by PKR 1), total + 1 (within with PKR 1 left).

### 3.9 Intelligent Optimization Engine
Every alternative is **recalculated through the real calculator** and kept only if `total <= budget`. Nothing is hardcoded.

```mermaid
flowchart TD
    START(["Plan is Over Budget"]) --> SH["Explain shortage"]
    SH --> S1 & S2 & S3 & S4 & S5

    S1["1. Increase budget<br/>needed = total, extra = total - budget"]
    S2["2. Reduce travellers<br/>loop n = travellers-1 down to 1"]
    S3["3. Reduce duration<br/>try days/nights combos"]
    S4["4. Change destination<br/>recalculate every destination"]
    S5["5. Adjust preferences<br/>try cheaper transport and accommodation"]

    S2 --> R2{"Recalculated total <= budget?"}
    S3 --> R3{"Recalculated total <= budget?"}
    S4 --> R4{"Recalculated total <= budget?"}
    S5 --> R5{"Recalculated total <= budget?"}

    R2 -->|Yes| POOL
    R3 -->|Yes| POOL
    R4 -->|Yes| POOL
    R5 -->|Yes| POOL
    R2 -->|No| DROP["Discard"]
    R3 -->|No| DROP
    R4 -->|No| DROP
    R5 -->|No| DROP

    POOL["Pool of feasible plans"] --> RANK["6. Rank by score"]
    S1 --> RANK
    RANK --> TOP["Show ranked list"]
    POOL -->|"empty"| NONE["No feasible alternative:<br/>show minimum budget required"]
```

**Ranking criteria** (documented weights, applied to every feasible plan):

```mermaid
flowchart LR
    A["Affordability"] --> SC(("Score"))
    B["Destination preference match"] --> SC
    C["Travellers accommodated"] --> SC
    D["Days preserved"] --> SC
    E["Remaining budget"] --> SC
    SC --> SORT["Sort descending, tie-break by lower total cost"]
```

### 3.10 Dynamic Modification – Draft vs Confirmed State
A change never touches the confirmed plan until the user explicitly confirms.

```mermaid
stateDiagram-v2
    [*] --> NoPlan
    NoPlan --> Confirmed : create and confirm plan
    Confirmed --> Draft : propose change (one or many parameters)
    Draft --> Draft : propose another change
    Draft --> Recalculated : recalculate costs and feasibility
    Recalculated --> Review : show old vs new
    Review --> Confirmed : user confirms (overwrite and save)
    Review --> Confirmed : user cancels (draft discarded, old plan kept)
    Review --> Confirmed : user exits without confirming (old plan kept)
    Confirmed --> [*] : exit
```

```mermaid
sequenceDiagram
    actor U as User
    participant P as TripPlanner
    participant C as TripCostCalculator
    participant F as TripFeasibilityChecker
    participant D as DataManager

    U->>P: modify(travellers=6, nights=2)
    P->>P: draft = confirmed.copy_with(...)
    P->>C: calculate(draft)
    C-->>P: CostBreakdown
    P->>F: check(total, budget)
    F-->>P: status
    P-->>U: show old vs new comparison
    alt confirm
        U->>P: confirm
        P->>P: confirmed = draft
        P->>D: save_json(trips.json)
        P-->>U: Changes saved
    else cancel or exit
        U->>P: cancel
        P->>P: draft = None
        P-->>U: Previous plan kept
    end
```

### 3.11 Itinerary Generation
```mermaid
flowchart TD
    I(["days, nights, destination"]) --> D1["Day 1: departure from city, travel, arrival"]
    D1 --> Q{"days == 1?"}
    Q -->|Yes| SINGLE["Same-day plan: sightseeing then return"]
    Q -->|No| MID["Middle days: sightseeing, activities, local food"]
    MID --> HN{"nights > 0?"}
    HN -->|Yes| HOTEL["Add hotel check-in and rest each night"]
    HN -->|No| NOHOTEL["No accommodation entries"]
    HOTEL --> LAST
    NOHOTEL --> LAST
    SINGLE --> LAST
    LAST["Final day: check-out if any, return journey"]
    LAST --> OUT["List of day dictionaries"]
```

### 3.12 Monthly Budget Manager Workflow
```mermaid
flowchart TD
    A([Create budget]) --> B["Enter month, total amount, type"]
    B --> V{"Total > 0 and valid month?"}
    V -->|No| B
    V -->|Yes| T{"Budget type"}
    T -->|"Home & Kitchen"| H["Load 11 default categories"]
    T -->|"Personal Finance"| P["Load 11 default categories"]
    H --> PL
    P --> PL
    PL["Set planned amount per category (>= 0), optional custom categories"] --> CH{"Planned > available?"}
    CH -->|Yes| W["Warn: over-allocated, ask to adjust"]
    CH -->|No| MENU
    W --> MENU
    MENU{"Action"}
    MENU --> AC["Add, update, remove category"]
    MENU --> AE["Add expense"]
    MENU --> UE["Update expense by ID"]
    MENU --> DE["Delete expense by ID"]
    MENU --> VE["View all or per category"]
    MENU --> SUM["Summary and overspending"]
    MENU --> CF["Confirm and save"]
    CF --> PDF["Generate PDF"]
```

### 3.13 Budget Calculations
```mermaid
flowchart TD
    TA["Total available"] --> PL
    PLN["Sum of planned categories"] --> PL["Planned total"]
    EXPS["All expenses"] --> ACT["Actual total = sum of amounts"]
    PL --> UNA["Unallocated = available - planned"]
    ACT --> REM["Remaining balance = available - actual"]
    REM --> SAV["Savings = max(0, remaining)"]
    SAV --> SP["Savings % = savings / available x 100"]
    PLN --> CAT["Per category: actual - planned"]
    CAT --> OVR{"actual > planned?"}
    OVR -->|Yes| FLAG["Category overspent"]
    ACT --> OV2{"actual > available?"}
    OV2 -->|Yes| FLAG2["Overall overspending"]
```

### 3.14 Expense Lifecycle
```mermaid
stateDiagram-v2
    [*] --> Validating : add_expense
    Validating --> Rejected : negative, non-numeric, unknown category, duplicate ID
    Rejected --> [*]
    Validating --> Recorded : valid
    Recorded --> Recorded : update_expense (valid ID)
    Recorded --> Deleted : delete_expense (valid ID)
    Deleted --> [*]
    Recorded --> Error : update or delete nonexistent ID
    Error --> Recorded : show message, no change
```

### 3.15 Data Persistence and JSON Schema
```mermaid
erDiagram
    DESTINATIONS {
        string name PK
        string region
        string category
        int transport_per_person
        int room_cost_per_night
        int food_per_person_day
        int activities_cost
        int misc_cost
        int room_capacity
        list travel_categories
        list accommodation_types
    }
    TRIPS {
        string trip_id PK
        string destination FK
        string departure_city
        int travellers
        int days
        int nights
        int budget
        string status
        string confirmed_at
    }
    BUDGETS {
        string budget_id PK
        string month
        string budget_type
        float total_available
        dict planned
    }
    EXPENSES {
        int expense_id PK
        string budget_id FK
        string category
        float amount
        string description
        string date
    }
    REPORTS {
        string report_id PK
        string kind
        string file_path
        string created_at
    }
    DEVELOPER {
        string developer_name
        string github_username
        string email
    }
    DESTINATIONS ||--o{ TRIPS : "chosen for"
    BUDGETS ||--o{ EXPENSES : contains
    TRIPS ||--o| REPORTS : "produces"
    BUDGETS ||--o| REPORTS : "produces"
```

### 3.16 Startup Loading and Corruption Recovery
```mermaid
flowchart TD
    S(["App start"]) --> F{"File exists?"}
    F -->|No| INIT["Create empty default structure"]
    F -->|Yes| R["Read file"]
    R --> E{"Empty file?"}
    E -->|Yes| INIT
    E -->|No| J{"Valid JSON?"}
    J -->|No| BK["Back up corrupted file as .bak, warn user, use defaults"]
    J -->|Yes| SCH{"Schema valid?"}
    SCH -->|No| BK
    SCH -->|Yes| OK["Use loaded data"]
    INIT --> OK
    BK --> OK
    OK --> RUN["Continue running"]
```

### 3.17 PDF Generation Sequence
```mermaid
sequenceDiagram
    actor U as User
    participant A as SmartLifePlanner
    participant R as ReportGenerator
    participant D as DataManager
    participant P as PDFReportGenerator
    participant FS as File System

    U->>A: Generate PDF
    A->>A: Is plan or budget confirmed?
    alt not confirmed
        A-->>U: Error: confirm first (no PDF created)
    else confirmed
        A->>R: build summary
        R-->>A: summary dict with report ID
        A->>D: load_developer_config()
        D-->>A: name, github, email (or safe defaults)
        A->>D: ensure_dir(reports)
        A->>P: generate(summary)
        P->>P: unique filename (timestamp + ID, add suffix if exists)
        P->>P: build tables, itinerary, footer on every page
        P->>FS: write PDF
        alt write fails
            P-->>A: raise PDFGenerationError
            A-->>U: Friendly error
        else success
            P-->>A: file path
            A->>R: record_report(path)
            R->>D: save reports reference
            A-->>U: PDF saved at path
        end
    end
```

### 3.18 PDF Page Layout
```mermaid
flowchart TB
    subgraph PAGE["Each PDF page"]
        direction TB
        H["Header: Smart Life Planner"]
        T["Title: Pakistan Trip Plan or Monthly Financial Report"]
        M["Meta: date, unique report ID"]
        B1["Section: trip or budget details"]
        B2["Table: cost breakdown or category planned / actual / difference"]
        B3["Totals, remaining or shortage, feasibility or savings"]
        B4["Day-wise itinerary or overspending list"]
        FT["Footer: developer name, GitHub, email, page number"]
        H --> T --> M --> B1 --> B2 --> B3 --> B4 --> FT
    end
```

### 3.19 Input Validation and Error Handling
```mermaid
flowchart TD
    IN(["User input"]) --> STR["strip whitespace"]
    STR --> EMP{"Empty?"}
    EMP -->|Yes| ERR
    EMP -->|No| TYPE{"Numeric parse OK?"}
    TYPE -->|No| ERR
    TYPE -->|Yes| RNG{"In allowed range?<br/>(>0, limits, nights <= days)"}
    RNG -->|No| ERR
    RNG -->|Yes| BIZ{"Business rule OK?<br/>(known destination, no duplicate ID,<br/>valid category)"}
    BIZ -->|No| ERR
    BIZ -->|Yes| ACC(["Accept value"])
    ERR["Raise ValidationError"] --> MSG["Show clear message"]
    MSG --> RETRY["Re-prompt, app never crashes"]
```

### 3.20 Edge-Case Coverage Map
```mermaid
mindmap
  root((Edge Cases))
    Input
      Empty or alphabetic
      Zero or negative
      Nights greater than days
      Max travellers and duration
      Invalid menu option
    Trip finance
      Exact budget
      PKR 1 below or above
      One traveller unaffordable
      Emergency tips over budget
      Multiple rooms
      Zero nights
      Bad cost data
    Adjustments
      Repeated changes
      Multi-parameter change
      Cancel
      Confirm
      Exit unconfirmed
    Monthly budget
      Zero or negative total
      Planned exceeds available
      Duplicate category or ID
      Missing or nonexistent ID
      No expenses
      Zero savings
    Files and PDF
      Missing or empty JSON
      Corrupted JSON
      Missing reports folder
      PDF failure
      Duplicate filename
      PDF before confirmation
```

### 3.21 Collections Usage Map
```mermaid
flowchart LR
    subgraph C["collections module"]
        CT["Counter"]
        DD["defaultdict"]
        DQ["deque(maxlen)"]
        NT["namedtuple"]
    end
    CT --> U1["Expense totals by category (MonthlyBudgetManager)"]
    DD --> U2["Group expenses by category (Budget)"]
    DQ --> U3["Recent activity history (Planner and Manager)"]
    NT --> U4["CostBreakdown and ranked-option records"]
```

### 3.22 Pytest Test Map
```mermaid
flowchart LR
    subgraph SRC["Source modules"]
        S1["trip_planner"]
        S2["trip_calculator"]
        S3["feasibility_checker"]
        S4["trip_optimizer"]
        S5["budget_manager"]
        S6["validators"]
        S7["data_manager"]
        S8["pdf_generator"]
    end
    subgraph TST["tests/"]
        T1["test_trip_planner.py"]
        T2["test_trip_calculator.py"]
        T3["test_feasibility_checker.py"]
        T4["test_trip_optimizer.py"]
        T5["test_budget_manager.py"]
        T6["test_validators.py"]
        T7["test_data_manager.py"]
        T8["test_pdf_generator.py"]
    end
    S1 --- T1
    S2 --- T2
    S3 --- T3
    S4 --- T4
    S5 --- T5
    S6 --- T6
    S7 --- T7
    S8 --- T8
    FX["Fixtures, parametrize, tmp_path"] -.-> TST
```

### 3.23 Development Timeline (suggested meaningful commits)
```mermaid
gitGraph
    commit id: "Init repo, structure, .gitignore"
    commit id: "Add destinations.json and Destination model"
    commit id: "Validators and calculations utils"
    commit id: "Trip cost calculator"
    commit id: "Feasibility checker"
    commit id: "Trip optimizer"
    commit id: "Dynamic modification with confirm/cancel"
    commit id: "Itinerary generator"
    commit id: "Budget models and manager"
    commit id: "Data manager and persistence"
    commit id: "PDF generator with developer footer"
    commit id: "Main menu integration"
    commit id: "Pytest suite"
    commit id: "README and sample outputs"
```

---

## 4. Folder Structure
```text
python-smart-life-planner/
|-- main.py
|-- config/
|   |-- developer.json
|-- models/
|   |-- __init__.py
|   |-- destination.py
|   |-- expense.py
|   |-- trip.py
|   |-- budget.py
|-- services/
|   |-- __init__.py
|   |-- trip_planner.py
|   |-- trip_calculator.py
|   |-- feasibility_checker.py
|   |-- trip_optimizer.py
|   |-- budget_manager.py
|   |-- report_generator.py
|-- utils/
|   |-- __init__.py
|   |-- validators.py
|   |-- calculations.py
|   |-- data_manager.py
|-- pdf/
|   |-- __init__.py
|   |-- pdf_generator.py
|-- data/
|   |-- destinations.json
|   |-- trips.json
|   |-- budgets.json
|-- reports/
|   |-- .gitkeep
|-- tests/
|   |-- __init__.py
|   |-- test_trip_planner.py
|   |-- test_trip_calculator.py
|   |-- test_feasibility_checker.py
|   |-- test_trip_optimizer.py
|   |-- test_budget_manager.py
|   |-- test_validators.py
|   |-- test_data_manager.py
|   |-- test_pdf_generator.py
|-- docs/diagrams/        (Mermaid sources of the diagrams above)
|-- requirements.txt
|-- .gitignore
|-- README.md
```

## 5. Python Concepts Used
| Concept | Where used |
|---|---|
| Variables and data types | Costs (int/float), flags, strings throughout |
| Conditions and loops | Menus, validation loops, optimizer search loops |
| Functions | `calculations.py`, `validators.py` reusable helpers |
| String handling and formatting | PKR formatting (`f"PKR {x:,.0f}"`), report text |
| Lists, dicts, sets, tuples | Destination lists, planned amounts, category sets, `(days, nights)` tuples |
| Comprehensions | Filtering affordable destinations, category totals |
| File handling | JSON read/write, reports directory creation |
| Exception handling | Custom `ValidationError`, `PDFGenerationError`, JSON decode handling |
| OOP | Encapsulation (private attrs, properties), inheritance (`Budget` subclasses) |
| collections module | `Counter`, `defaultdict`, `deque`, `namedtuple` |
| Pytest | Fixtures, parametrize, `tmp_path` |

## 6. Collections Used and Why
| Structure | Purpose | Why it fits |
|---|---|---|
| `Counter` | Expense totals by category | Built-in summing and `most_common` |
| `defaultdict(list)` | Group expenses by category | No key-existence checks |
| `deque(maxlen=N)` | Recent activity history | Automatic discard of oldest entries |
| `namedtuple` | `CostBreakdown`, ranked options | Readable immutable records |

## 7. Calculation Assumptions
- Emergency allowance: **10 %** of the subtotal (configurable constant).
- `rooms = ceil(travellers / room_capacity)`; `nights = 0` gives accommodation **0**.
- Food is charged per day (days, not nights).
- Activities and miscellaneous costs are taken from the destination record (per group, as stored in the JSON).
- Maximum travellers: 50. Maximum duration: 30 days. Minimum practical trip: 1 day, 0 nights.
- **All prices are estimates**, not guaranteed market prices.

## 8. Installation and Execution
```bash
git clone https://github.com/<your-username>/python-smart-life-planner.git
cd python-smart-life-planner
python -m venv venv
# Windows: venv\Scripts\activate    Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python main.py
```

## 9. Testing
```bash
pytest -v
pytest --tb=short -q
```
Record your final result here, for example: `XX passed in X.XXs`.

## 10. PDF Generation
1. Create a trip plan or monthly budget.
2. Review it and choose **Confirm**.
3. Choose **Generate PDF**. The file is saved in `reports/` with a unique name.
4. View earlier files from **Main Menu → View Previous Reports**.

## 11. Developer Configuration
Edit `config/developer.json`:
```json
{
  "developer_name": "Your Name",
  "github_username": "your-github-username",
  "email": "your-email@example.com"
}
```
Never store passwords, API keys, or private credentials.

## 12. Sample Outputs
_Add your terminal screenshots and PDF screenshots here after running the app._

```text
(paste terminal output)
```
