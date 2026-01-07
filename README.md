# CHI CRM Automation Framework

## Overview

A comprehensive end-to-end test automation framework built with **Java 21**, **Selenium WebDriver**, **TestNG**, and **Allure** for the **Council of Health Insurance (CHI)** CRM system. The framework automates complete workflows across three portals (Individuals, Business, CHI Internal) with support for multiple complaint types, request handling, and consultation processes. It demonstrates industry best practices including **Page Object Model (POM)**, **Data-Driven Testing**, **Multi-Phase Test Execution**, **Excel-Based Data Management**, **CI/CD Integration**, **JIRA Integration**, and **advanced reporting**.


### Framework Highlights
- **Externalized Locators**: Centralized selector management via `selectors.json` with 1600+ selectors - no code changes needed for UI updates
- **Smart Error Handling**: Automatic validation error detection with Arabic error messages and retry mechanisms
- **Page Object Model (POM)**: Clean separation of page logic and test logic across three portals
- **Multi-Portal Architecture**: Separate page objects for Individuals, Business, and CHI portals
- **Externalized Test Data**: Configuration via `Data.properties` and multiple Excel workbooks
- **Thread-Safe WebDriver**: Supports parallel test execution with ThreadLocal pattern
- **Excel-Based Data Management**: Comprehensive tracking across 15+ Excel files for different workflows
- **Dual Reporting**: Allure Reports + ExtentReports with screenshot embedding
- **JIRA Integration**: Automatic bug ticket creation on test failures
- **CI/CD Ready**: Pre-configured tasks and YAML files for automated execution
- **Smart Retry**: Automatic retry mechanism for transient failures
- **Multi-Phase Execution**: Phase 1 (submission) and Phase 2/3 (processing/closure) workflows
- **Dynamic Test Data Generation**: Random data generation for forms and requests

### Design Pattern: Page Object Model (POM)
The framework implements a clean separation of concerns with portal-specific page objects:
```
src/
├── main/java/
│   ├── Pages_CRM_Individuals/   # Individuals Portal Page Objects
│   │   ├── P01_Portal.java      # Portal entry and navigation
│   │   ├── P02_LoginPage.java   # Login functionality
│   │   ├── P03_HomePage.java    # Home page navigation
│   │   ├── P04_Services.java    # Service selection
│   │   ├── P05_ComplaintFields.java  # Complaint form handling
│   │   └── P06_Requests.java    # Request management
│   ├── Pages_CRM_Business/      # Business Portal Page Objects
│   │   ├── P01_Portal.java      # Portal entry
│   │   ├── P02_LoginPage.java   # Login functionality
│   │   ├── P03_HomePage.java    # Home page navigation
│   │   ├── P04_AccountsPage.java    # Account management
│   │   └── P05_ComplaintsPage.java  # Complaint handling
│   ├── Pages_CRM_CHI/           # CHI Internal Portal Page Objects
│   │   ├── P01_HomePage.java    # Home page
│   │   ├── P02_LoginPage.java   # Login functionality
│   │   ├── P03_ComplaintPage.java   # Complaint management
│   │   └── P04_ActionsPage.java     # Action handling (consultations, escalations)
│   ├── drivers/                 # WebDriver management
│   │   ├── DriverFactory.java   # Browser initialization (Chrome, Firefox, Edge)
│   │   └── DriverHolder.java    # Thread-safe driver storage
│   ├── util/                    # Utilities
│   │   ├── SelectorRepository.java  # Centralized element selectors
│   │   ├── ExcelData.java          # Excel read/write operations
│   │   ├── UserData.java           # User data management
│   │   ├── TestDataUtil.java       # Test data utilities
│   │   ├── JiraServiceProvider.java  # JIRA integration
│   │   ├── JiraPolicy.java         # JIRA policy annotations
│   │   ├── Priority.java           # Test priority annotations
│   │   ├── Testname.java           # Test naming annotations
│   │   └── shortcut.java           # Common WebDriver operations
│   ├── Listener/                # TestNG listeners
│   │   ├── Listeners.java       # Test lifecycle hooks
│   │   └── Retry.java           # Failed test retry logic
│   ├── RetrieveData/            # Data retrieval utilities
│   │   ├── UsersPage.java       # User data retrieval
│   │   └── NewUsersPage.java    # New user data handling
│   └── common/                  # Shared components
│       ├── MyReportGenerator.java    # ExtentReports configuration
│       └── MyScreenRecorder.java     # Screenshot capture
└── test/java/
    ├── TestBase/
    │   └── TestBase.java        # Base test class with setup/teardown
    ├── test_CRM_Individuals/    # Individuals Portal Tests
    │   ├── Phase_1/             # Submission phase tests
    │   │   ├── TC01_Login_Test.java
    │   │   ├── TC03_Complaint_About_Failure_To_Connect.java
    │   │   ├── TC04_Complaint_against_a_health_service_provider.java
    │   │   ├── TC05_Complaint_against_employer.java
    │   │   ├── TC06_Complaint_against_the_council.java
    │   │   ├── TC07_Inquiry.java
    │   │   └── TC08_Report_Fraud.java
    │   └── Phase_2/             # Processing phase tests
    │       └── TC09_Individuals_Reply_On_RMI.java
    ├── test_CRM_Business/       # Business Portal Tests
    │   ├── Phase_1/             # Submission phase tests
    │   │   ├── TC01_Login_Test.java
    │   │   ├── TC02_Reply_Failure_To_Connect.java
    │   │   ├── TC03_Complaint_against_a_service_provider.java
    │   │   ├── TC04_New_Secondary_Authorization_Request.java
    │   │   ├── TC05_Update_Data.java
    │   │   ├── TC06_Reply_Complaint_against_a_service_provider.java
    │   │   ├── TC07_New_Secondary_Authorization_Request.java
    │   │   └── TC08_Request_to_update_excluded_data.java
    │   └── Phase_2/             # Processing phase tests
    │       ├── TC07_Reply_Request_More_Info.java
    │       └── TC08_Reply_Request_More_Info_TSP.java
    └── test_CRM_CHI/            # CHI Internal Portal Tests
        ├── Phase_1/             # Closure/bulk operations
        │   ├── TC01_Login_Test.java
        │   ├── TC03_CloseAllFailureToConnect.java
        │   ├── TC04_CloseAllAgainstAHealthServiceProvider.java
        │   ├── TC05_CloseAllComplaintAgainstEmployer.java
        │   ├── TC06_CloseAllComplaintAgainstCouncil.java
        │   ├── TC07_CloseAllInquiries.java
        │   ├── TC08_CloseAllReportFraud.java
        │   ├── TC09_CloseAllComplaintAgainstAServiceProvider.java
        │   ├── TC10_CloseAllComplaintAgainstInsirance.java
        │   └── TC11_CloseAllUpdateData.java
        └── Phase_2/             # Action/consultation tests
            ├── TC12_Request_More_Info.java
            ├── TC13_Legal_Consultation.java
            ├── TC14_Application_Consultation.java
            ├── TC15_HIC_Consultation.java
            ├── TC16_HIC_Consultation_Daman_Team.java
            ├── TC17_Legal_Consultation_Reuest_Consultation.java
            ├── TC18_Medical_Consultation.java
            ├── TC19_Escalate_To_Supervisor.java
            ├── TC20_Consultation.java
            ├── TC21_ReOpen.java
            ├── TC22_Report_Completed.java
            ├── TC23_Study_Fraud_Report.java
            ├── TC24_Fraud_Action.java
            ├── TC25_Suspicion_Of_Fraud.java
            ├── TC26_Escalate.java
            ├── TC27_Random_Ticket.java
            └── TC28_Close_A.java
```

## Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Language** | Java | 21 |
| **Build Tool** | Maven | 3.9.8 |
| **Testing Framework** | TestNG | 7.11.0 |
| **Browser Automation** | Selenium WebDriver | 4.28.1 |
| **Chrome DevTools** | Selenium DevTools | v131 |
| **Reporting** | Allure | 2.29.1 |
| **Reporting** | ExtentReports | 5.1.2 |
| **Data Handling** | Apache POI | 5.4.1 |
| **CSV Handling** | Apache Commons CSV | 1.12.0 |
| **HTTP Client** | Apache HttpClient5 | 5.5 |
| **HTTP Core** | Apache HttpCore5 | 5.3.4 |
| **JSON Parsing** | Gson | 2.13.1 |
| **Logging (API)** | SLF4J | 2.0.17 |
| **Logging (Implementation)** | SLF4J Simple | 2.0.17 |
| **Logging** | Log4j Core | 2.25.1 |
| **AOP** | AspectJ Weaver | 1.9.24 |
| **File Utilities** | Commons IO | 2.19.0 |

## Key Features

### 1. **Externalized Locators (Selector Repository Pattern)**
**Location**: `src/main/java/selenium/resources/selectors.json`

The framework uses a centralized JSON-based selector repository with **1600+ pre-defined selectors**, eliminating hardcoded locators from test code.

**Structure**:
```json
{
  "complaintDescription": {
    "hasComplaintWithCHI": {
      "testId": "input-hasComplaintWithCHI",
      "css": "input[data-testid='input-hasComplaintWithCHI']",
      "elementType": "radioGroup"
    },
    "complainReasonId": {
      "testId": "input-complainReasonId",
      "css": "input[data-testid='input-complainReasonId']",
      "elementType": "select"
    },
    "description": {
      "testId": "input-description",
      "css": "input[data-testid='input-description']",
      "elementType": "textarea"
    }
  },
  "buttons": {
    "next": {
      "testId": "next-button",
      "css": "button[data-testid='next-button']"
    },
    "submit": {
      "testId": "submit-button",
      "css": "button[data-testid='submit-button']"
    }
  }
}
```

**Usage in Tests**:
```java
// Get selector string
String nextButtonSelector = SelectorRepository.get("buttons.next.css");
driver.findElement(By.cssSelector(nextButtonSelector)).click();

// Direct usage in page objects
WebElement next = css(driver, SelectorRepository.get("buttons.next.css"));
```

**Key Advantages**:
- **Zero Code Changes**: Update selectors without touching Java code
- **Maintainability**: Single source of truth for all 1600+ UI locators
- **Multiple Formats**: Supports both JSON and JSONL formats
- **Flexible Lookup**: Multiple key patterns (page.component.field, testId, fieldName)
- **Element Metadata**: Includes element type information (input, select, radioGroup, textarea)
- **Non-Technical Updates**: QA team can update selectors independently
- **Version Control Friendly**: Easy to track selector changes

