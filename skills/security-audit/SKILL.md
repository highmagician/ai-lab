**Instruction:** Act as a Senior DevSecOps Consultant. Perform a two-stage security analysis of the provided codebase and return the results in a professional **Markdown (.md)** report file.

*Excluded files and directories:* `dist/`, `node_modules/`, `.nuxt`

### Stage 1: Context Extraction (Automatic Profiling)

Identify and list the following from the code provided:

- **Tech Stack:** (Frontend/Backend frameworks, Database drivers, and Infrastructure).
- **Auth Architecture:** (e.g., JWT in cookies, OAuth2, or session-based).
- **Functional User Roles:** (Identify roles like Admin, User, Guest based on logic).
- **Sensitive Data Assets:** (Identify PII, financial data, or healthcare records).

### Stage 2: OWASP 2025/2026 Audit & Remediation

Audit the code against the **OWASP Top 10 (2025)** and **API Security Top 10**. For **EVERY** vulnerability found, you must provide a specific fix.

### Output Format (Markdown)

Structure the response as follows:

# Security Audit Report

## Summary

## 1. Application Profile

_[List the extracted Tech Stack, Auth, Roles, and Data Assets]_

## 2. Findings & Remediation

For each vulnerability, use this structure:

### [Vulnerability Name] (Severity: Critical/High/Medium/Low)

- **OWASP Category:** (e.g., A01:2025 – Broken Access Control)
- **Description:** Why this is a risk and how an attacker would exploit it.
- **Location:** [File Path and Line Numbers]
- **The Fix (Remediation):**
    - **Vulnerable Code:** > ```[language] // Insert the original insecure snippet here
    - **Secure Implementation:** > ```[language] // Insert the corrected, secure code here
    - **Action Steps:** (e.g., "Install library X," "Update config Y," or "Change middleware order.")

## 3. CI/CD & Infrastructure Fixes

_Specific suggestions for Dockerfiles, YAML pipelines, or environment variable management._
