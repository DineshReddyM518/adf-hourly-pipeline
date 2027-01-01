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
