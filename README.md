# 🔒 Security Policy Generator

> A professional GRC tool that auto-generates customized information security policies based on organizational profile, industry, size, and compliance requirements.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-View%20Site-14b8a6?style=flat-square)](https://lidigitalugc.github.io/security-policy-generator/)
[![License](https://img.shields.io/badge/License-MIT-14b8a6?style=flat-square)](LICENSE)
[![HTML](https://img.shields.io/badge/Built%20With-HTML%2FJS%2FCSS-14b8a6?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/HTML)

---

## 🎯 Live Demo

**👉 [Try it here](https://lidigitalugc-byte.github.io/security-policy-generator/)**

Replace `lidigitalugc-byte` with your actual GitHub username after deployment.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **13 Policy Templates** | Acceptable Use, Access Control, Data Classification, Incident Response, Risk Assessment, HIPAA Security Rule, PCI-DSS Compliance, GDPR Data Protection, Remote Work Security, Cloud Security, Third-Party Risk Management, BYOD Policy, Physical Security |
| **Framework Mappings** | Every policy mapped to NIST SP 800-53, ISO 27001, HIPAA, PCI-DSS, GDPR, and SOC 2 controls |
| **Size-Based Adaptation** | Policies automatically scale language and requirements from 1-person startups to 200+ enterprises |
| **Conditional Logic** | Only relevant policies generate based on your industry, data types, and operational environment |
| **Multi-Format Export** | Download as PDF (jsPDF), Markdown, or Plain Text |
| **Zero Dependencies** | Single HTML file — no build tools, no npm, no framework lock-in |

---

## 🖼️ Screenshot

![Security Policy Generator Interface](screenshot.png)

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Styling:** Custom CSS with CSS variables, responsive design
- **PDF Export:** jsPDF 2.5.1 (CDN)
- **Fonts:** Inter (Google Fonts)
- **Deployment:** Static file — works on any web server

---

## 🚀 Quick Start

### Option 1: Open Locally

```bash
git clone https://github.com/lidigitalugc-byte/security-policy-generator.git
cd security-policy-generator
# Double-click index.html or open with Live Server
```

### Option 2: Deploy to GitHub Pages

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Source: `Deploy from a branch` → `main` → `/ (root)`
4. Your site is live at `https://lidigitalugc-byte.github.io/security-policy-generator/`

### Option 3: Deploy to Netlify

1. Drag `index.html` into [Netlify Drop](https://app.netlify.com/drop)
2. Instant live URL — no configuration needed

---

## 📋 How It Works

### Step 1: Organization Profile
- Company name, industry, size, jurisdiction

### Step 2: Data & Operations
- Sensitive data handling, payment processing, PHI, remote work, cloud providers, third-party vendors, BYOD

### Step 3: Compliance Requirements
- Select applicable frameworks (HIPAA, PCI-DSS, GDPR, SOC 2, ISO 27001, NIST CSF)

### Step 4: Review & Generate
- Preview policies and framework mappings
- Export as PDF, Markdown, or Plain Text

---

## 🏗️ Architecture

```
security-policy-generator/
├── index.html              # Single-file application (HTML + CSS + JS)
├── README.md               # This file
├── LICENSE                 # MIT License
└── screenshot.png          # Demo screenshot
```

### Internal Structure

| Module | Purpose |
|--------|---------|
| `policyTemplates` | 13 policy templates with framework mappings and conditional sections |
| `variableEngine` | 28 dynamic variables with size-based variations |
| `buildCompleteDocument()` | Assembles selected policies, replaces variables, generates HTML |
| `exportPDF()` | Converts generated document to PDF using jsPDF |
| `exportMarkdown()` | Exports as `.md` for version control and documentation |
| `exportText()` | Exports as `.txt` for simple editing and email |

---

## 📊 Policy Coverage

### Core Policies (Always Included)
- ✅ Acceptable Use Policy
- ✅ Access Control Policy
- ✅ Data Classification & Handling Policy
- ✅ Incident Response Policy
- ✅ Risk Assessment Policy

### Conditional Policies (Triggered by Answers)
| Policy | Trigger Condition |
|--------|-------------------|
| HIPAA Security Rule | Healthcare industry OR handles PHI OR HIPAA selected |
| PCI-DSS Compliance | Processes payments OR PCI-DSS selected |
| GDPR Data Protection | EU jurisdiction OR GDPR selected |
| Remote Work Security | Remote or hybrid workforce |
| Cloud Security Policy | Uses AWS, Azure, GCP, or multiple providers |
| Third-Party Risk Management | Vendors access data or systems |
| BYOD Policy | Personal devices permitted for work |
| Physical Security Policy | 11+ employees OR office-based |

---

## 🎯 Use Cases

- **Small businesses** needing starter security policies without hiring a consultant
- **Healthcare organizations** preparing for HIPAA audits
- **SaaS companies** building SOC 2 compliance documentation
- **Startups** seeking VC due diligence security frameworks
- **GRC professionals** rapidly prototyping policy suites for clients
- **Students & career changers** demonstrating GRC tool development skills

---

## 🧪 Sample Test Cases

| Scenario | Expected Policies |
|----------|-------------------|
| 5-person healthcare clinic, all remote, AWS | 9 policies (core + HIPAA + Remote + Cloud + Physical) |
| 75-person fintech, hybrid, Azure, PCI-DSS | 10 policies (core + PCI-DSS + Remote + Cloud + Physical + Third-Party) |
| 300-person EU SaaS, office-based, multi-cloud, GDPR | 10 policies (core + GDPR + Cloud + Physical + Third-Party + BYOD) |

---

## 📝 Customization

### Adding a New Policy Template

1. Add a new entry to the `policyTemplates` object in `index.html`
2. Define `condition` function for when it should appear
3. Add `frameworkMappings` for compliance alignment
4. Write sections with `{{VARIABLE_NAME}}` placeholders
5. Add corresponding logic to `variableEngine`

### Modifying Size-Based Variables

Edit the `variableEngine` object. Each function receives `companySize` and returns context-appropriate text.

---

## 🤝 Contributing

Contributions welcome! Areas for enhancement:
- Additional industry-specific policies (manufacturing OT/ICS, education FERPA)
- More framework mappings (CCPA, SOX, FedRAMP)
- Backend integration for saved policy versions
- Multi-language support
- Accessibility (WCAG 2.1 AA) improvements

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m "Add feature"`
4. Push to branch: `git push origin feature-name`
5. Open a Pull Request

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

Free for personal and commercial use. Attribution appreciated but not required.

---

## 👤 Author

Built as a portfolio project demonstrating GRC domain knowledge, policy management, and frontend development skills.

- **LinkedIn:** www.linkedin.com/in/leah-w-i-60713612b
- **Email:** lidigitalugc@gmail.com

---

## 🙏 Acknowledgments

- Policy structure based on NIST SP 800-53 Rev. 5
- HIPAA requirements from 45 CFR Parts 160, 164
- PCI-DSS v4.0 requirements
- GDPR from Regulation (EU) 2016/679
- ISO 27001:2022 controls