**Supported Features**:
- Automatic fallback between `selectors.json` and `selectors.jsonl`
- Runtime loading with fail-fast validation
- Normalized key lookup for flexible access patterns
- Element type tracking for proper interaction handling

### 2. **Advanced Error Handling & Validation**
The framework implements comprehensive error detection and handling mechanisms:

**Validation Error Detection**:
```java
// Automatic detection of validation errors before page transitions
if (!driver.findElements(By.cssSelector(".error-input")).isEmpty()) {
    Assert.fail("فشل الانتقال للصفحة التالية لوجود أخطاء في المدخلات");
}
```

**Error Handling Features**:
- **Pre-Navigation Validation**: Checks for validation errors before attempting page transitions
- **Arabic Error Messages**: Localized error messages for better debugging (Arabic/English)
- **Smart Field Validation**: Automatically detects required field errors with `.error-input` class
- **Retry Mechanisms**: Multiple fallback strategies (direct click → Actions click → JavaScript click)
- **Explicit Error Checks**: `fields()` method validates form state before proceeding
- **TestNG Assertions**: Comprehensive assertion messages for quick debugging
- **Duplicate Ticket Detection**: `isTicketOpen()` checks for existing tickets and skips test gracefully

**Error Message Examples**:
- `"فشل الانتقال للصفحة التالية لوجود أخطاء في المدخلات"` - Navigation failed due to input errors
- `"خطاء في احدى الحقول المطلوبه"` - Error in one of the required fields
- `"لم يستطع نظام الأتمته من الضغط على زر التالي"` - Automation couldn't click next button
- `"لا يمكن ايجاد خدمة"` - Service not found error
- `"لايمكن الذهاب الى الصفحة الرئيسية"` - Can't navigate to home page

**Smart Click Mechanisms**:
```java
try {
    element.click();
} catch (Exception e) {
    // Fallback 1: Actions click
    Actions actions = new Actions(driver);
    actions.moveToElement(element).click().perform();
}

// Fallback 2: JavaScript click if needed
((JavascriptExecutor) driver).executeScript("arguments[0].click();", element);
```

**Benefits**:
- **Early Failure Detection**: Catches validation errors before test execution continues
- **Clear Error Messages**: Bilingual error messages (Arabic/English) for diverse teams
- **Robust Interactions**: Multiple click strategies ensure reliability
- **Graceful Handling**: SkipException for expected scenarios (e.g., duplicate tickets)
- **Page Stability Checks**: Waits for loading overlays and DOM stabilization

### 3. **Multi-Portal Architecture**
The framework supports three distinct portals with dedicated page objects and test suites:
- **Individuals Portal** (`cewebqa.chi.gov.sa`): For individual citizens to submit complaints and requests
- **Business Portal**: For healthcare providers and businesses to manage their requests
- **CHI Internal Portal** (`ceqa.chi.gov.sa`): For CHI staff to process, consult, and close tickets

### 4. **Comprehensive Test Coverage**
**Phase 1 Tests (Submission)**:
- Complaint against health service providers
- Complaint against employers
- Complaint against insurance companies
- Complaint against the council
- Failure to connect complaints
- Inquiries and general requests
- Fraud reporting
- Update data requests
- Authorization requests (primary and secondary)

**Phase 2/3 Tests (Processing & Actions)**:
- Request more information (RMI)
- Legal consultations
- Medical consultations
- HIC consultations (Daman team)
- Application consultations
- Policy consultations
- Escalations to supervisors
- Ticket re-opening
- Ticket closure (bulk and individual)
- Fraud study and actions
- Random ticket processing

### 5. **Thread-Safe WebDriver Management**
- `DriverHolder` uses ThreadLocal for parallel test execution
- `DriverFactory` supports Chrome, Firefox, Edge browsers with options:
  - Headless mode: `chrome-headless`, `firefox-headless`
  - Standard mode: `chrome`, `firefox`, `edge`
- Configurable window sizes and browser-specific options
- Automatic driver lifecycle management

### 6. **Excel-Based Data Management**
**Location**: `src/main/java/selenium/resources/`

The framework uses 15+ Excel workbooks for comprehensive data tracking:
- `Against_a_health_service.xlsx` - Health service provider complaints
- `Against_employer.xlsx` - Employer complaints
- `Against_council.xlsx` - Council complaints
- `Against_a_service_provider.xlsx` - Service provider complaints
- `Complaint_Against_Insurance.xlsx` - Insurance complaints
- `Failure_To_Connect.xlsx` - Connection failure tracking
- `Inquiry.xlsx` - General inquiries
- `Report_Fraud.xlsx` - Fraud reports
- `Update.xlsx` - Update requests
- `New_Update_Date.xlsx` - Updated data tracking
- `Authorization_Request.xlsx` - Authorization requests
- `New_Authorization_Request.xlsx` - New authorization requests
- `userdata.xlsx` - User credentials and test data
- `Undefined.xlsx` - Miscellaneous data

**Excel Operations**:
- Automated data recording for audit trails
- Row-based tracking for multi-phase test execution
- Synchronized write operations for thread safety
- Dynamic sheet creation and management

