# Hi, I'm Chassidy Barker 👋

### Cloud Computing | Data Engineering | AWS | DevOps | AI Applications | Software Development

I'm a self-directed problem solver and Cloud Computing graduate with honors from Northwest Vista College (December 2026). I love technology and get a little obsessed with solving problems! I'm passionate about troubleshooting, automation, and building reliable solutions through root cause analysis, industry best practices, testing, and continuous improvement.

**3.72 cumulative GPA | 4.00 upper-division GPA | 7 AWS Academy badges | 11-month hybrid web development internship**

**Core technologies:** AWS, Python, SQL, JavaScript, Supabase, PostgreSQL, Terraform, Docker, Docker Compose, NGINX, REST APIs, GitHub Actions, Selenium, and pytest.

I'm seeking early-career cloud, data engineering, DevOps, AI, or software development roles in San Antonio or remotely.

[Portfolio](https://www.chassidybarker.com/) | [LinkedIn](https://www.linkedin.com/in/chassidybarker) | [Credly](https://www.credly.com/users/chassidy-barker) | [Email](mailto:chassidybarker@gmail.com)

## Video Demonstrations

- [Python and Selenium End-to-End Automation](https://youtu.be/46lEfgx2a-s): Automated sign-in, appointment creation, editing, cancellation, and verification against the deployed AI Appointment Scheduler.
- [Amazon Lex AI Appointment Chatbot](https://www.youtube.com/watch?v=0P_Qbqcrrw4): Demonstration of my academic conversational appointment-booking project using Amazon Lex, AWS Lambda, and Amazon Cognito.

## Featured Projects

### 🤖 AI Appointment Scheduler V2.0

Full-stack scheduling app with Supabase Auth, PostgreSQL Row Level Security, database conflict prevention, AWS Lambda, API Gateway, Terraform, and GitHub Actions CI/CD. I kept authorization and overlap prevention at the database boundary rather than relying on browser validation alone. Five local Selenium smoke checks passed; a separate recorded end-to-end workflow verified create, edit, and cancel in about 26 seconds. The conversational interface is rules-based, with LLM integration planned.

**Stack:** JavaScript, HTML/CSS, Supabase, PostgreSQL, AWS, Terraform, Python, Selenium.

[Live Demo](https://chassbarker.github.io/ai-appointment-scheduler/) | [GitHub](https://github.com/chassbarker/ai-appointment-scheduler)

<details>
<summary>Technical details and evidence</summary>

- Built appointment CRUD, search/filtering, date validation, Supabase Auth (registration, login, password recovery), and user-specific data access through PostgreSQL Row Level Security. [Database schema and RLS](https://github.com/chassbarker/ai-appointment-scheduler/blob/main/supabase.sql).
- Designed relational tables for appointments, providers, weekly availability, and time off; implemented database-level overlap prevention and scheduling constraints through SQL migrations. [Scheduling conflict migration](https://github.com/chassbarker/ai-appointment-scheduler/blob/main/migration-prevent-scheduling-conflicts.sql).
- Added conversational booking, rescheduling, and cancellation with explicit confirmation and accessibility features including keyboard navigation and live status feedback.
- Defined AWS Lambda, API Gateway HTTP API, IAM execution roles, CloudWatch log retention, throttling, and deployment configuration with version-controlled Terraform infrastructure as code. [Terraform configuration](https://github.com/chassbarker/ai-appointment-scheduler/tree/main/infrastructure/terraform).
- Added automated application and scheduling tests with GitHub Actions CI and a separate GitHub Pages deployment workflow for the static frontend. [GitHub Actions workflows](https://github.com/chassbarker/ai-appointment-scheduler/tree/main/.github/workflows).
- Developed and ran five Python Selenium WebDriver checks in Microsoft Edge covering navigation, login-field visibility, and required-field form validation; documented and troubleshot browser automation failures. [View Selenium tests](https://github.com/chassbarker/ai-appointment-scheduler/blob/main/test_selenium.py).
- Expanded browser automation with an authenticated Selenium end-to-end test that logs in, creates, edits, and cancels a test appointment, then verifies the resulting history. Added demo-friendly pauses and best-effort credential masking; the local recording-mode test passed in about 26 seconds. [View Selenium E2E Test Code](https://github.com/chassbarker/ai-appointment-scheduler/blob/main/tests/test_selenium_e2e.py). [Watch the Selenium E2E video demo](https://youtu.be/46lEfgx2a-s).

The conversational interface uses a deterministic flow; connecting an AI language model is a future improvement.

</details>

### 🔎 AI Log Anomaly Detector

ML log analysis pipeline using Isolation Forest and separate rule-based severity classification so outlier detection does not imply incident severity. A sample run flagged 4 of 20 synthetic entries (not an accuracy score). The two-replica NGINX/Docker Compose lab distributed 48 independent sessions across both replicas and verified recovery of subsequent requests after one stopped. Includes Streamlit, CSV/JSON exports, a non-root Docker container, CI testing and security scanning.

**Stack:** Python, scikit-learn, NumPy, Streamlit, Docker, Docker Compose, NGINX, pytest, GitHub Actions.

[Live Demo](https://chass-ai-log-anomaly-detector.streamlit.app/) | [GitHub](https://github.com/chassbarker/ai-log-anomaly-detector) | [Load-balancing lab](https://github.com/chassbarker/ai-log-anomaly-detector/blob/main/docs/load-balancing-lab.md)

<details>
<summary>Technical details and evidence</summary>

- Built an interactive dashboard with sample, paste, and upload inputs, adjustable detection settings, and CSV/JSON exports.
- Extracted six numeric features with configurable Isolation Forest thresholds and a fixed random seed for repeatable runs; kept anomaly detection separate from rule-based severity classification.
- Documented a sample run that flagged four of 20 synthetic log entries, explaining the limitations of this demonstration rather than presenting the results as model accuracy.
- Added automated tests, CodeQL scanning, and dependency monitoring.
- Containerized the dashboard with a non-root runtime and health check; CI builds the image and tests CLI analysis and dashboard readiness.
- Verified the Docker dashboard locally with sample log analysis and a CSV download.
- Added a local Docker Compose resilience lab with two Streamlit replicas, NGINX reverse proxy, cookie-based session affinity, WebSocket forwarding, and non-root containers.
- GitHub Actions verified distribution across both replicas (27 and 21 of 48 independent sessions), successful WebSocket handshakes, and request recovery when one replica was stopped. After restoration, traffic returned to both replicas. [Passing workflow](https://github.com/chassbarker/ai-log-anomaly-detector/actions/runs/52035876372). This single-host lab does not claim production high availability or preservation of active sessions during failure.

**Troubleshooting example:** When localhost refused to connect, I checked `docker ps -a` and found that no container existed. I started the image with port 8501 mapped to localhost, then verified the container was healthy and the dashboard worked.

</details>

### ☁️ Serverless Intelligent Contact System

Serverless contact API that validates and classifies messages before storing them in on-demand DynamoDB. I used a serverless design for intermittent traffic and isolated the rule-based classifier for future changes. The repository defines 14 automated Node.js test cases, including invalid-request rejection and safe database-error responses using a mock client. Uses AWS SAM, least-privilege IAM, restricted CORS, throttling and CloudWatch.

**Stack:** Node.js, AWS Lambda, API Gateway, DynamoDB, AWS SAM, IAM, CloudWatch, GitHub Actions.

[Live Demo](https://chassbarker.github.io/serverless-intelligent-contact-system/frontend/) | [GitHub](https://github.com/chassbarker/serverless-intelligent-contact-system)

<details>
<summary>Technical details and evidence</summary>

- Built client-side and server-side validation with rule-based inquiry classification.
- Defined infrastructure with AWS SAM, least-privilege permissions, restricted CORS, and API throttling. [AWS SAM template](https://github.com/chassbarker/serverless-intelligent-contact-system/blob/main/template.yaml).
- Added privacy-conscious logging, DynamoDB encryption at rest, and a CloudWatch error alarm.
- Automated Node.js tests, SAM lint validation, and application builds in CI; deployed the AWS backend separately from the credential-free CI workflow.

</details>

### FBI Public Case Explorer

Streamlit app adapted from API coursework using the FBI Wanted REST API. Form-based searches and five-minute caching avoid unnecessary repeated API calls; the code includes 56 named office choices, pagination, response validation and a 15-second request timeout.

**Stack:** Python, Streamlit, REST APIs, JSON.

[GitHub](https://github.com/chassbarker/fbi-wanted-lookup-web) | [Official FBI API documentation](https://www.fbi.gov/wanted/api) | [REST API endpoint](https://api.fbi.gov/wanted/v1/list)

<details>
<summary>Technical details and evidence</summary>

- Built an API integration with field office and poster classification filters, HTTP query parameters, pagination, and parsing of JSON responses.
- Implemented five-minute request caching and form-based requests to reduce unnecessary API traffic.
- Handled timeouts, HTTP and network errors, invalid JSON or response schemas, and empty search results.
- Displays public case descriptions and links to official FBI listings; independently developed and not affiliated with the FBI.

</details>

## Academic Cloud and Data Engineering Projects

### Big Data Analytics | Northwest Vista College

- Investigated an OpenSearch issue and verified **19 indexed records** using the AWS CLI; recognized by Professor Matthew Burch for independent troubleshooting.
- Built streaming data workflows and validated sensor records after a schema change; queried **344,912 sales records** in Redshift.

<details>
<summary>Data engineering tools and coursework evidence</summary>

- Troubleshot an OpenSearch Dashboards failure after Amazon Cognito sign-in by investigating Amazon Data Firehose delivery and Lambda transformation settings. Used the AWS CLI to confirm 19 web server log records were indexed. Recognized by Professor Matthew Burch for independent troubleshooting.
- Configured a streaming data pipeline with Amazon Kinesis Data Streams, AWS Glue, Apache Hudi, and Amazon S3. Validated four simulated sensor records in Amazon Athena after a schema change.
- Processed partitioned log datasets using Amazon EMR, Apache Hive, and Hadoop; queried 344,912 sales records in Amazon Redshift.
- Used AWS Step Functions and Athena for data-processing workflows.

</details>

### AWS Cloud Security Builder Project | NETC 4388 Capstone

- Designed AWS network and security infrastructure; migrated a MariaDB database to RDS, preserving **all 25 original orders** and validating new orders after migration.

<details>
<summary>Cloud architecture and migration details</summary>

- Built an AWS VPC with public and private subnets, route tables, security groups, and a bastion host.
- Configured S3 bucket policies, versioning, access logging, and server-side encryption.
- Migrated a MariaDB application database to Amazon RDS, preserving all 25 original orders and verifying that the application could place new orders after migration.
- Documented the infrastructure setup and test results.

</details>

## Professional Experience

**Web Development Intern | Public Alliance | Hybrid | June 2025 to May 2026**

- Built and tested a client-editable WordPress carousel using PHP and Advanced Custom Fields so the client could update images and buttons within WordPress instead of editing source code. The feature was approved and deployed to production.
- Recognized by a managing partner for independently finding, fixing and verifying a website issue.

<details>
<summary>Additional internship accomplishments and tools</summary>

Completed an 11-month hybrid internship, including the summer cooperative education experience, using WordPress, Elementor, ACF, PHP, HTML, CSS, and JavaScript.

- Built and tested a client-editable WordPress carousel for TRC4 using a custom PHP shortcode and Advanced Custom Fields; the feature was approved and deployed to production.
- Created a TRC4 banner that the team used and supported Sitterle Homes website maintenance.
- Independently reviewed website functionality, tested links and buttons, identified a broken link, and verified the fix. Recognized by a managing partner for initiative and independent problem-solving.
- Supported Milberger’s content and on-page SEO updates, improving internal links and image alt text with SmartCrawl.

</details>

**Remote work | QVC | Customer Order Specialist | May 2020 to January 2024**  
Resolved order and account discrepancies using multiple software applications in a fully remote environment. This experience, combined with my hybrid internship, developed my ability to work independently and collaborate with distributed teams.

## Additional Projects

### Private Career Management & Analytics Application

Private Python and Streamlit application for job tracking, matching analytics, interview review, and document generation, with Supabase storage integration, SQL migrations, and automated tests.

**Stack:** Python, Streamlit, SQLite, Supabase, PostgreSQL, pytest, GitHub Actions.

*Private repository. Source code and personal records are not publicly shared; cloud deployment and remote security-policy validation are not claimed here.*

<details>
<summary>Implementation details</summary>

- Built job tracking, matching and analytics modules, interview review tools, and document-generation and export workflows.
- Developed a Supabase-backed cloud storage adapter and PostgreSQL schema migrations with owner-scoped Row Level Security policies, alongside local SQLite persistence.
- Added automated tests for matching, analytics, cloud storage, data handling, compensation, and interview workflows, with GitHub Actions CI.
- Designed the project to keep personal career information private; any public demonstration would use synthetic data.

</details>

### Career HQ | Career Management Platform (in development)

Responsive career-management frontend prototype with system architecture, design documentation, and a roadmap. Supabase, AWS, and AI features are planned, not yet implemented in the public prototype.

[Live frontend demo](https://chassbarker.github.io/career-hq/) | [GitHub](https://github.com/chassbarker/career-hq) | [Architecture documentation](https://github.com/chassbarker/career-hq/blob/main/docs/SYSTEM_ARCHITECTURE.md)

<details>
<summary>Development roadmap and design documentation</summary>

- Built a responsive landing page, design system, and mobile navigation; documented releases and development changes.
- Developed product requirements, system architecture, database design, security planning, accessibility guidelines, coding standards, and a phased roadmap.
- Planned Supabase Authentication, PostgreSQL, Row Level Security, AWS integrations, and AI-assisted career tools. These backend and AI features are not yet implemented in this public prototype.

</details>

## Technical Skills

<details>
<summary>Full technical skills inventory</summary>

| Area | Tools and experience |
| --- | --- |
| Programming and scripting | Python, JavaScript, SQL, PHP, Bash, PowerShell, Node.js, HTML, CSS |
| Cloud infrastructure and security | AWS EC2, VPC, subnets, route tables, NAT gateways, security groups, bastion hosts, IAM, S3, RDS, CloudWatch, encryption, least-privilege access, PostgreSQL Row Level Security, CORS |
| Data engineering and analytics | PostgreSQL, MariaDB, AWS Glue, Athena, Redshift, EMR, Step Functions, Amazon Data Firehose, Kinesis Data Streams, OpenSearch Service, Apache Hudi, Hive, Hadoop, ETL, streaming and distributed processing, data transformation and validation |
| DevOps and automation | Docker, Docker Compose, NGINX, Terraform, AWS SAM, CloudFormation, Git, GitHub, GitHub Actions, CI/CD, infrastructure as code, Linux, SSH, AWS CLI, load balancing, health checks, session affinity, reverse proxy configuration, failover and recovery testing |
| Applications and APIs | AWS Lambda, API Gateway, DynamoDB, Supabase, Supabase Auth, Amazon Cognito, REST APIs, WordPress, Elementor, ACF, custom PHP shortcodes, responsive interfaces |
| Software testing | Selenium WebDriver (Python), pytest, Node.js test runner, Mocha, Chai, automated browser and backend testing, Docker smoke tests, load-balancing integration tests, WebSocket handshake testing, API testing, regression testing, manual functional and end-to-end testing |
| Machine learning and conversational AI | scikit-learn, Isolation Forest, NumPy, Streamlit, Amazon Lex, Amazon SageMaker |
| Troubleshooting and engineering practices | Root cause analysis, log analysis, debugging, system monitoring, technical documentation, independent problem-solving |
| Web hosting and domains | GitHub Pages, Streamlit Community Cloud, DNS, Apache HTTP Server, SSL/TLS, HTTPS |
| Developer tools | Visual Studio Code, ChatGPT, GitHub Copilot, OpenAI Codex |

**Continuing to learn:** Docker, Kubernetes, cloud automation, and DevOps workflows.

</details>

## Education and Credentials

**Northwest Vista College | San Antonio, TX**

- **Bachelor of Applied Technology, Cloud Computing** | December 2026 | Graduated with Honors
  - Cumulative GPA: 3.72/4.00
  - Upper-division Cloud Computing GPA: 4.00/4.00
  - Maintained a 4.00 GPA across the final 50 credit hours.
  - Earned seven AWS Academy digital badges.
- **Associate of Applied Science, Digital Media** | August 15, 2025 | Cum Laude
- **Level 1 Certificate, Digital Media** | August 15, 2025

<details>
<summary>Additional awards, honors, college involvement and coursework</summary>

**Occupational Skills Awards**

- Publishing for Digital Media | August 15, 2025
- Social Media Content Creation | August 15, 2025
- Web, Digital Design & Development | August 15, 2025
- Web, Digital Design & Development II | August 15, 2025
- Web Designer | August 8, 2024

## Honors and Recognition

- **Graduated with Honors** | BAT in Cloud Computing, Northwest Vista College | 2026
- **Cum Laude** | AAS in Digital Media, Northwest Vista College | 2025
- **Creative Problem-Solving Skills Badge** | Northwest Vista College | August 8, 2025 | 10 participation hours recorded

## College Involvement

**Member, NVC AI and Cloud Club | Northwest Vista College | June 2026–Present**

- Attended club meetings in September and October 2026.
- Attended the Student Enterprise Network Project event on September 3, 2026.
- Attended the Learn IP Subnetting workshop on September 10, 2026.

## Coursework and Training

Hands-on coursework includes cloud architecture and operations, SageMaker machine learning, and analytics with Athena, Glue, Redshift, EMR, and Hive.

[Amazon Lex Appointment Chatbot video demo](https://www.youtube.com/watch?v=0P_Qbqcrrw4)

</details>

## AWS Academy Digital Badges

**Data Engineering · Machine Learning for NLP · Cloud Architecting · Cloud Operations · Cloud Security Foundations · Engineering Operations Technicians · Machine Learning Foundations**

<details>
<summary>View all seven AWS Academy badges and credential links</summary>

<div align="center">

## 🏅 AWS Academy Graduate

<table>
<tr>

<td align="center">
<strong>Data Engineering</strong><br>
<a href="https://www.credly.com/badges/f4e12459-755f-47db-9e74-30ce2c2e8059/public_url" title="AWS Academy Graduate - Data Engineering - Training Badge">
<img src="https://images.credly.com/size/680x680/images/8a28a66c-151d-4f2d-b021-ca7d3e146437/blob" width="100"/>
</a>
</td>

<td align="center">
<strong>Machine Learning for NLP</strong><br>
<a href="https://www.credly.com/badges/0f1e95a8-66cf-4341-9665-7b36867eaa3e" title="AWS Academy Graduate - Machine Learning for Natural Language Processing">
<img src="https://images.credly.com/images/683b2e3c-0d28-42a2-ab84-7203a209f9d0/blob" width="100"/>
</a>
</td>

<td align="center">
<strong>Cloud Architecting</strong><br>
<a href="https://www.credly.com/earner/earned/badge/7516a435-8d4d-46a3-9fe4-501c6513bec5" title="AWS Academy Cloud Architecting">
<img src="https://images.credly.com/size/128x128/images/fcafd0c9-42da-4703-a191-0c397203dc1b/blob" width="100"/>
</a>
</td>

</tr>

<tr>
<td><br></td>
<td><br></td>
<td><br></td>
</tr>

<tr>

<td align="center">
<strong>Cloud Operations</strong><br>
<a href="https://www.credly.com/earner/earned/badge/930fcbb1-28c6-4319-929d-90fd0437c132" title="AWS Academy Cloud Operations">
<img src="https://images.credly.com/size/128x128/images/07e7ba52-aea4-431f-ba2d-a4113efd1d5a/blob" width="100"/>
</a>
</td>

<td align="center">
<strong>Cloud Security Foundations</strong><br>
<a href="https://www.credly.com/earner/earned/badge/6fba5143-dda2-4393-bde7-5f28a73f16b3" title="AWS Academy Cloud Security Foundations">
<img src="https://images.credly.com/size/128x128/images/7f7ea828-a10d-44f8-8baa-58a9c1af7671/blob" width="100"/>
</a>
</td>

<td align="center">
<strong>Engineering Operations Tech</strong><br>
<a href="https://www.credly.com/earner/earned/badge/8dbcef68-1083-4edf-85b4-f8ad560babeb" title="AWS Academy Engineering Operations Technicians">
<img src="https://images.credly.com/size/128x128/images/42676763-0f40-42e2-8ddb-a0005a572759/blob" width="100"/>
</a>
</td>

</tr>

<tr>
<td><br></td>
<td><br></td>
<td><br></td>
</tr>

<tr>

<td align="center">
<strong>Machine Learning Foundations</strong><br>
<a href="https://www.credly.com/earner/earned/badge/638248ab-ae91-4845-b57e-43b7984cad61" title="AWS Academy Machine Learning Foundations">
<img src="https://images.credly.com/size/128x128/images/727c2754-d727-4e27-a1aa-3de2425ce239/blob" width="100"/>
</a>
</td>

<td></td>
<td></td>

</tr>
</table>

<br>

**Data Engineering • Machine Learning for NLP • Cloud Architecting • Cloud Operations • Cloud Security Foundations • Engineering Operations Technicians • Machine Learning Foundations**

</div>

</details>

---

**Always learning. Always building. Always improving.**
