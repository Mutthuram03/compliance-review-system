# Student Compliance Review System

**A Local-First, Capability-Gated, Evidence-Verified Academic Submission Review Platform**

## Overview

The Student Compliance Review System is a Python-based platform designed to review and evaluate student academic submissions through structured, evidence-based validation.

The system focuses on assessing academic submissions across multiple dimensions, including citation integrity, report structure, code quality, and Responsible AI disclosures.

It aims to provide transparent, traceable, and consistent review outcomes by associating findings with supporting evidence and maintaining an auditable record of review activities.

The platform follows a local-first architecture, modular review capabilities, and capability-gated operations to support controlled and reliable academic submission evaluation.

## Core Capabilities

### 1. Citation Integrity Review
- Evaluate citations and references in academic submissions.
- Identify citation inconsistencies and potential integrity issues.
- Support evidence-based citation validation.

### 2. Code Quality Assessment
- Analyze submitted Python code.
- Identify potential code quality and structural issues.
- Generate structured review findings.

### 3. Report Structure Validation
- Evaluate the organization of academic reports.
- Check required sections and structural elements.
- Identify missing or inconsistent report components.

### 4. Responsible AI Disclosure Review
- Evaluate disclosures related to AI-assisted academic work.
- Identify incomplete or missing AI usage disclosures.
- Support responsible AI usage verification.

### 5. Evidence-Based Review
- Associate review findings with supporting evidence.
- Improve transparency and traceability of evaluation results.
- Support structured reviewer feedback.

### 6. Audit Logging
- Maintain records of review-related activities.
- Support append-only audit log permissions.
- Improve accountability and traceability.

## System Architecture

The application follows a modular architecture in which individual review capabilities are maintained independently.

```text
Student Compliance Review System
|
+-- Submission Processing
|
+-- Review Capabilities
|   |
|   +-- Citation Integrity
|   +-- Code Quality
|   +-- Report Structure
|   +-- Responsible AI Disclosure
|
+-- Evidence Verification
|
+-- Audit Logging
|
+-- Database and Persistence
|
+-- Streamlit Dashboard
```

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| User Interface | Streamlit |
| Database | SQLite / MySQL components |
| Database Migrations | Alembic |
| Dependency Management | uv |
| Configuration | YAML |
| Version Control | Git and GitHub |
| Testing | pytest |

## Project Structure

```text
compliance-review-system/
|
+-- .github/
+-- data/
+-- docs/
+-- migrations/
+-- scripts/
+-- skills/
|   |
|   +-- citation-integrity/
|   |   +-- v1/
|   |   +-- v2/
|   |
|   +-- code-quality/
|   |   +-- v1/
|   |   +-- v2/
|   |
|   +-- rai-disclosure/
|   |   +-- v1/
|   |   +-- v2/
|   |
|   +-- report-structure/
|       +-- v1/
|       +-- v2/
|
+-- src/
|   +-- compliance_review/
|
+-- tests/
|
+-- .env.example
+-- .gitignore
+-- alembic.ini
+-- ARCHITECTURE.md
+-- INSTRUCTIONS.md
+-- PRD.md
+-- pyproject.toml
+-- README.md
+-- uv.lock
```

## Prerequisites

Ensure the following tools are installed:

- Python version specified in `.python-version`
- Git
- uv package manager

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Mutthuram03/compliance-review-system.git

cd compliance-review-system
```

### 2. Install Dependencies

Install the project dependencies using uv:

```bash
uv sync
```

### 3. Configure Environment Variables

Create a local environment configuration file:

```bash
copy .env.example .env
```

Update the environment variables according to your local configuration.

Do not commit `.env` files, credentials, or API keys.

### 4. Run the Application

Launch the Streamlit dashboard:

```bash
uv run streamlit run src/compliance_review/dashboard/app.py
```

Alternatively, use the provided wrapper:

```bash
uv run python scripts/run_dashboard.py
```

## Database Configuration

The project uses database migrations managed through Alembic.

An additional manual migration is provided for enforcing append-only permissions on the audit log.

For MySQL deployments, a database administrator must execute:

```sql
REVOKE UPDATE, DELETE
ON compliance_review.audit_log
FROM 'app_user'@'%';

GRANT INSERT, SELECT
ON compliance_review.audit_log
TO 'app_user'@'%';
```

These permissions restrict the application user from modifying or deleting existing audit records.

The grants are applied manually and are not executed automatically by Alembic.

## Testing

Run the test suite using:

```bash
uv run pytest
```

## Design Principles

The system is developed around the following principles:

- **Local-First Architecture:** Prioritize local processing and controlled data handling.
- **Capability-Gated Operations:** Restrict functionality according to defined capabilities.
- **Evidence-Based Evaluation:** Associate findings with verifiable supporting evidence.
- **Auditability:** Maintain traceable records of review activities.
- **Modularity:** Separate review capabilities into independently maintained components.
- **Versioned Skills:** Maintain versioned definitions for individual review capabilities.

## Development Roadmap

- [ ] Complete core submission review workflows.
- [ ] Improve citation integrity validation.
- [ ] Enhance code quality assessment.
- [ ] Expand report structure validation.
- [ ] Improve Responsible AI disclosure evaluation.
- [ ] Strengthen evidence verification mechanisms.
- [ ] Expand automated testing.
- [ ] Improve dashboard functionality and usability.
- [ ] Validate security and deployment configurations.

## Project Documentation

Additional technical documentation is available in the repository:

- `PRD.md` - Product requirements and functional specifications.
- `ARCHITECTURE.md` - System architecture and design decisions.
- `INSTRUCTIONS.md` - Development and execution instructions.
- `docs/` - Supporting project documentation.

