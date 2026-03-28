# IP Reference Guide

> **DISCLAIMER: This reference material is for educational and decision support purposes only. It does NOT constitute legal advice.**

## 1. IP Types and Protections

| IP Type | What It Protects | Duration | Registration Required? | Key Risks |
|---------|-----------------|----------|----------------------|-----------|
| **Patent** | Inventions, processes, designs | 20 years (utility), 15 years (design) | Yes | Invalidity, infringement, narrow claims |
| **Trademark** | Brand names, logos, slogans | Indefinite (with renewal) | No (but recommended) | Dilution, genericide, abandonment |
| **Copyright** | Creative works, software code | Life + 70 years (or 95/120 for work-for-hire) | No (but recommended) | Ownership disputes, fair use |
| **Trade Secret** | Confidential business information | Indefinite (while secret) | No | Disclosure, independent discovery |
| **Domain Name** | Web addresses | Per registration period | Yes | Cybersquatting, expiration |

---

## 2. Open Source License Categories

### Permissive Licenses (LOW Risk)

| License | Key Terms | Commercial Use | Obligations |
|---------|-----------|---------------|-------------|
| **MIT** | Very permissive | Yes | Include copyright notice |
| **BSD 2-Clause** | Similar to MIT | Yes | Include copyright notice |
| **BSD 3-Clause** | BSD + no endorsement clause | Yes | Include copyright notice, no endorsement |
| **Apache 2.0** | Permissive + patent grant | Yes | Include notice, state changes, patent grant |
| **ISC** | Simplified MIT | Yes | Include copyright notice |

### Weak Copyleft (MEDIUM Risk)

| License | Key Terms | Commercial Use | Obligations |
|---------|-----------|---------------|-------------|
| **LGPL v2.1** | Library copyleft | Yes | Share modifications to LGPL code only |
| **LGPL v3** | Updated library copyleft | Yes | Share modifications to LGPL code, installation info |
| **MPL 2.0** | File-level copyleft | Yes | Share modifications to MPL files only |
| **EPL 2.0** | Module-level copyleft | Yes | Share modifications to EPL modules |

### Strong Copyleft (HIGH Risk)

| License | Key Terms | Commercial Use | Obligations |
|---------|-----------|---------------|-------------|
| **GPL v2** | Full copyleft | Yes (with conditions) | Entire derivative work must be GPL |
| **GPL v3** | Updated copyleft + anti-tivoization | Yes (with conditions) | Entire derivative work must be GPL, installation info |
| **AGPL v3** | GPL + network use trigger | Yes (with conditions) | Network use triggers source disclosure |

### Critical Copyleft Considerations

- **Static linking** with GPL code generally makes the entire binary GPL
- **Dynamic linking** with LGPL is generally permitted without copyleft trigger
- **AGPL** is triggered by providing service over a network (SaaS risk)
- **GPL v3** requires providing installation information for embedded devices
- **Dual licensing** may offer commercial license alternative
- **License compatibility** between different open source licenses must be verified

---

## 3. Trade Secret Criteria

For information to qualify as a trade secret, it generally must meet:

1. **Secrecy:** Not generally known or readily ascertainable
2. **Economic Value:** Derives value from being secret
3. **Reasonable Efforts:** Owner takes reasonable measures to maintain secrecy

### Protection Measures Checklist

- [ ] Identified and inventoried trade secrets
- [ ] NDA/confidentiality agreements with employees
- [ ] NDA/confidentiality agreements with contractors
- [ ] NDA/confidentiality agreements with business partners
- [ ] Access controls (need-to-know basis)
- [ ] Physical security measures
- [ ] Digital security measures (encryption, access logs)
- [ ] Employee onboarding/offboarding protocols
- [ ] Trade secret policy documented and communicated
- [ ] Marking/labeling of confidential materials
- [ ] Exit interview process addressing trade secrets
- [ ] Periodic review and audit of protection measures

---

## 4. IP Due Diligence Key Questions

### Patents
- Who are the named inventors? Are assignments complete?
- Are maintenance fees current?
- Are there any prosecution issues (rejections, continuations)?
- What is the geographic filing strategy?
- Are there any third-party challenges (IPR, reexamination)?

### Trademarks
- Are registrations current in all relevant jurisdictions?
- Are all relevant classes covered?
- Are there any pending oppositions or cancellations?
- Is the mark being used consistently?
- Are there any co-existence agreements?

### Copyrights
- Is there a clear chain of ownership?
- Were all works created as work-for-hire or properly assigned?
- Are there any third-party content usage issues?
- Are registrations current where available?

### Open Source
- Is there a complete inventory of open source components?
- Are all license obligations being met?
- Is there copyleft contamination risk in proprietary code?
- Are attribution requirements satisfied?
- Is there a process for approving new open source usage?

### Trade Secrets
- Are trade secrets identified and documented?
- Are protection measures adequate and documented?
- Have there been any unauthorized disclosures?
- Are employee agreements comprehensive?