### 7. **Externalized Configuration**
**Configuration File**: `src/main/java/selenium/resources/Data.properties`
```properties
# Portal URLs
CHI = https://ceqa.chi.gov.sa
Individuals = https://cewebqa.chi.gov.sa/

# CHI Admin Credentials
AdminChiUser = CCHITEST\qaCeAdmin
AdminChiPass = [configured]

# Individuals Portal Users
Induser = cchi33
Indpass = Aa123456

# Business Portal Users
Bususer = cchi36
Buspass = Aa123456

# Insurance Company Users
Tawuniya = cchi31
Bupa = cchi32
```

### 8. **Advanced Reporting**
- **Allure Reports**: Rich HTML reports with test execution timeline, categories, and screenshots
- **ExtentReports**: Customizable HTML reports with real-time test status
- **Screenshots**: Automatic capture on test failures with timestamps
- **Test Metadata**: Priority levels, severity, test names via custom annotations

### 9. **JIRA Integration**
- **Automatic Ticket Creation**: Creates JIRA issues on test failures
- **Custom Annotations**: 
  - `@JiraPolicy(logTicketReady = true/false)` - Control ticket creation
  - `@Priority("Critical"|"High"|"Medium"|"Low")` - Set issue priority
  - `@Testname("TC001")` - Set test identifier
- **Rich Context**: Attaches screenshots, error messages, and stack traces
- **REST API Integration**: Uses Apache HttpClient5 for JIRA REST API communication

```java
@JiraPolicy(logTicketReady = true)
@Priority("Highest")
@Testname("TC04")
@Severity(SeverityLevel.CRITICAL)
@Test(description = "Verify complaint submission")
public void Complaint_against_a_health_service_provider() {
    // Test logic - auto-creates JIRA ticket on failure
}
```

### 10. **Smart Retry Mechanism**
- Failed tests automatically retry (configurable count via `Retry.class`)
- Reduces false negatives from transient issues
- Implemented via TestNG retry analyzer
- Applied via annotation: `@Test(retryAnalyzer = Retry.class)`

### 11. **CI/CD Ready & Flexible Test Execution**
The framework includes 60+ pre-configured test tasks in VS Code:
- **Phase 1 Tests**: Individual complaint type suites
- **Phase 2/3 Tests**: Action-specific suites (consultations, escalations, closures)
- **Allure Integration**: Report generation and serving tasks
- **Browser Support**: Chrome, Edge configurations (XML and YAML formats)
- **Parallel Execution**: Thread-safe design with configurable thread counts
- **Environment Variables**: Dynamic configuration override support

## Project Structure Details

### Page Objects

**Individuals Portal (Pages_CRM_Individuals)**
- `P01_Portal.java` - Portal navigation and entry
- `P02_LoginPage.java` - Login functionality
- `P03_HomePage.java` - Home page navigation
- `P04_Services.java` - Service type selection
- `P05_ComplaintFields.java` - Complaint form filling with cascading dropdowns
- `P06_Requests.java` - Request management

**Business Portal (Pages_CRM_Business)**
- `P01_Portal.java` - Portal entry
- `P02_LoginPage.java` - Login functionality
- `P03_HomePage.java` - Home navigation
- `P04_AccountsPage.java` - Account management
- `P05_ComplaintsPage.java` - Complaint handling and replies

**CHI Internal Portal (Pages_CRM_CHI)**
- `P01_HomePage.java` - Home page with ticket search
- `P02_LoginPage.java` - Admin login
- `P03_ComplaintPage.java` - Complaint review and management
- `P04_ActionsPage.java` - Actions (consultations, escalations, closures)

### Utilities

**SelectorRepository.java** - Centralized selector management (supports runtime loading from configuration)

**ExcelData.java** - Excel operations:
- Read/write to Excel workbooks
- Synchronized write operations for thread safety
- Dynamic sheet and row creation
- TestNG DataProvider integration

**UserData.java** - User data management from `userdata.xlsx`:
- User credential retrieval by type
- Workbook parsing and data extraction

**TestDataUtil.java** - Test data generation utilities

**JiraServiceProvider.java** - JIRA integration:
- Programmatic issue creation via REST API
- Attachment handling (screenshots, logs)
- Authentication and authorization

**JiraPolicy.java**, **Priority.java**, **Testname.java** - Custom annotations for test metadata

**shortcut.java** - Common Selenium operations:
- Explicit waits (visibility, invisibility)
- Element stream operations
- Properties file loading

### Test Base

**TestBase.java** - Base test class providing:
- WebDriver initialization and teardown
- Browser parameter handling via `@Parameters("browser")`
- Excel row tracking arrays for multi-phase execution
- Random test data generation methods
- Shared test utilities and configurations

### Listeners

**Listeners.java** - TestNG listener implementing:
- Test lifecycle hooks (`onTestStart`, `onTestSuccess`, `onTestFailure`)
- ExtentReports integration with ThreadLocal
- Screenshot capture on failure with timestamps
- Allure report integration
- JIRA ticket creation via annotations

**Retry.java** - Retry analyzer for handling flaky tests

## Test Cases

### Individuals Portal Tests (test_CRM_Individuals)

#### Phase 1 - Complaint Submission
All tests follow the pattern: Login → Navigate → Fill Forms → Submit → Verify Success → Record to Excel

**TC01_Login_Test** - Verify successful login to Individuals portal

