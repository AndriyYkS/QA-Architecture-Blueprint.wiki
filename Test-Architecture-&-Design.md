## 1. Architectural Philosophy
The automation framework is built on the principles of Modularity, Scalability, and Separation of Concerns. It is designed to be treated as production-grade software, not just auxiliary scripts.

Key Design Goals:

* Abstraction: Test scripts should be readable descriptions of business behavior, hiding the technical implementation details (locators, waits).
* Maintainability: Changes in the UI should only require updates in one place (Page Objects), not in the test scripts.
* Reliability: Native handling of asynchronous events using Playwright's auto-waiting mechanisms to eliminate flaky "sleeps".

2. Technology Stack

Component | Technology | Rationale
-- | -- | --
Language | Python 3.11+ | Strong typing support (Type Hints), huge ecosystem, and concise syntax.
UI Engine | Playwright | Faster execution, reliable cross-browser support (Chromium, Firefox, WebKit), and better network interception than Selenium.
Test Runner | Pytest | Powerful fixture system for setup/teardown and parallel execution (pytest-xdist).
Reporting | Allure | Comprehensive visualization of test steps, screenshots, and logs.
Linting/Formatting | Ruff / Black | Enforces strict code style and quality standards automatically.

3. The Layered Architecture
We utilize a 4-Layer Architecture to decouple test intent from technical execution.

Layer 1: The Test Layer (/tests)
* Responsibility: Defines what is being tested.
* Content: Test functions utilizing Pytest fixtures.
* Style: Declarative. No locators or complex logic allowed here.
* Example:
```
def test_user_can_checkout(login_page, cart_page):
    login_page.login_as("standard_user")
    cart_page.add_item("Backpack")
    cart_page.checkout()
    assert cart_page.is_order_successful()
```

Layer 2: The Business Logic / Step Layer (Optional but recommended)
* Responsibility: Groups atomic interactions into meaningful business workflows.
* Content: "facades" or service classes.
* Example: CheckoutFlow.complete_purchase_as_guest()

Layer 3: The Page Object Layer (/src/pages)
* Responsibility: Maps UI elements to code and defines interactions.
* Pattern: Page Object Model (POM).
* Rule: A Page Object never makes assertions; it only returns state or other Page Objects.

Layer 4: The Core / Driver Layer (/src/core)
* Responsibility: Wraps the Playwright API, manages browser instances, context contexts, and base configurations.
* Pattern: Factory Pattern for browser creation.

## 4. Key Design Patterns

### 4.1. Fluent Page Object Model
We implement a Fluent Interface design where action methods return self (or the next logical Page Object). This allows for method chaining, improving readability.

Code Example:
```
# Instead of separate lines:
login_page.enter_username("admin")
login_page.enter_password("1234")
login_page.click_login()

# We write:
login_page.enter_username("admin").enter_password("1234").click_login()
```

### 4.2. Dependency Injection (via Pytest Fixtures)
We do not instantiate drivers manually in tests. We use Pytest Fixtures to inject initialized Page Objects and Data into tests. This handles setup (browser open) and teardown (close/screenshot on fail) automatically.

### 4.3. Data Builder Pattern
Instead of large static JSON files, we use dynamic Data Builders (using the Faker library) to generate unique test data for every run. This prevents data collision in parallel execution.

5. Project Directory Structure
A standardized structure ensures easy onboarding for new engineers.
```
├── .github/              # CI/CD workflows (GitHub Actions)
├── config/               # Environment configurations (dev, stage, prod)
├── src/
│   ├── core/             # Driver factory, BasePage, Custom Logger
│   ├── pages/            # Page Objects (Selectors & Actions)
│   ├── components/       # Shared UI components (Header, Footer, Modals)
│   ├── api/              # API Clients for backend testing
│   └── utils/            # Data generators, File helpers
├── tests/
│   ├── ui/               # End-to-End UI tests
│   ├── api/              # API Integration tests
│   └── conftest.py       # Global fixtures
├── requirements.txt      # Project dependencies
├── pytest.ini            # Runner configuration
└── README.md
```

## 6. Configuration Management

We adhere to the 12-Factor App methodology. Configuration is decoupled from code.
* pytest.ini: Default runner settings.
* .env: Secrets (passwords, tokens) – never committed to Git
* .config.yaml: Environment-specific data (Base URLs, Timeouts).

Example Flow: The framework reads ENV variable (e.g., STAGE) $\rightarrow$ Loads config_stage.yaml $\rightarrow$ Injects into Test.

## 7. Execution Strategy & Parallelism

To maintain a fast feedback loop (Target: < 15 mins for full suite), the architecture supports:

* Atomic Tests: Tests do not depend on each other (no shared state).

* Parallel Execution: Using pytest-xdist, we run tests concurrently across multiple worker processes.
```
Bash

pytest -n auto  # Uses all available CPU cores
```
* Browser Context Isolation: Playwright allows creating a fresh "Browser Context" (incognito window) for each test effectively instantly, ensuring cookies/storage do not leak between tests.

## 8. Code Quality Standards (The "Definition of Done" for Code)

Any code merged into this repository must pass:
1. Type Checking: mypy must pass (enforcing strict typing).
1. Linting: ruff or pylint checks for code smells.
1. Formatting: black ensures consistent formatting.
1. Review: Peer review focusing on architectural consistency.