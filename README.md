# 🚗 AutoCare AI Assistant

An intelligent customer service agent built with **Microsoft Copilot Studio**, **Microsoft Dataverse**, and **Generative AI**.

AutoCare AI Assistant helps customers interact naturally with an automotive service center by answering questions, searching business data, and booking service appointments through an AI-powered conversational experience.

---

# ✨ Features

- 🤖 AI-powered conversational assistant
- 🏢 Find AutoCare branches
- 🔧 Search available services
- 👤 Automatically create customer records
- 📅 Book service appointments
- 🔍 Check appointment information
- 📚 Knowledge Base integration
- 🗄️ Microsoft Dataverse integration
- 🔗 Multi-table relationship handling
- 🔒 Customer privacy protection
- 🧠 Agentic Tool Orchestration

---

# 🏗️ Solution Architecture

User

↓

Microsoft Copilot Studio Agent

↓

Knowledge Base (PDF)

-

Microsoft Dataverse

↓

Customers

Branches

Services

Branch Services

Service Appointments

---

# 🗄️ Database Design

The solution is built on Microsoft Dataverse using relational tables.

Main tables:

- Customers
- Branches
- Services
- Branch Services
- Service Appointments

Relationships:

Customer → Service Appointment

Branch → Branch Service

Service → Branch Service

Branch → Service Appointment

Service → Service Appointment

---

# 🤖 AI Capabilities

The agent can:

- Understand natural language
- Search Dataverse dynamically
- Create new customer records
- Validate requested services
- Validate requested branches
- Book appointments automatically
- Prevent unauthorized access to customer data

---

# 🔐 Security

The assistant follows strict privacy rules.

It does not expose:

- Customer names
- Phone numbers
- Appointment history
- Internal business data

unless the user is authorized to access their own information.

---

# 🛠 Technologies

- Microsoft Copilot Studio
- Microsoft Dataverse
- Microsoft Power Platform
- Generative AI
- AI Agent Orchestration

---

# 📸 Demo

Screenshots and demo videos are available inside the **docs/** folder.

---

# 🚀 Future Improvements

- Appointment cancellation
- Appointment rescheduling
- Email confirmation
- Power Automate integration
- Analytics Dashboard
- Customer authentication

---

# 👨‍💻 Author

Mahmoud Eid
01064519051
Mahmoudeid127@gmail.com

Power Platform & .NET Developer

Made with ❤️ using Microsoft Copilot Studio.