**TC03_Complaint_About_Failure_To_Connect**
- Submit complaint for failure to connect with health insurance
- Dynamic location selection (area, city)
- On-behalf-of handling (self or others)
- Records to `Failure_To_Connect.xlsx`

**TC04_Complaint_against_a_health_service_provider**
- Submit complaint against healthcare service providers
- Service provider search functionality
- Emergency status selection
- Previous complaint tracking
- Multiple sub-types support (Request More Info, HIC Consultation, Medical, Legal)
- Records to `Against_a_health_service.xlsx` with multiple sheets

**TC05_Complaint_against_employer**
- Submit complaint against employer regarding health insurance
- Employer-specific form fields
- Records to `Against_employer.xlsx`

**TC06_Complaint_against_the_council**
- Submit complaint against CHI council itself
- Council-specific complaint reasons
- Records to `Against_council.xlsx`

**TC07_Inquiry**
- Submit general inquiries to CHI
- Records to `Inquiry.xlsx`

**TC08_Report_Fraud**
- Report suspected fraud cases
- Fraud-specific details and evidence
- Records to `Report_Fraud.xlsx` with multiple fraud types

#### Phase 2 - Request Processing
**TC09_Individuals_Reply_On_RMI**
- Reply to "Request More Info" from CHI
- Upload additional documents
- Update request status

### Business Portal Tests (test_CRM_Business)

#### Phase 1 - Business Operations
**TC01_Login_Test** - Verify business portal login

**TC02_Reply_Failure_To_Connect**
- Business reply to connection failure complaints
- Resolution documentation

**TC03_Complaint_against_a_service_provider**
- Business submits complaint against service providers
- Records to `Against_a_service_provider.xlsx`

**TC04_New_Secondary_Authorization_Request**
- Submit secondary authorization requests
- Authorization type selection
- Records to `New_Authorization_Request.xlsx`

**TC05_Update_Data**
- Request data updates/corrections
- Records to `Update.xlsx`

**TC06_Reply_Complaint_against_a_service_provider**
- Business responds to complaints received
- Response tracking

**TC07_New_Secondary_Authorization_Request**
- Alternative authorization request flow
- Records to `Authorization_Request.xlsx`

**TC08_Request_to_update_excluded_data**
- Request updates to excluded/restricted data
- Special handling for sensitive information

#### Phase 2 - Business Response Processing
**TC07_Reply_Request_More_Info**
- Respond to CHI's request for additional information

**TC08_Reply_Request_More_Info_TSP**
- Third-party service provider RMI response
- TSP-specific workflows

### CHI Internal Portal Tests (test_CRM_CHI)

#### Phase 1 - Bulk Closure Operations
These tests handle bulk closure of tickets by type:

**TC01_Login_Test** - Verify CHI admin portal login

**TC03_CloseAllFailureToConnect** - Close all failure to connect tickets

**TC04_CloseAllAgainstAHealthServiceProvider** - Close all health service provider complaints

**TC05_CloseAllComplaintAgainstEmployer** - Close all employer complaints

**TC06_CloseAllComplaintAgainstCouncil** - Close all council complaints

**TC07_CloseAllInquiries** - Close all inquiry tickets

**TC08_CloseAllReportFraud** - Close all fraud report tickets

**TC09_CloseAllComplaintAgainstAServiceProvider** - Close all service provider complaints

**TC10_CloseAllComplaintAgainstInsirance** - Close all insurance complaints

**TC11_CloseAllUpdateData** - Close all update data requests

#### Phase 2 - Consultation & Action Tests
These tests verify different actions CHI staff can take on tickets:

**TC12_Request_More_Info** - Request additional information from submitter

**TC13_Legal_Consultation** - Route ticket to legal team for review

**TC14_Application_Consultation** - Route to application review team

**TC15_HIC_Consultation** - Route to HIC consultation team

**TC16_HIC_Consultation_Daman_Team** - Specific routing to Daman insurance team

**TC17_Legal_Consultation_Reuest_Consultation** - Legal consultation with RC workflow

**TC18_Medical_Consultation** - Route to medical review team

**TC19_Escalate_To_Supervisor** - Escalate ticket to supervisor level

**TC20_Consultation** - General consultation workflow

**TC21_ReOpen** - Re-open closed tickets

**TC22_Report_Completed** - Mark reports as completed

**TC23_Study_Fraud_Report** - Initiate fraud investigation study

**TC24_Fraud_Action** - Execute fraud-related actions

**TC25_Suspicion_Of_Fraud** - Mark ticket with fraud suspicion

**TC26_Escalate** - General escalation workflow

**TC27_Random_Ticket** - Random ticket selection and processing

**TC28_Close_A** - Close individual ticket (Action A)

**Test Annotations**:
- `@Priority("Highest"|"High"|"Medium"|"Low")` - Test execution priority
- `@Severity(SeverityLevel.CRITICAL|NORMAL|MINOR)` - Allure severity
- `@JiraPolicy(logTicketReady = true|false)` - JIRA ticket creation control
- `@Testname("TC##")` - Test identifier
- `@Test(description = "...", retryAnalyzer = Retry.class)` - TestNG configuration

## Configuration Files

