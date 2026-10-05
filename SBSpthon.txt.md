If your resume mentions Django and FastAPI, then in interviews you should explain the project architecture using those technologies instead of saying "Python scripts only."

1. What was your role in the project?
Answer

I worked as aBackend Developer on the SBS (Score Building Scorecard) project, which was built using Django, FastAPI, and Mysql.

My responsibilities included:
Developing and maintaining REST APIs using FastAPI.
Supporting and enhancing Django-based reporting modules.
Integrating ticket data from multiple source applications.
Implementing business logic for ticket processing and SLA calculations.
Performing data validation, transformation, and mapping between source and target systems.
Developing APIs for ticket, SLA, KPI, and scorecard data retrieval.
Writing database queries and optimizing performance.
Monitoring production jobs and resolving support issues.
Working closely with business teams for requirement analysis and enhancements.
Maintaining KPI and SLA reporting dashboards.

2. Describe your project.
Answer

 I am working on SBS (Score Building Scorecard), a service management and reporting platform that tracks ticket performance,
 SLA compliance, KPIs, and operational metrics. The application receives ticket data from source systems and processes it using Python ETL jobs.
 We maintain calls, stat_call, stat_call_last, calls_sla, and tag_sla tables in MySQL.
 My role involves developing Django applications, creating APIs, implementing SLA calculations,
 writing SQL queries, optimizing database performance, and handling production support. 
 We track both Response SLA and Resolution SLA for every ticket and generate scorecards that management uses to monitor team performance 
 and customer service quality. I have also worked extensively on query optimization, indexing,
 and incremental data processing to improve performance for large datasets.

The project was called SBS (Score Building Scorecard).
It is a centralized reporting and scorecard platform that collects ticket information from multiple applications and 
generates operational performance metrics such as:

SLA Compliance
KPI Performance
CPI Metrics
Ticket Trends
Service Scorecards

The application was developed using Django for the web and reporting layer, FastAPI for high-performance API services, 
and Mysql as the backend database.

The platform processes ticket information from multiple systems, calculates SLA metrics, validates data, updates reporting tables,
and generates dashboards used by management to monitor service performance.

3. Explain the project flow.
Answer

The project follows an ETL-based workflow implemented using Django and FastAPI services.

Step 1: Data Extraction

Data is collected from multiple ticketing applications through APIs and database integrations.

Data includes:

Ticket Number
Status
Created Date
Assignment Group
Response Time
Resolution Time
Step 2: Validation and Transformation

FastAPI services perform business validations such as:

Mandatory field validation
Duplicate ticket validation
Ticket status validation
SLA validation

The system identifies tickets using a unique Ticket Reference Number.

Step 3: Data Processing

The processed records are stored in reporting tables.

Calls Table

Stores raw ticket information.

For every ticket:

If an existing record is found, it is updated with the latest information.
If a record does not exist, a new entry is created.
Stat_Call Table

Stores processed reporting information.

New tickets are inserted.
Existing ticket data is refreshed with the latest values.
Stat_Call_Last Table

Maintains the latest version of each ticket for reporting and dashboard generation.

Step 4: Reporting

Django reporting modules generate:

SLA Reports
KPI Reports
Service Scorecards
Executive Dashboards
4. How is SLA handled in the project?
Answer

SLA stands for Service Level Agreement.

It defines the agreed service timelines between the customer and service provider.

Our system tracks two major SLAs:

Response SLA

Measures how quickly a ticket is acknowledged.

Example:

SLA Target = 30 Minutes
Actual Response = 20 Minutes
Status = Passed
Resolution SLA

Measures how quickly a ticket is resolved.

Example:

SLA Target = 8 Hours
Actual Resolution = 6 Hours
Status = Passed

FastAPI services calculate SLA status based on predefined business rules and update SLA reporting tables.

The final SLA status is categorized as:

Met
Breached
5. What tables are used for SLA processing?
Answer

The major tables used are:

Calls_SLAs

Stores ticket-level SLA details.

Includes:

Ticket Number
Response SLA
Resolution SLA
SLA Status
Breach Information
Tag_SLAs

Stores tag-based SLA information for reporting and analytics.

Daily Processing

The system processes:

Active tickets
Recently closed tickets

The FastAPI service recalculates SLA information and updates the SLA tables with the latest ticket status.

6. Difference Between SLA and KPI
Answer
SLA (Service Level Agreement)
SLA is a commitment made to customers regarding service performance.

Examples:
Respond within 30 minutes.
Resolve within 8 hours.

Failure to meet these commitments results in an SLA breach.

KPI (Key Performance Indicator)

KPI is a performance measurement metric used internally to monitor team efficiency.

Examples:

Average Resolution Time
First Response Time
Ticket Reopen Rate
Ticket Closure Rate
SLA Compliance %
Simple Difference
SLA	KPICustomer Commitment	Internal Performance Metric
Contractual Requirement	Measurement Indicator
Breach has business impact	Used to monitor efficiency
ETL Process in Django & FastAPI Project
Answer

ETL stands for:

Extract
Transform
Load

In our project, FastAPI services handle the ETL workflow.

Extract

Data is extracted from multiple ticketing systems through APIs and database integrations.

Example:

ServiceNow
Internal Ticket System
SLA Systems

Collected data:

Ticket Number
Status
Open Date
Response Time
Resolution Time
Transform

Business rules are applied using FastAPI services.

Examples:

Data Validation
Duplicate Checks
SLA Calculations
Status Mapping
Column Mapping

Example:

Source Column          Target Column
------------------------------------
Ticket_ID              Reference_No
Created_Date           Open_Date
Status                 Ticket_Status

Load

After processing, data is stored in:

Calls
Stat_Call
Stat_Call_Last
Calls_SLAs
Tag_SLAs

Django reporting modules then use this data to generate scorecards and dashboards.

2-Minute Interview Introduction (Django + FastAPI)
Answer

"I am currently working on the SBS (Score Building Scorecard) project, which is developed using Django, FastAPI, and Mysql.
 The application integrates ticket data from multiple source systems and generates SLA, KPI, and scorecard reports used by management.
 My role involves developing FastAPI services, enhancing Django reporting modules, implementing business logic for ticket processing,
 performing data validation and transformation, managing SLA calculations, and integrating data from multiple applications.
 I also work on database operations, production support, issue resolution, and performance optimization.
 The system processes active and closed tickets, calculates response and resolution SLAs, updates reporting tables,
 and generates dashboards that help monitor service performance and operational efficiency."
 
Interview Question: Why Django and FastAPI Together?
Answer:

"We used Django for the reporting portal, admin functionality, authentication, and dashboard modules. 
FastAPI was used for high-performance REST APIs and integrations with external applications. 
FastAPI provides faster request processing and automatic API documentation, 
while Django helped in rapid development of the web application. Both applications use MySQL as the backend database."

+++++++++++++++++++++++++++++++++++++++++++++
