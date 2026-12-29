# Selenium Java TestNG Automation Framework

## Overview

A Java-based UI Test Automation Framework built using Selenium WebDriver and TestNG, designed to automate web application testing with a focus on maintainability, scalability, reusability, and reliable test execution.

The framework incorporates industry-standard automation practices, reporting, and logging mechanisms to simplify test execution, debugging, and result analysis.

## Key Features

- **Selenium WebDriver:** Automates browser interactions and validates web application functionality.
- **Java:** Core programming language used for developing automation scripts and framework components.
- **TestNG:** Test execution framework supporting annotations, assertions, grouping, prioritization, and suite management.
- **Page Object Model (POM):** Separates page locators and actions from test logic to improve maintainability and reusability.
- **Extent Reports:** Generates detailed and interactive HTML execution reports with test status, execution details, and failure information.
- **Log4j:** Provides structured logging for test execution, debugging, and troubleshooting.
- **Reusable Utilities:** Common methods for waits, browser interactions, screenshots, and other repetitive operations.
- **Screenshot Capture:** Supports capturing screenshots for failed test scenarios for easier debugging.
- **TestNG XML:** Allows flexible test execution through suite configuration, test selection, and grouping.
- **Maven:** Manages project dependencies, build lifecycle, and test execution.
- **CI/CD Ready:** Can be integrated with GitHub Actions, Jenkins, and other CI/CD platforms.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Programming language |
| Selenium WebDriver | Browser automation |
| TestNG | Test execution and management |
| Maven | Build and dependency management |
| Extent Reports | HTML test reporting |
| Log4j | Execution logging |
| Git & GitHub | Version control |
| GitHub Actions / Jenkins | CI/CD integration |

## Prerequisites

Before running the framework, ensure the following are installed:

- Java JDK 11 or above (depending on the project configuration).
- Maven.
- IntelliJ IDEA or Eclipse IDE.
- Google Chrome or another supported browser.
- Git (optional, for cloning the repository).

Verify the installations:

```bash
java -version
mvn -version
git --version
```

## Getting Started

### Step 1: Download the Project

1. Open this GitHub repository.
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file to your preferred local directory.

Alternatively, clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/selenium-java-testng-framework.git
```

### Step 2: Import the Project into an IDE

**Using IntelliJ IDEA:**

1. Open IntelliJ IDEA.
2. Select **File → Open**.
3. Navigate to the extracted project directory.
4. Select the project folder containing `pom.xml`.
5. Allow IntelliJ to import the Maven project and download dependencies.
6. Wait until Maven dependency resolution is complete.

**Using Eclipse:**

1. Open Eclipse.
2. Select **File → Import**.
3. Choose **Existing Maven Projects**.
4. Browse to the extracted project directory.
5. Select the project and click Finish.
6. Allow Maven to download the required dependencies.

### Step 3: Configure the Project

1. Verify the Java SDK configured in the IDE.
2. Check the Maven dependencies in `pom.xml`.
3. Update application URLs, credentials, or environment-specific configurations if required.
4. Verify browser configuration and other project properties.
5. Ensure that the required browser is installed.

### Step 4: Run Tests Using TestNG XML

The framework supports execution through TestNG XML suite configuration.

**Option 1: Run through IntelliJ IDEA**

1. Locate `testng.xml` in the project root.
2. Right-click the XML file.
3. Select **Run '...testng.xml'**.
4. TestNG will execute the configured test classes and methods.

**Option 2: Run through Eclipse**

1. Locate `testng.xml`.
2. Right-click the file.
3. Select **Run As → TestNG Suite**.
4. Monitor the execution in the IDE console.

**Option 3: Run through Maven**

Execute the following command from the project root:

```bash
mvn clean test
```

To execute a specific TestNG XML suite, use:

```bash
mvn clean test -Dsurefire.suiteXmlFiles=testng.xml
```

*The Maven suite command requires the Maven Surefire plugin to be configured to accept the suite XML property.*

## Reporting

### Extent Reports

The framework uses Extent Reports to generate detailed HTML reports after test execution.

Reports can provide:

- Overall test execution status.
- Passed, failed, and skipped test cases.
- Individual test execution details.
- Failure messages and exception details.
- Screenshots for failed scenarios, when configured.
- Execution logs and status information.

**Accessing Reports:**

1. Execute the test suite.
2. Navigate to the configured report output directory.
3. Locate the generated HTML report.
4. Open the HTML file in any supported web browser.

Typical report location:

```text
test-output/
    ExtentReport.html
```

*The actual report filename and location depend on the framework configuration.*

## Logging

### Log4j Integration

Log4j is integrated to capture framework execution activities and provide better debugging visibility.

Logging can help track:

- Test execution start and completion.
- Browser initialization and termination.
- Navigation and page interactions.
- Important test checkpoints.
- Exceptions and failure details.
- Debugging information.

Log files are generated based on the configured Log4j properties and output location.

Typical log location:

```text
logs/
    automation.log
```

## TestNG Capabilities

The framework supports TestNG features such as:

- `@Test` for defining test methods.
- `@BeforeMethod` and `@AfterMethod` for test-level setup and teardown.
- `@BeforeClass` and `@AfterClass` for class-level initialization and cleanup.
- Assertions for validating expected results.
- Test prioritization and grouping.
- Test execution using XML suite configuration.
- Listeners for reporting and execution event handling.

## Best Practices

- Follow the Page Object Model for better separation of test logic and page interactions.
- Keep locators and page actions centralized.
- Use explicit waits wherever possible.
- Avoid hardcoded test data and environment-specific configurations.
- Maintain reusable utility methods.
- Add meaningful assertions to validate application behaviour.
- Use logs and reports to investigate failures.
- Keep test cases independent wherever possible.
- Regularly maintain dependencies and browser compatibility.

## Troubleshooting

| Issue | Suggested Solution |
|---|---|
| Maven dependencies not resolved | Reload Maven project and run `mvn clean install` |
| Java version mismatch | Verify project SDK and Maven Java configuration |
| Browser fails to launch | Verify browser installation and driver configuration |
| TestNG XML not executing | Verify XML syntax and configured test classes |
| Reports not generated | Check report initialization and flush configuration |
| Log files missing | Verify Log4j configuration and output path |
| Element not found | Validate locators and synchronization strategy |

## Future Enhancements

Potential enhancements to the framework include:

- Cross-browser test execution.
- Parallel test execution.
- Data-driven testing.
- API automation integration.
- Docker-based execution.
- CI/CD pipeline integration.
- Advanced reporting and execution analytics.

## Author

**Quality Automation Engineer**

Passionate about building smarter test automation solutions, identifying defects, improving software quality, and ensuring reliable software delivery.

---

**If you find this framework useful, feel free to explore, fork, and enhance it.**
