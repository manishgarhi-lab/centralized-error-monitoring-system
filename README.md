# Centralized Error Monitoring & Alerting System

A centralized error monitoring and alerting system built using **n8n, Google Sheets, Telegram, and Gmail**.

This project captures workflow failures, processes error information, stores error records, and sends notifications to help identify and resolve automation issues.

## 1. Business Problem

Automation workflows can fail due to:
- Invalid input data
- API errors
- Authentication and permission failures
- Connection problems
- Request timeouts
- Workflow execution errors

Without centralized monitoring, identifying and tracking these failures becomes difficult.

## 2. Project Objectives

- Capture workflow execution failures.
- Identify the failed node and error type.
- Classify errors by category and severity.
- Store error records in Google Sheets.
- Send alerts through Telegram and Gmail.
- Track retry-related information.

## 3. Technology Stack

- n8n – Workflow automation and error processing
- Google Sheets – Error log database
- Telegram – Instant error notifications
- Gmail – Email notifications
- JavaScript – Error data processing and classification

## 4. System Architecture

1. Main workflow encounters an error.
2. Error Trigger captures the failure.
3. JavaScript Code Node processes error information.
4. Error details are stored in Google Sheets.
5. Telegram and Gmail notifications are sent.

## 5. Error Classification

The system identifies error categories such as:

- VALIDATION
- DUPLICATE
- API_ERROR
- TIMEOUT
- AUTH_PERMISSION
- RATE_LIMIT
- CONNECTION
- WORKFLOW_ERROR

## 6. Error Severity

- LOW – Validation and duplicate errors.
- MEDIUM – General workflow, API and timeout errors.
- HIGH – Authentication failures and selected critical errors.

Severity is assigned using predefined rules and error-message patterns. It is not a complete business-impact assessment.

## 7. Error Logging

Google Sheets stores important error information, including:

- Error ID
- Execution ID
- Workflow Name
- Error Type
- Error Message
- Failed Node
- Timestamp
- Error Status
- Error Severity
- Execution URL
- Error Description
- Workflow ID
- Retry Of

## 8. Notification System

The system sends error notifications through:

- Telegram alerts
- Gmail alerts

Notifications include important error details and an execution link when available.

## 9. Retry Monitoring

The system supports tracking retry-related information using the `Retry_Of` field.

This helps associate a retry execution with the earlier failed execution when the required information is available.

## 10. Testing

Core tests performed include:

- Workflow error capture
- Error classification
- LOW and MEDIUM severity cases
- HIGH severity authentication error case
- Google Sheets error logging
- Telegram notifications
- Gmail notifications
- Multiple error records
- Retry reference tracking

Some production-level checks, including independent monitoring of monitoring-workflow failures, require further verification.

## 11. Project Files

- `CI_Error_Monitoring_System.json` – Workflow export
- `Error_Monitoring_Portfolio[1].json` – Sanitized portfolio workflow export
- `Document 13.pdf` – Technical documentation
- `Centralized_Error_Monitoring_Testing_Report.docx` – Testing report
- `error.png` – Workflow screenshot

## 12. Security

- Portfolio workflow exports are sanitized.
- Demonstration data should be dummy data.
- Credentials, API keys, tokens and private information must not be published.
- Real student or customer data must not be used in public demonstrations.

## 13. Future Improvements

- Independent monitoring of the monitoring workflow
- Automated error resolution
- Advanced error analytics dashboard
- Improved retry management
- Error trends and reporting

## Author

**Manish Kumar**

GitHub: https://github.com/manishgarhi-lab

---

*This project was developed as a practical workflow automation and error monitoring portfolio project using n8n.*
