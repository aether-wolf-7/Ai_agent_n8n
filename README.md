# AI Agents Repository

A collaborative repository for developing and maintaining AI agents. This repository serves as a **central hub** where engineers contribute specialized AI agents while ensuring **quality, security, and scalability** through structured review and approval processes.

---

## 🏗️ Project Structure

```bash
ai-agents/
├── README.md                    # Main documentation
├── .github/                     # GitHub workflows & templates
│   ├── workflows/               # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/          # Issue templates
│   └── PULL_REQUEST_TEMPLATE.md # PR template
├── agents/                      # Individual AI agent implementations
│   ├── agent-name-1/
│   │   ├── README.md            # Agent-specific docs
│   │   ├── workflow.json        # n8n workflow export
│   │   ├── config.yaml          # Config files (no secrets)
│   │   ├── screenshots/         # Workflow screenshots
│   │   └── tests/               # Test suite (optional)
│   └── agent-name-2/
│       └── ...
├── shared/                      # Common utilities
│   ├── workflows/               # Shared workflow components
│   ├── nodes/                   # Custom n8n nodes
│   └── config/                  # Config templates
├── docs/                        # Project documentation
│   ├── architecture/            # System architecture docs
│   ├── workflows/               # Workflow docs
│   ├── deployment/              # Deployment guides
│   └── executionInsight.png     # Execution insight screenshot
├── scripts/                     # Build & deployment scripts
├── package.json                 # Global dependencies
└── docker-compose.yml           # Local dev setup
```

---

## 🚀 Getting Started

### Prerequisites