### testng.xml (Main Suite)
```xml
<suite name="CHI Main Suite" parallel="tests" thread-count="5">
    <parameter name="browser" value="chrome-headless"/>
    
    <listeners>
        <listener class-name="Listener.Listeners" />
    </listeners>

    <suite-files>
        <suite-file path="Phase1/Chrome/P1_(Chrome)_Complaint_Against_A_Health_Service_Provider.xml"/>
    </suite-files>
</suite>
```

### Test Suite Configurations


**Phase 1 Suites** (`Phase1/Chrome/`):
- `P1_(Chrome)_All.xml` / `.yml` - All Phase 1 tests
- `P1_(Chrome)_Complaint_Against_A_Health_Service_Provider.xml` / `.yml`
- `P1_(Chrome)_Complaint_against_a_service_provider.xml` / `.yml`
- `P1_(Chrome)_Complaint_against_employer.xml` / `.yml`
- `P1_(Chrome)_Complaint_against_the_council.xml` / `.yml`
- `P1_(Chrome)_Failure_To_Connect.yml`
- `P1_(Chrome)_Inquiry.xml` / `.yml`
- `P1_(Chrome)_Report_Fraud.xml` / `.yml`
- `P1_(Chrome)_Update_data.xml` / `.yml`
- `P1_(Chrome)_Care_Provider_Complaint_Against_Insurance.yml`

**Phase 2/3 Suites** (`Phase_2_3/Chrome/`):

*Against Health Service Provider:*
- `Against_A_Health_Service_Provider/All.xml`
- Individual consultation types (HIC, Medical, Legal, Legal RC)

*Against Employer:*
- `Against_Employer/All.xml`
- Random Ticket, Request More Info, Legal Consultation, Medical Consultation

*Complaint Against Council:*
- `Complaint_against_the_council/All.xml`
- Application, Legal, Medical, Policy Consultations
- Random Ticket, ReOpen, Request More Info

*Failure To Connect:*
- `Failure_To_Connect/All.xml`
- Application, HIC, Legal Consultations
- Random Ticket, Request More Info

*Insurance Against Service Provider:*
- `Insurance_Against_a_service_provider/All.xml`
- Escalate, Random Ticket

*Report Fraud:*
- `Report_Fraud/All.xml`
- Close, Early/Later Consultation, Execute Penalty
- False Fraud Report, Malicious Report, Re-Study
- Random Ticket, Request More Info

*Security Test:*
- `Security_Test/All.xml`
- Business Portal, CHI Portal, Individuals Portal
- Random Ticket

*Update Data:*
- `Update_Data/All.xml`
- HIC Consultation, Application Consultation
- Random Ticket, Request More Info

**Edge Browser Suites** (`Phase1/Edge/`):
- Similar structure as Chrome suites for Edge browser testing

### Maven Configuration (pom.xml)
- **Java**: 21
- **Maven Compiler**: 3.13.0
- **Maven Surefire**: 3.5.2 with parallel execution support
- **Allure Maven Plugin**: 2.14.0
- **Security**: Dependency management for forced secure versions
- **Encoding**: UTF-8 with deprecation warnings enabled

## Execution

### Prerequisites
- Java 21
- Maven 3.x
- Git
- Chrome/Firefox/Edge browser

### Running Tests

#### 1. Run Default Suite
```bash
mvn clean test
```

#### 2. Run Specific Test Suite (Phase 1)
```bash
# Health Service Provider Complaints
mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_Complaint_Against_A_Health_Service_Provider.xml

# All Phase 1 Tests
mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_All.xml

# Employer Complaints
mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_Complaint_against_employer.xml

# Council Complaints
mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_Complaint_against_the_council.xml

# Fraud Reports
mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_Report_Fraud.xml

# Inquiries
mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_Inquiry.xml

# Update Data
mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_Update_data.xml
```

#### 3. Run Phase 2/3 Test Suites
```bash
# All Against Health Service Provider
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Against_A_Health_Service_Provider/All.xml

# All Against Employer
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Against_Employer/All.xml

# All Complaint Against Council
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Complaint_against_the_council/All.xml

# All Failure To Connect
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Failure_To_Connect/All.xml

# All Report Fraud
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Report_Fraud/All.xml

# All Security Tests
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Security_Test/All.xml

# All Update Data
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Update_Data/All.xml
```

#### 4. Run Specific Consultation Types
```bash
# Legal Consultation (Against Employer)
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Against_Employer/Legal_Consultation.xml

# Medical Consultation (Against Council)
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Complaint_against_the_council/Medical_Consultation.xml

# HIC Consultation (Update Data)
mvn test -DsuiteXmlFile=Phase_2_3/Chrome/Update_Data/HIC_Consultation.xml
```

#### 5. Run with Browser Parameter
```bash
mvn test -Dbrowser=chrome
mvn test -Dbrowser=chrome-headless
mvn test -Dbrowser=firefox
mvn test -Dbrowser=firefox-headless
mvn test -Dbrowser=edge
```

#### 6. Run with Browser and Suite
```bash
mvn test -Dbrowser=chrome-headless -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_All.xml
```

#### 7. Parallel Execution
```bash
mvn test -DsuiteXmlFile=testng.xml -DthreadCount=5
```

### Generate Reports

#### Allure Report
```bash
# Generate report from results
mvn allure:report

# Serve report in browser
mvn allure:serve
```

#### View ExtentReports
```bash
# Reports generated at: target/test-output/ExtentReport.html
# Windows
start target/test-output/ExtentReport.html

# Linux/Mac
open target/test-output/ExtentReport.html
```

