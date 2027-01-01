# Data Factory Hourly Pipeline

## Overview

Create an Azure Data Factory pipeline that periodically loads multiple retail sources using a watermark, parallel source iteration, retry behavior, and failure alerts.

## Objectives

- Build a parameterized ingestion pipeline.
- Add an hourly trigger.
- Use Lookup to read the last-loaded watermark.
- Use ForEach to process multiple sources.
- Support source-specific parameters.
- Configure retries and timeouts.
- Capture failures and send an alert.
- Maintain an audit of pipeline runs.

## Deliverables

- ARM template or export of the ADF pipeline
- Pipeline and dataset JSON or equivalent IaC
- Trigger configuration
- Parameter definitions
- Lookup and watermark logic
- Failure alert configuration
- Run screenshots or logs
- Setup and deployment instructions

## Suggested Parameters

- Source system
- Source container or folder
- Source file pattern
- Target table or folder
- Source type
- Incremental date column
- Default start watermark

## Suggested Workflow

1. Create source files or tables with a load timestamp.
2. Store the last successful watermark in metadata control storage.
3. Build a Lookup activity to read the watermark.
4. Build a ForEach activity over an array of source configurations.
5. Copy only records newer than the watermark.
6. Update the watermark only after successful completion.
7. Configure retries for transient copy failures.
8. Implement failure notification using Logic Apps, webhook, or Azure Monitor.

## Acceptance Criteria

- The trigger runs hourly.
- Multiple sources execute through one parameterized pipeline.
- The watermark prevents reloading older records.
- Failed activities are retried.
- Alerts identify the failed source and pipeline run.
- Successful reruns preserve the metadata state.

## AI-Assisted Step-by-Step Build

### 1. Map source-to-target flows

Ask the AI to turn a list of source systems into a source configuration table containing source name, path, key, watermark column, target, and retry policy.

Validate source names and paths against real or representative resources.

### 2. Define metadata storage

Ask the AI for a control-table design with pipeline name, source name, watermark, last run time, status, and error message.

Create the table manually and verify that each source has a single watermark record.

### 3. Create datasets and linked services

Ask for parameterized dataset definitions. Use parameters instead of duplicating one dataset per source.

Review credentials and ensure no secrets are stored in exported JSON.

### 4. Build Lookup

Ask the AI to build a Lookup activity that reads the last successful watermark. Separate the high-level design from generated ADF JSON and review the JSON yourself.

Test first run with a default watermark.

### 5. Build ForEach

Ask for a ForEach over a parameter array or metadata lookup. Enable sequential or parallel execution only after estimating source dependencies.

### 6. Implement incremental copy

Ask for Copy activity expressions that compare source timestamps with the Lookup watermark. Add a clear source filter.

Test with one old record and one new record.

### 7. Update the watermark

Ask the AI to add a post-success update operation. Ensure the watermark updates only after the complete source run succeeds.

Do not update a global watermark before dependent work finishes.

### 8. Configure retries

Ask for retry settings for transient copy failures. Choose retry count and interval based on realistic source behavior.

Test a retry using a recoverable failure, not only a successful run.

### 9. Add alerts

Ask the AI for an Azure Monitor, Logic App, or webhook alert design. Include pipeline name, run ID, source, failed activity, and timestamp.

Do not include credentials or row-level sensitive data in the alert.

### 10. Schedule hourly

Ask for an hourly trigger and timezone guidance. Add start time and overlap settings intentionally.

Verify that the trigger cannot launch overlapping runs when the pipeline is too slow.

### 11. Validate reruns

Ask the AI for an end-to-end test checklist. Run success, partial failure, full failure, and rerun scenarios.
