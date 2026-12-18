# Enterprise Jenkins E2E, Security & WCAG 2.1 AA Test Automation Framework

[![Java CI](https://github.com/kavanaghtask1980-max/jenkins-e2e-automation-framework/actions/workflows/e2e-pipeline.yml/badge.svg)](https://github.com/kavanaghtask1980-max/jenkins-e2e-automation-framework/actions/workflows/e2e-pipeline.yml)

A thread-safe **Java 21 + Selenium 4.35 + TestNG** test automation framework engineered around **Page Object Model (POM)**, **hybrid REST API + UI state isolation**, **OWASP security probes**, **Deque Axe-Core WCAG 2.1 AA accessibility gating**, and **parameterized Docker Selenium Grid CI/CD** with MP4 video recording.


## Live Hosted CI Reports (Auto-Published via GitHub Pages)
* **[Live Reports Portal (ExtentReports E2E + Cross-Browser Grid)](https://kavanaghtask1980-max.github.io/jenkins-e2e-automation-framework/)**


## Live Hosted CI Reports (Auto-Published via GitHub Pages)
* **[Live Reports Portal (ExtentReports E2E + Cross-Browser Grid)](https://kavanaghtask1980-max.github.io/jenkins-e2e-automation-framework/)**

---

## Core Architectural Highlights

* **Thread-Safe Parallel Execution (`DriverFactory` + `ThreadLocal<WebDriver>`):** Executes concurrent cross-browser suites across **Chrome, Edge, and Firefox** on Docker Selenium Grid or local desktop/headless modes, featuring leak-proof `ThreadLocal.remove()` teardown and mobile viewport emulation (`-Ddevice`).
* **Constructor-Free Domain Page Objects (`BasePage` + 7 Page Objects):** Co-located `private static final By` locators across `LoginPage`, `DashboardPage`, `NewItemPage`, `JobConfigPage`, `BuildPage`, `ManageJenkinsPage`, and `UserProfilePage`. Encapsulates DOM/AJAX synchronization, stale-element auto-recovery, and contextual timeout diagnostics.
* **100% Self-Contained & Environment-Portable (`57 Automated Tests`):** Zero global wipes or shared pre-seeded fixtures. Every test provisions collision-proof ephemeral resources (`uniqueJobName`) and cleans up via `JenkinsApiClient` inside `finally` blocks—safe to run against local, Docker CI, QA, or Staging instances.
* **Layered Configuration & Secret Precedence (`ConfigManager`):** Resolves settings in strict order: `CLI (-D flag)` > `OS Environment Variable` > gitignored `secrets.properties` > `<env>.properties` > global `env.properties`.
* **Standalone WCAG 2.1 AA Accessibility Compliance Suite (`-Pa11y`):** Integrates **Deque Axe-Core** to audit WCAG 2.1 AA rules, semantic landmarks, keyboard `Tab` progression, form label associations, and 200% zoom horizontal reflow across 10 core screens into an isolated report (`reports/a11y-compliance/Index.html`).
* **Parameterized 2-Job Cloud CI/CD (`.github/workflows/e2e-pipeline.yml`):**
  * **Job 1 (`full-e2e-pyramid`):** Boots an ephemeral Docker Jenkins SUT with dynamically minted, log-masked API tokens (`::add-mask::`), supports on-demand **Suite, Browser, Mobile Device, and Strict A11y** dropdowns, and runs the full 57-test sequential pyramid (`Smoke` -> `Sanity` -> `Regression`).
  * **Job 2 (`parallel-browser-grid`):** Runs Smoke, Sanity, Accessibility, and stratified negative/UTF-8 sampling simultaneously across **Chrome, Edge, and Firefox** with `.mp4` video capture and ExtentReports artifacts.


## Live Hosted CI Reports (Auto-Published via GitHub Pages)
* **[Live Reports Portal (ExtentReports E2E + Cross-Browser Grid)](https://kavanaghtask1980-max.github.io/jenkins-e2e-automation-framework/)**


## Live Hosted CI Reports (Auto-Published via GitHub Pages)
* **[Live Reports Portal (ExtentReports E2E + Cross-Browser Grid)](https://kavanaghtask1980-max.github.io/jenkins-e2e-automation-framework/)**

---

## Test Pyramid & Coverage Breakdown (57 Tests)

| Tier / Profile | Maven Command | Scope & Risk Coverage |
| :--- | :--- | :--- |
| **Full E2E Pyramid** | `mvn clean test` | Complete 57-test sequential execution (`Smoke` + `Sanity` + `Regression`) |
| **Smoke** | `mvn test -Psmoke` | REST API readiness & authenticated dashboard navigation |
| **Sanity, API & Security** | `mvn test -Psanity` | Global search, Admin & User profile screens, REST API schema contracts, OWASP security probes (XSS, XXE injection, CSRF/401/403 auth boundaries), and 21-case boundary/UTF-8/emoji matrix |
| **Regression** | `mvn test -Pregression` | Freestyle/Pipeline/Folder lifecycle, Copy-From cloning, Parameterized & Cron jobs, Disable/Enable toggles, live Build Console verification, and API-vs-UI concurrency fault tolerance |
| **WCAG 2.1 AA Audit** | `mvn test -Pa11y` | Dedicated 10-screen accessibility compliance audit generating `reports/a11y-compliance/Index.html` |
| **3-Browser Grid** | `mvn test -Pparallel-grid -Dgrid_run=Y` | Concurrent Chrome, Edge, and Firefox execution with stratified random sampling |


## Live Hosted CI Reports (Auto-Published via GitHub Pages)
* **[Live Reports Portal (ExtentReports E2E + Cross-Browser Grid)](https://kavanaghtask1980-max.github.io/jenkins-e2e-automation-framework/)**


## Live Hosted CI Reports (Auto-Published via GitHub Pages)
* **[Live Reports Portal (ExtentReports E2E + Cross-Browser Grid)](https://kavanaghtask1980-max.github.io/jenkins-e2e-automation-framework/)**

---

## Quick Start

### 1. Local Execution (Headless or Headed)
```bash
# Run full 57-test pyramid headless against QA environment
mvn clean test -Denv=qa -Dbrowser=Chrome -Dheadless=Y

# Run standalone WCAG 2.1 AA accessibility compliance report
mvn test -Pa11y -Dheadless=Y
```

### 2. Local Docker Selenium Grid + Video Recording
```bash
docker compose --profile record up -d --wait
mvn test -Pparallel-grid -Dgrid_run=Y -Dheadless=N
docker compose --profile record down
```