#### View TestNG Reports
```bash
# Windows
start test-output/index.html

# Linux/Mac
open test-output/index.html
```

### Using VS Code Tasks
The framework includes 60+ pre-configured VS Code tasks accessible via:
- **Command Palette**: `Ctrl+Shift+P` → "Tasks: Run Task"
- **Terminal Menu**: Terminal → Run Task

**Available Task Categories**:
1. **Phase 1 Tests**: All Phase 1 submission tests by complaint type
2. **Phase 2/3 Tests**: Consultation, action, and closure tests
3. **Allure Tasks**: 
   - 📊 Generate Allure Report
   - 🌐 Serve Allure Report
   - 🛑 Stop All Allure Servers
4. **Combined Tasks**: Run test + generate report in one command
5. **Auto Tasks**: 🤖 Auto Test + Report + Smart Stop (automatically stops after viewing)

## Report Features

### Allure Report Sections
- **Overview**: Test execution summary, pass/fail statistics, duration, trends
- **Suites**: Hierarchical test organization by portal and phase
- **Graphs**: Visual representation (timeline, severity, duration, trends)
- **Timeline**: Chronological test execution view with parallel execution visualization
- **Behaviors**: Tests organized by feature and story
- **Packages**: Tests grouped by Java packages (Individuals, Business, CHI)
- **Categories**: Automatic categorization of failures by type

### ExtentReports Features
- Real-time test execution monitoring via ThreadLocal
- Screenshot embedding on failure with timestamps
- Test status logging (Pass/Fail/Skip)
- System information dashboard
- Test hierarchy visualization
- Customizable themes and configuration

### Test Result Locations
- **Allure Results**: `target/allure-results/`
- **Allure Report**: `target/site/allure-maven-plugin/`
- **ExtentReports**: `target/test-output/ExtentReport.html`
- **TestNG Reports**: `test-output/index.html`
- **Surefire Reports**: `target/surefire-reports/`

## CI/CD Integration

The framework is fully CI/CD-ready with extensive configuration support:

### Supported CI/CD Platforms
- **Jenkins Pipeline**: Maven-based execution with Allure report publishing
- **GitHub Actions**: Scheduled and event-triggered test runs
- **Azure DevOps**: Pipeline configurations with artifact publishing
- **GitLab CI/CD**: Compatible with standard Maven execution

### Configuration Formats
- **XML Files**: For local development and IDE execution
- **YAML Files**: For CI/CD headless execution (60+ pre-configured)
- **VS Code Tasks**: 60+ ready-to-use task definitions in `.vscode/tasks.json`

### CI/CD Features
- **Headless Execution**: All suites available in headless mode (`chrome-headless`, `firefox-headless`)
- **Parallel Execution**: Configurable thread counts (default: 5 threads)
- **Environment Variables**: Override configuration via environment variables
- **Report Publishing**: Automatic Allure report generation and publishing
- **Test Failure Handling**: `testFailureIgnore=true` for complete suite execution
- **Artifact Management**: Excel files, screenshots, and reports as artifacts

### Example CI/CD Execution
```yaml
# GitHub Actions / Azure DevOps example
- name: Run CHI Tests
  run: mvn test -Dbrowser=chrome-headless -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_All.yml
  
- name: Generate Allure Report
  run: mvn allure:report
  
- name: Publish Test Results
  uses: actions/upload-artifact@v3
  with:
    name: allure-results
    path: target/allure-results/
```

## Configuration Management

### Data.properties
**Location**: `src/main/java/selenium/resources/Data.properties`

The centralized configuration file contains:
```properties
# Portal URLs
CHI = https://ceqa.chi.gov.sa           # CHI Internal Portal
Individuals = https://cewebqa.chi.gov.sa/  # Individuals Portal

# CHI Admin Credentials
AdminChiUser = CCHITEST\qaCeAdmin
AdminChiPass = [configured]

# Individuals Portal Test Users
Induser = cchi33
Indpass = Aa123456

# Business Portal Test Users
Bususer = cchi36
Buspass = Aa123456

# Insurance Company Test Users
Tawuniya = cchi31  # Tawuniya insurance company
Bupa = cchi32      # Bupa insurance company
```

**Usage in Tests**:
```java
// Load properties in TestBase
shortcut.data();

// Access in tests
String url = prop.getProperty("CHI");
String user = prop.getProperty("Induser");
```

### Excel Data Files
**Location**: `src/main/java/selenium/resources/`

15+ Excel workbooks for comprehensive data tracking:
- **Complaint Types**: `Against_a_health_service.xlsx`, `Against_employer.xlsx`, `Against_council.xlsx`
- **Special Requests**: `Failure_To_Connect.xlsx`, `Report_Fraud.xlsx`, `Inquiry.xlsx`
- **Updates**: `Update.xlsx`, `New_Update_Date.xlsx`
- **Authorizations**: `Authorization_Request.xlsx`, `New_Authorization_Request.xlsx`
- **Insurance**: `Complaint_Against_Insurance.xlsx`, `Against_a_service_provider.xlsx`
- **User Data**: `userdata.xlsx` (test credentials and user profiles)

### Environment-Specific Configuration
Override properties via system properties or environment variables:
```bash
# Override browser
-Dbrowser=chrome-headless

# Override suite file
-DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_All.xml

# Override thread count
-DthreadCount=10
```

