# Hi, I'm Chassidy Barker 👋

### Cloud Computing | Data Engineering | AWS | DevOps | AI Applications | Software Development

I'm a self-directed problem solver and Cloud Computing graduate with honors from Northwest Vista College, with a 3.72 cumulative GPA, a 4.00 upper-division Cloud Computing GPA, and seven AWS Academy digital badges.

I'm passionate about troubleshooting, automation, and solving complex technical problems. My hands-on experience spans cloud engineering, data engineering, DevOps, AI applications, software development, and automated testing, including independent projects built with Python, AWS, and GitHub Actions.

I also completed an 11-month hybrid web development internship, where I independently solved technical challenges and developed client-facing solutions deployed to production.

I believe in understanding the root cause of problems, following industry best practices, thoroughly testing solutions, and continuously improving. I love technology and get a little obsessed with solving problems!

I'm seeking early-career cloud, data engineering, DevOps, AI, or software development opportunities in San Antonio or remotely.

[Portfolio](https://www.chassidybarker.com/) | [LinkedIn](https://www.linkedin.com/in/chassidybarker) | [Credly](https://www.credly.com/users/chassidy-barker) | [Email](mailto:chassidybarker@gmail.com)

## Video Demonstrations

- [Python and Selenium End-to-End Automation](https://youtu.be/46lEfgx2a-s): Automated sign-in, appointment creation, editing, cancellation, and verification against the deployed AI Appointment Scheduler.
- [Amazon Lex AI Appointment Chatbot](https://www.youtube.com/watch?v=0P_Qbqcrrw4): Demonstration of my academic conversational appointment-booking project using Amazon Lex, AWS Lambda, and Amazon Cognito.

## Featured Projects

### 🔎 AI Log Anomaly Detector

Python ML pipeline that flags unusual system logs with Isolation Forest and assigns separate rule-based severity levels to help prioritize review.

**Stack:** Python, scikit-learn, NumPy, Streamlit, Docker, pytest, GitHub Actions.

- Built an interactive dashboard with sample, paste, and upload inputs, adjustable detection settings, and CSV/JSON exports.
- Added automated tests, CodeQL scanning, and dependency monitoring.
- Containerized the dashboard with a non-root runtime and health check; CI builds the image and tests CLI analysis and dashboard readiness.
- Verified the Docker dashboard locally with sample log analysis and a CSV download.

**Troubleshooting example:** When localhost refused to connect, I checked `docker ps -a` and found that no container existed. I started the image with port 8501 mapped to localhost, then verified the container was healthy and the dashboard worked.

[Live Demo](https://chass-ai-log-anomaly-detector.streamlit.app/) | [GitHub](https://github.com/chassbarker/ai-log-anomaly-detector)

### 🤖 AI Appointment Scheduler V2.0

Full-stack appointment application with Supabase authentication and PostgreSQL, an AWS serverless scheduling layer, and a conversational booking interface.

**Stack:** JavaScript, HTML/CSS, Supabase, PostgreSQL, AWS Lambda, API Gateway, Terraform, IAM, CloudWatch, GitHub Actions, Python, Selenium WebDriver.

- Built appointment CRUD, search/filtering, date validation, and user-specific access through Row Level Security.
- Added conversational booking, rescheduling, and cancellation with explicit confirmation.
- Defined the AWS API and Lambda infrastructure with Terraform and added CloudWatch logging.
- Added automated application and scheduling tests with GitHub Actions CI.
- Developed and ran five Python Selenium WebDriver checks in Microsoft Edge covering navigation, login-field visibility, and required-field form validation; documented and troubleshot browser automation failures. [View Selenium tests](https://github.com/chassbarker/ai-appointment-scheduler/blob/main/test_selenium.py).
- Expanded browser automation with an authenticated Selenium end-to-end test that logs in, creates, edits, and cancels a test appointment, then verifies the resulting history. Added demo-friendly pauses and best-effort credential masking; the local recording-mode test passed in about 26 seconds. [View Selenium E2E Test Code](https://github.com/chassbarker/ai-appointment-scheduler/blob/main/tests/test_selenium_e2e.py). [Watch the Selenium E2E video demo](https://youtu.be/46lEfgx2a-s).

The conversational interface uses a deterministic flow; connecting an AI language model is a future improvement.

[Live Demo](https://chassbarker.github.io/ai-appointment-scheduler/) | [GitHub](https://github.com/chassbarker/ai-appointment-scheduler)

### ☁️ Serverless Intelligent Contact System

AWS serverless contact application that validates submissions, classifies inquiries with rules, and stores them in DynamoDB.

**Stack:** Node.js, AWS Lambda, API Gateway, DynamoDB, AWS SAM, IAM, CloudWatch, GitHub Actions.

- Built client-side and server-side validation with rule-based inquiry classification.
- Defined infrastructure with AWS SAM, least-privilege permissions, restricted CORS, and API throttling.
- Added privacy-conscious logging and CloudWatch error monitoring.
- Automated Node.js tests, SAM validation, and application builds in CI.

[Live Demo](https://chassbarker.github.io/serverless-intelligent-contact-system/frontend/) | [GitHub](https://github.com/chassbarker/serverless-intelligent-contact-system)

### FBI Public Case Explorer

Python and Streamlit application adapted from an API coursework project that retrieves public case listings from the FBI's REST API.

**Stack:** Python, Streamlit, REST APIs.

- Implemented field office search, pagination, request caching, and error handling.
- Displays case descriptions and links to official FBI listings.

[GitHub](https://github.com/chassbarker/fbi-wanted-lookup-web)

## Academic Cloud and Data Engineering Projects

### Big Data Analytics | Northwest Vista College

- Troubleshot an OpenSearch Dashboards failure after Amazon Cognito sign-in by investigating Amazon Data Firehose delivery and Lambda transformation settings. Used the AWS CLI to confirm 19 web server log records were indexed. Recognized by Professor Matthew Burch for independent troubleshooting.
- Configured a streaming data pipeline with Amazon Kinesis Data Streams, AWS Glue, Apache Hudi, and Amazon S3. Validated four simulated sensor records in Amazon Athena after a schema change.
- Processed partitioned log datasets using Amazon EMR, Apache Hive, and Hadoop; queried 344,912 sales records in Amazon Redshift.
- Used AWS Step Functions and Athena for data-processing workflows.

### AWS Cloud Security Builder Project | NETC 4388 Capstone

- Built an AWS VPC with public and private subnets, route tables, security groups, and a bastion host.
- Configured S3 bucket policies, versioning, access logging, and server-side encryption.
- Migrated a MariaDB application database to Amazon RDS, preserving all 25 original orders and verifying that the application could place new orders after migration.
- Documented the infrastructure setup and test results.

## Technical Skills

| Area | Tools and experience |
| --- | --- |
| Programming and scripting | Python, JavaScript, SQL, PHP, Bash, PowerShell, Node.js, HTML, CSS |
| Cloud infrastructure and security | AWS EC2, VPC, subnets, route tables, NAT gateways, security groups, bastion hosts, IAM, S3, RDS, CloudWatch, encryption, least-privilege access, PostgreSQL Row Level Security, CORS |
| Data engineering and analytics | PostgreSQL, MariaDB, AWS Glue, Athena, Redshift, EMR, Step Functions, Amazon Data Firehose, Kinesis Data Streams, OpenSearch Service, Apache Hudi, Hive, Hadoop, ETL, streaming and distributed processing, data transformation and validation |
| DevOps and automation | Docker, Terraform, AWS SAM, CloudFormation, Git, GitHub, GitHub Actions, CI/CD, infrastructure as code, Linux, SSH, AWS CLI |
| Applications and APIs | AWS Lambda, API Gateway, DynamoDB, Supabase, Supabase Auth, Amazon Cognito, REST APIs, WordPress, Elementor, ACF, custom PHP shortcodes, responsive interfaces |
| Software testing | Selenium WebDriver (Python), pytest, Node.js test runner, Mocha, Chai, automated browser and backend testing, Docker smoke tests, API testing, regression testing, manual functional and end-to-end testing |
| Machine learning and conversational AI | scikit-learn, Isolation Forest, NumPy, Streamlit, Amazon Lex, Amazon SageMaker |
| Troubleshooting and engineering practices | Root cause analysis, log analysis, debugging, system monitoring, technical documentation, independent problem-solving |
| Web hosting and domains | GitHub Pages, Streamlit Community Cloud, DNS, Apache HTTP Server, SSL/TLS, HTTPS |
| Developer tools | Visual Studio Code, ChatGPT, GitHub Copilot, OpenAI Codex |

**Continuing to learn:** Docker, Kubernetes, cloud automation, and DevOps workflows.

## Professional Experience

**Web Development Intern | Public Alliance | Hybrid | June 2025 to May 2026**  
Completed an 11-month hybrid internship, including the summer cooperative education experience, using WordPress, Elementor, ACF, PHP, HTML, CSS, and JavaScript.

- Built and tested a client-editable WordPress carousel for TRC4 using a custom PHP shortcode and Advanced Custom Fields; the feature was approved and deployed to production.
- Created a TRC4 banner that the team used and supported Sitterle Homes website maintenance.
- Independently reviewed website functionality, tested links and buttons, identified a broken link, and verified the fix. Recognized by a managing partner for initiative and independent problem-solving.
- Supported Milberger’s content and on-page SEO updates, improving internal links and image alt text with SmartCrawl.

**Remote work | QVC | Customer Order Specialist | May 2020 to January 2024**  
Resolved order and account discrepancies using multiple software applications in a fully remote environment. This experience, combined with my hybrid internship, developed my ability to work independently and collaborate with distributed teams.

## Education and Credentials

**Northwest Vista College | San Antonio, TX**

- **Bachelor of Applied Technology, Cloud Computing** | December 2026 | Graduated with Honors
  - Cumulative GPA: 3.72/4.00
  - Upper-division Cloud Computing GPA: 4.00/4.00
  - Maintained a 4.00 GPA across the final 50 credit hours.
  - Earned seven AWS Academy digital badges.
- **Associate of Applied Science, Digital Media** | August 15, 2025 | Cum Laude
- **Level 1 Certificate, Digital Media** | August 15, 2025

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


---

**Always learning. Always building. Always improving.**
