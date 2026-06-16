# Help Desk Priority Assessment Matrix

## Priority Levels Overview

| Priority | Level | SLA Response | SLA Resolution | Impact |
|----------|-------|--------------|---------------|---------|
| **Critical** | P1 | 15 minutes | 2 hours | Organization / Multiple departments |
| **High** | P2 | 1 hour | 4 hours | Department / Multiple users |
| **Medium** | P3 | 4 hours | 8 hours | Single user / Important function |
| **Low** | P4 | 1 business day | 3 business days | Single user / Non-critical function |

---

## Priority Assessment Matrix

### Critical (P1) - Immediate Action Required

**Characteristics:**
- System/service completely unavailable
- Multiple users affected (5+ users)
- Critical business functions impacted
- Security breach or data loss risk
- Organization-wide service outage

**Examples:**
- Email server down (affects entire organization)
- VPN service unavailable (prevents remote work)
- Network outage affecting entire office
- Security incident or breach
- Data loss event
- Application crash affecting department operations

**Response Time:** 15 minutes
**Resolution Target:** 2 hours
**Escalation:** Immediate (to management)

---

### High (P2) - Urgent

**Characteristics:**
- Significant functionality impacted
- Multiple users affected (2-4 users) OR single user with critical role
- Business operations substantially slowed
- Workaround not immediately available
- Affects revenue-generating activity

**Examples:**
- Department's shared printer offline
- Outlook not syncing for sales team
- One user cannot access critical application
- Wi-Fi down in specific office area
- Critical software installation needed for project
- User locked out of MFA with important deadline

**Response Time:** 1 hour
**Resolution Target:** 4 hours
**Escalation:** To supervisor if not resolved in 2 hours

---

### Medium (P3) - Standard

**Characteristics:**
- Partial functionality impacted
- Single user affected
- Workaround available
- Minor business impact
- Non-urgent timeline
- Can be scheduled for specific time

**Examples:**
- Single user printer issue with alternative available
- Email configuration problem for individual user
- Software update needed (non-critical)
- Performance issue affecting one workstation
- Monitor connectivity problem
- Password reset request
- Minor software licensing question

**Response Time:** 4 hours
**Resolution Target:** 8 hours (or next business day)
**Escalation:** Only if complex or unresolved after 4 hours

---

### Low (P4) - Routine

**Characteristics:**
- Minimal or no business impact
- Informational requests
- General questions
- Non-critical enhancements
- Can wait for next available technician
- Multiple workarounds available

**Examples:**
- General IT questions
- Training or how-to requests
- Feature requests
- Cosmetic issues
- Documentation updates needed
- Account information requests
- Non-urgent software requests

**Response Time:** 1 business day
**Resolution Target:** 3 business days
**Escalation:** Not required

---

## Priority Decision Factors

### Business Impact

| Impact Level | Priority Indicator | Examples |
|---------------|--------------------|----------|
| **Critical** | Organization-wide outage | Email down, network down, security breach |
| **High** | Department impacted | Shared resource offline, team blocked |
| **Medium** | Individual blocked from work | Single user cannot perform job duties |
| **Low** | Workaround available | Feature request, general question |

### Number of Users Affected

| Users Affected | Priority Modifier |
|----------------|-------------------|
| 10+ users | +1 Priority level (raise urgency) |
| 5-9 users | Critical/High status |
| 2-4 users | High status |
| 1 user | Depends on role and impact |

### User Role / Responsibility

| Role Type | Priority Impact | Examples |
|-----------|-----------------|----------|
| **Executive** | +1 Priority level | CFO, CEO, Department VP |
| **Manager** | +0.5 Priority level | Team leads, project managers |
| **Individual Contributor** | Standard priority | General staff |
| **External User** | +0.5 Priority level | Clients, partners, vendors |

### Business Timing

| Timing Factor | Priority Adjustment |
|---------------|---------------------|
| During business hours | Standard priority |
| Before major deadline | +1 Priority level |
| During off-hours | -1 Priority level (unless critical) |
| During company event/presentation | +1 Priority level |
| Quarter-end closing | +1 Priority level for finance |

### Availability of Workaround

| Workaround Status | Priority Impact |
|-------------------|------------------|
| No workaround available | +1 Priority level |
| Partial workaround available | Standard priority |
| Complete workaround available | -1 Priority level |
| Temporary solution sufficient | Lower priority |

---

## Escalation Triggers

### Automatic Escalation

**Escalate when:**
- P1 ticket unresolved after 1 hour
- P2 ticket unresolved after 2 hours
- P3 ticket unresolved after 4 hours
- Issue requires management decision
- Vendor involvement needed
- Security incident detected
- Customer/external stakeholder involved
- Technician lacks expertise
- Resources/budget approval needed

---

## Priority Assessment Checklist

When receiving a new ticket, ask:

1. **Is the system/service completely unavailable?**
   - Yes → Consider P1/P2
   - No → Continue

2. **How many users are affected?**
   - 10+ → P1
   - 5-9 → P1/P2
   - 2-4 → P2/P3
   - 1 → P3/P4 (consider user role)

3. **Is business revenue/operations at risk?**
   - Yes → P1/P2
   - No → Continue

4. **Is there a workaround?**
   - No → Increase priority
   - Yes → Decrease priority

5. **What is the user's role/urgency?**
   - Executive/critical role → Increase priority
   - Standard role → Standard priority
   - Non-urgent → Standard/lower priority

6. **Are there security implications?**
   - Yes → P1
   - No → Continue

7. **Is there a deadline?**
   - Immediate deadline → Increase priority
   - No deadline → Standard/lower priority

---

## Priority Override Scenarios

**When to increase priority:**
- User is executive/C-level
- Multiple failed attempts by user
- Issue is security-related
- Time-sensitive business event
- Issue recurring for same user
- External customer impacted
- Media/public visibility

**When to decrease priority:**
- Adequate workaround available
- Can be scheduled for future time
- Non-business critical function
- User training/knowledge issue
- Duplicate of existing ticket
- User error vs. system issue

---

## Department-Specific Priorities

### Sales & Revenue Teams
- CRM system issues: P1
- Email problems: P2 (impacts communication)
- Performance issues: P2 (affects productivity)

### Finance & Accounting
- System access issues: P1
- Reporting issues: P2
- Excel/calculation problems: P3

### Executive
- Any issue: Consider +1 priority level
- Travel/remote access: P1
- Communication tools: P1

### Development/IT
- Server issues: P1
- Development environment: P1/P2
- Collaboration tools: P2

---

## SLA Compliance Tracking

| Priority | Response SLA | Resolution SLA | Compliance Target |
|----------|--------------|---------------|---------|
| P1 | 15 min | 2 hours | 95% |
| P2 | 1 hour | 4 hours | 90% |
| P3 | 4 hours | 8 hours | 85% |
| P4 | 1 day | 3 days | 80% |