- [n8n](https://n8n.io) (latest version)
- Git
- Node.js **16+** (for n8n)
- Docker (optional, for containerized setup)

### Local Development Setup

Clone the repository:

```bash
git clone https://nexus.nmscreative.com/creative-projects/ai-agents
cd ai-agents
```

Install n8n globally:

```bash
npm install -g n8n
```

Or run via Docker:

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

---

## 👥 Team Structure

### Lead AI Engineer

- Reviews and approves PRs to `main`
- Maintains quality & coding standards
- Defines agent architecture guidelines
- Coordinates integrations
- Sets technical direction

### Contributing Engineers

- Develop individual agents
- Follow coding & workflow standards
- Write tests and documentation
- Submit PRs for review

---

## 🔄 Contribution Workflow

### 1. Agent Development

1.1 **Create Feature Branch**  
```bash
git checkout -b feature/agent-name
```

1.2 **Develop Your Agent**  
- Implement under `agents/agent-name/`
- Follow [Agent Development Guidelines](#📋-agent-development-guidelines)
- Include tests & clear documentation
- **n8n Credential Naming**: `Platform [Your_Name]`  
  - ✅ `Google Sheets [Jon Rey]`  
  - ❌ `Google Sheets account 3`  
- **n8n Node Naming**: Short, descriptive  

#### Mandatory Workflow Requirement
Every workflow must include a Webhook Trigger Node AND a Validation Step.

This is now a **required rule**:

* Even if your workflow starts with **Telegram Trigger**, **Google Sheets Trigger**, or others…
* You must still add a **Webhook Trigger Node** as the **official API entry point**.
* Validations must follow immediately after the webhook.

This ensures:

* Standardized entry points
* Multi-platform compatibility
* Consistent validation patterns across all agents
* Proper supervision and observability

#### 🗒️ Developer Sticky Note Requirement

All agents must include a **Sticky Note inside the n8n workflow** containing:

* How to use the agent
* Setup instructions
* Required credentials

This sticky note must be placed near the Webhook Trigger or Validation block.

⚠️ **Important Execution Guideline**  
- You must **not use the "Schedule Trigger" Node**.  
- It often leads to **unnecessary executions** and wasted resources.  
- If it cannot be avoided, **ping and notify the Lead Engineers** for review.  
- See execution insights screenshot for reference:  
  ![Execution Insight](./docs/executionInsight.png)

1.3 **QA Testing**  
- Test with sample data
- Validate node functionality
- Ensure error handling
- Document test results in PR
- Notify Project Manager for staging tests

1.4 **Submit Pull Request**  
- QA approval required
- Target branch: `main`
- Use PR template
- Include agent description, screenshots, and related issues
- **Reviewers**: Jayditch or Jon Rey

---

### 2. Review Process

1. **Automated Checks** → linting, tests, security scans  
2. **Peer Review** → engineers review code  
3. **Lead AI Engineer Review** → final approval  
4. **Merge to `develop`** → once all checks pass  

---

### 3. Main Branch Integration

- Only **Lead AI Engineer** merges to `main`  
- Must pass **integration testing**  
- Ensures repository stability  

---

## 📋 Agent Development Guidelines

### Directory Structure

```bash
agents/agent-name/
├── README.md           # Agent description & usage
├── workflow.json       # Full n8n workflow export
├── config.yaml         # Config template (no secrets)
├── screenshots/        # Workflow screenshots
├── examples/           # Usage examples & data
└── docs/               # Extra docs (optional)
```

### Workflow Standards

- ✅ Follow n8n best practices  
- ✅ Document clearly in README  
- ✅ Implement error handling & fallbacks  
- ✅ Never hardcode secrets  
- ✅ Provide sample data & testing scenarios  
- ⚠️ Avoid using **Schedule Trigger Node** (see [Contribution Workflow](#1-agent-development))  

### 🚨 Agent Architecture Rules (Required)

Every agent must follow these design rules:

1. **Self-Contained in a Single Workflow**  
   Agents must be fully encapsulated in a single n8n workflow.

2. **Multi-Tenant Support**  
   Agents must be generic and reusable across tenants.

3. **Complex Agents = Offload to Code**  
   If an agent is too complex, offload logic to code and call via n8n.

4. **Long-Running Agents (>90s) = Async**  
   Workflows exceeding 90s must be designed in async.

5. **Webhook Required (API Entry Point)**  
   All agents must expose a webhook response node.

6. **🚫 No Schedule Trigger Node (Mandatory Rule)**  
   - Avoid using the **"Schedule Trigger"** node, as it leads to **unnecessary executions**.  
   - If unavoidable, **notify the Lead Engineers first for further discussion**.  
   - Reference: ![Execution Insight](/docs/executionInsight.png)

7. **Avoid Infinite Loops and Sleep in Loops**
- Infinite loops and looping with `sleep` introduce high risk of runaway executions.  
- If unavoidable:  
  - Maximum allowed **sleep per loop = 1 second**  
  - Must be **explicitly justified and documented**  
  - Requires **Lead Engineers approval** before merging

---

### Required Files

1. **README.md**  
   Must include:  
   - Description & purpose  
   - Workflow screenshots (optional)  
   - Why use this agent  
   - Target users  
   - Problem it solves  
   - How it works  
   - Setup instructions  
   - Payload & node usage  
   - Reactive & proactive behavior  
   - Requirements & dependencies  
   - Troubleshooting  

2. **workflow.json** – Full n8n export  
3. **config.yaml** (optional) – Config template (no secrets)  
4. **screenshots/** – Workflow screenshots  
5. **examples/** – Usage examples & test data  

---

## 🔐 Security & Configuration

- Never commit secrets  
- Use `.env` for local dev  
- Secure secret management in production  
- Rotate keys regularly  
- Document required environment variables  

---

## 🧪 Testing & Quality Assurance

### Testing Requirements

- **Workflow Testing**: Sample data + edge cases  
- **Integration Testing**: End-to-end flows  
- **Performance Testing**: Execution time checks  
- **Security Testing**: Input sanitization & API handling  

### Quality Gates

- ✅ Workflow executes successfully  
- ✅ No critical vulnerabilities  
- ✅ Docs are complete  
- ✅ Screenshots + examples provided  
- ✅ Config templates included  
- ✅ **No Schedule Trigger / infinite loop misuse**  

---

## 📚 Documentation Standards

### Agent Documentation

- Clear purpose and use cases  
- Import & setup instructions  
- Config options & env variables  
- Trigger and execution details  
- Usage examples & troubleshooting  

### Project Documentation

- Architecture overview  
- Dev setup & deployment  
- Contribution guidelines  
- Changelog  

---

## 🚀 Deployment & Operations

### Local Development (Optional but Recommended)

```yml
# Start n8n locally
n8n start
```

```bash
# Import workflow manually into n8n
# Or use Docker
docker-compose up
```

### Experimental Environment

- **URL**: https://n8n.nmscreative.com  
- **Use**: Early-stage workflow testing  

### Staging Environment

- **URL**: https://n8n.popapps.ai  
- **Use**: Integration & real-data testing  

### Production Environment

- Managed by Lead/Senior AI Engineers only  
- Controlled deployments  
- Monitored for stability  

---

## 🤝 Contributing

### Before You Start

- Check existing issues  
- Discuss major changes in issues first  
- Align with project goals  
- Review similar agents for consistency  

### Pull Request Checklist

- [ ] Follows directory structure  
- [ ] **workflow.json** complete  
- [ ] Documentation complete  
- [ ] No secrets committed  
- [ ] Includes examples & screenshots  
- [ ] Follows n8n best practices  
- [ ] ⚠️ No Schedule Trigger node and Infinite loops

---

## 📞 Support & Communication

- Issues → Nexus issues  
- Discussions → Nexus discussions  
- Team chat → [Your platform]  

---

## 📄 License

© 2025 Pop Technologies PH Team

---

## 🙏 Acknowledgments

- Contributors & maintainers  
- Open-source tools used  
- Research & inspiration sources  

---

**Note**: All contributions go through a **structured review process** to ensure **stability, quality, and security** across all AI agents.