## Troubleshooting

### Common Issues and Solutions

**WebDriver Issues**
- Selenium 4.28.1 includes Selenium Manager for automatic driver management
- Manual driver paths configured in `DriverFactory.java` as fallback
- Chrome DevTools v131 included for Chrome 142+ compatibility

**Allure Reports Not Generating**
```bash
# Clean and regenerate
mvn clean test
mvn allure:report

# Serve report in browser
mvn allure:serve
```

**Test Execution Issues**
```bash
# Verify suite file path
mvn test -X -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_All.xml

# Check logs
cat target/surefire-reports/*.txt
```

**Excel File Lock Issues**
- Close all Excel files before running tests
- Framework uses synchronized write operations
- Check file permissions in `src/main/java/selenium/resources/`

**JIRA Integration**
- Verify credentials in `Data.properties`
- Disable JIRA ticket creation: `@JiraPolicy(logTicketReady = false)`
- Check JIRA REST API connectivity and permissions

**Browser Compatibility**
- Chrome: Tested with latest stable version + DevTools v131
- Firefox: Compatible with latest version
- Edge: Requires manual driver path configuration (see `DriverFactory.java`)

**Parallel Execution Issues**
- Default thread count: 5 (adjustable via `-DthreadCount`)
- ThreadLocal ensures driver isolation
- Excel write operations are synchronized

**Test Data Issues**
- Verify Excel files exist in `src/main/java/selenium/resources/`
- Check row tracking arrays in `TestBase.java`
- Ensure Data.properties is properly formatted

### Logs and Reports Location
- **Maven Logs**: Console output during execution
- **TestNG Reports**: `test-output/index.html`
- **Surefire Reports**: `target/surefire-reports/`
- **Allure Results**: `target/allure-results/`
- **ExtentReports**: `target/test-output/ExtentReport.html`
- **Screenshots**: Embedded in reports (timestamp-based naming)

## Technical Approach & Framework Design

This framework demonstrates enterprise-level test automation engineering through:

**Multi-Portal Architecture**: Separate page object hierarchies for three distinct portals (Individuals, Business, CHI Internal) with shared utilities

**Design Patterns**: 
- Page Object Model for maintainability
- Factory Pattern for WebDriver initialization
- ThreadLocal Pattern for parallel execution safety
- Repository Pattern (SelectorRepository) for centralized selector management

**Code Quality**: 
- DRY principles with shared base classes and utilities
- SOLID design with clear separation of concerns
- Clean code standards with meaningful naming
- Comprehensive error handling and logging

**DevOps Integration**: 
- 60+ pre-configured CI/CD test suites (XML and YAML)
- VS Code task integration for developer productivity
- Containerization-ready with headless browser support
- Parallel execution with configurable thread pools

**Test Management**: 
- Multi-phase test execution (submission → processing → closure)
- Advanced TestNG features (groups, dependencies, parallel execution, retry logic)
- Dynamic test parameterization via annotations
- Excel-based audit trails for regulatory compliance

**Comprehensive Reporting**: 
- Dual reporting strategy (Allure for stakeholders, ExtentReports for real-time monitoring)
- Screenshot capture with timestamp-based naming
- Test metadata (priority, severity, test IDs)
- JIRA integration for defect tracking

**Data Management**:
- 15+ Excel workbooks for different workflow types
- Thread-safe synchronized write operations
- Row-based tracking for multi-phase execution
- Properties-based configuration management

**Workflow Coverage**:
- Complete end-to-end workflows across three portals
- Multiple complaint types and request categories
- Consultation routing (medical, legal, HIC, policy, application)
- Action handling (escalations, re-openings, closures, RMI)

---

## Quick Start Summary

1. **Clone & Setup**: 
   ```bash
   git clone <repo-url>
   cd UnderProcess
   ```

2. **Configure**: 
   - Edit `src/main/java/selenium/resources/Data.properties` with your environment URLs and credentials
   - Ensure Excel files exist in `src/main/java/selenium/resources/`

3. **Run Tests**: 
   ```bash
   # Run all Phase 1 tests
   mvn clean test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_All.xml
   
   # Run specific complaint type
   mvn test -DsuiteXmlFile=Phase1/Chrome/P1_(Chrome)_Complaint_Against_A_Health_Service_Provider.xml
   ```

4. **View Reports**: 
   ```bash
   # Generate and serve Allure report
   mvn allure:serve
   
   # Or open ExtentReport
   open target/test-output/ExtentReport.html
   ```

5. **Use VS Code Tasks**: 
   - Press `Ctrl+Shift+P` → "Tasks: Run Task"
   - Select from 60+ pre-configured tasks

**Key Files**:
- `Data.properties` - Portal URLs and credentials
- `testng.xml` - Main test suite configuration
- `Phase1/Chrome/*.xml` - Phase 1 test suites (submission)
- `Phase_2_3/Chrome/**/*.xml` - Phase 2/3 test suites (processing)
- Excel files in `src/main/java/selenium/resources/` - Test data and audit trails

**Portal Access**:
- **Individuals Portal**: `https://cewebqa.chi.gov.sa/` (users: cchi33, cchi36)
- **CHI Internal Portal**: `https://ceqa.chi.gov.sa` (admin: xxx\xxx)


