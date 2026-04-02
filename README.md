<p align="center">
  <img src="https://img.shields.io/badge/Framework-NIST%20SP%20800--50-002868?style=for-the-badge" alt="NIST"/>
  <img src="https://img.shields.io/badge/Focus-Human%20Risk-DC3545?style=for-the-badge" alt="Risk"/>
  <img src="https://img.shields.io/badge/Scope-Enterprise-0078D4?style=for-the-badge" alt="Enterprise"/>
</p>

# Security Awareness Training Program

> **Enterprise security awareness program development** — designing a comprehensive security awareness training program aligned with NIST SP 800-50 guidelines, including phishing simulations, role-based training modules, and program effectiveness metrics.

## Objective

Design and document a complete security awareness program for a mid-size organization (500-2,000 employees). This project covers program governance, training curriculum development, phishing simulation campaigns, compliance tracking, and metrics-driven program improvement — demonstrating security leadership and program management capabilities.

## Why This Matters

Human error is involved in over 80% of security breaches. A mature security awareness program is one of the most cost-effective security controls an organization can implement. Building and managing this program is a core responsibility for security leaders.

## Program Structure

```
┌─────────────────────────────────────────────────────────┐
│              Security Awareness Program                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Governance  │  │  Training   │  │  Phishing   │    │
│  │  & Policy    │  │  Modules    │  │  Simulations│    │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │
│         │                │                │            │
│  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐    │
│  │  Compliance │  │  Role-Based │  │  Metrics &  │    │
│  │  Tracking   │  │  Content    │  │  Reporting  │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Program Components

### 1. Governance & Policy

| Document | Purpose | Audience |
|----------|---------|----------|
| Security Awareness Policy | Establishes mandatory training requirements and consequences | All employees |
| Program Charter | Defines scope, objectives, roles, and executive sponsorship | Leadership |
| Annual Training Calendar | Schedules monthly topics and quarterly simulations | Security team |
| Acceptable Use Policy | Defines permitted use of company systems and data | All employees |

### 2. Training Curriculum

#### Annual Mandatory Training (All Employees)

| Module | Duration | Delivery | Frequency |
|--------|----------|----------|-----------|
| Security Fundamentals | 30 min | Online/LMS | Annual |
| Phishing Awareness | 20 min | Online/LMS | Annual |
| Password Security & MFA | 15 min | Online/LMS | Annual |
| Social Engineering Defense | 20 min | Online/LMS | Annual |
| Data Handling & Classification | 20 min | Online/LMS | Annual |
| Remote Work Security | 15 min | Online/LMS | Annual |
| Incident Reporting Procedures | 10 min | Online/LMS | Annual |

#### Role-Based Training (Targeted Groups)

| Role | Additional Training | Frequency |
|------|-------------------|-----------|
| IT Administrators | Privileged Access Security, Secure Configuration | Semi-annual |
| Developers | Secure Coding (OWASP Top 10), Code Review | Semi-annual |
| Finance/Accounting | BEC/Wire Fraud Prevention, Invoice Verification | Quarterly |
| Executives | Whale Phishing, Board-Level Cyber Risk | Quarterly |
| HR/Recruiting | Resume-Based Malware, Candidate Verification | Annual |
| New Hires | Full Security Onboarding Module | At hire |

### 3. Phishing Simulation Program

#### Campaign Types

| Campaign | Difficulty | Template Example | Target |
|----------|-----------|-----------------|--------|
| Baseline | Easy | Generic "Password Reset" email | All employees |
| Standard | Medium | Spoofed IT department email with urgency | All employees |
| Targeted | Hard | Personalized BEC from "CEO" to Finance | Finance team |
| Seasonal | Variable | Tax season W-2 request, holiday deals | All employees |

#### 12-Month Simulation Calendar

| Month | Campaign Theme | Difficulty | Target Group |
|-------|---------------|-----------|--------------|
| Jan | Password Reset Required | Easy | All |
| Feb | Tax Document Review (W-2) | Medium | All |
| Mar | IT System Upgrade Notice | Medium | All |
| Apr | Shared Document Notification | Easy | All |
| May | Vendor Invoice Approval | Hard | Finance |
| Jun | CEO Request - Wire Transfer | Hard | Finance/Exec |
| Jul | HR Benefits Update | Medium | All |
| Aug | Shipping Notification | Easy | All |
| Sep | LinkedIn Connection Request | Medium | All |
| Oct | Cybersecurity Month Challenge | Easy | All |
| Nov | Black Friday Deal Alert | Medium | All |
| Dec | Holiday Card from Partner | Medium | All |

### 4. Metrics & KPIs

#### Program Success Metrics

| Metric | Baseline (Year 0) | Target (Year 1) | Target (Year 2) |
|--------|-------------------|-----------------|-----------------|
| Phishing Click Rate | 32% | < 15% | < 8% |
| Phishing Report Rate | 5% | > 30% | > 50% |
| Training Completion Rate | 45% | > 90% | > 95% |
| Mean Time to Report Phish | 4+ hours | < 30 min | < 15 min |
| Security Incident Count (human-caused) | 24/year | < 12/year | < 6/year |
| Repeat Clickers (3+ fails) | N/A | < 10% | < 5% |

#### Reporting Dashboard Metrics

```
═══════════════════════════════════════════════════════════
              SECURITY AWARENESS PROGRAM DASHBOARD
═══════════════════════════════════════════════════════════

  Phishing Click Rate (12-month trend)
  Jan  ████████████████████████████████  32%
  Mar  ██████████████████████████        26%
  May  ██████████████████████            22%
  Jul  ████████████████████              20%
  Sep  ██████████████                    14%
  Nov  ██████████                        10%

  Training Completion:  ████████████████████░  92%
  Phishing Report Rate: ████████████████░░░░  41%
  Repeat Clickers:      ████░░░░░░░░░░░░░░░░   7%

═══════════════════════════════════════════════════════════
```

### 5. Incident Response Integration

| Trigger | Action | Responsible |
|---------|--------|-------------|
| Employee reports phishing email | Triage within 15 min, block sender domain | SOC |
| Employee clicks phishing simulation | Auto-enroll in remedial training module | Security Awareness Team |
| Employee fails 3+ simulations | Manager notification, 1-on-1 coaching | Security + HR |
| Real phishing campaign detected | Org-wide flash alert within 1 hour | Security Awareness Team |
| New threat trend identified | Develop targeted micro-training within 2 weeks | Security Awareness Team |

## Compliance Mapping

| Regulation/Framework | Awareness Requirement | Program Coverage |
|---------------------|----------------------|-----------------|
| NIST SP 800-50 | Security awareness and training program | Full alignment |
| NIST CSF (PR.AT) | Awareness and training activities | Mapped to all AT subcategories |
| ISO 27001 (A.7.2.2) | Information security awareness, education, and training | Covered |
| PCI DSS (Req 12.6) | Security awareness program for all personnel | Covered |
| HIPAA (§164.308) | Security awareness and training | Covered |
| SOX (Section 404) | Internal controls including security training | Covered |

## Key Skills Demonstrated

- Security awareness program design and governance
- Training curriculum development (role-based and general)
- Phishing simulation campaign planning and execution
- Program metrics, KPIs, and executive reporting
- Compliance mapping (NIST, ISO 27001, PCI DSS, HIPAA)
- Human risk management and behavior change methodology
- Security leadership and cross-functional program management
