# Dynamic Planner with AI Templates

> **Intelligent Event Planning and Project Management Platform with AI-Powered Templates**

![Status](https://img.shields.io/badge/Status-Production%20Ready-green)
![Version](https://img.shields.io/badge/Version-2.0-blue)
![AI](https://img.shields.io/badge/Features-AI%20Enabled-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

**Dynamic Planner** is an intelligent event planning and project management platform that leverages AI to automatically generate customized templates, timelines, and checklists for various types of events, projects, and personal goals. The platform transforms complex planning processes into guided workflows with smart suggestions, real-time collaboration features, and integration with external services.

The system is designed for event planners, project managers, marketers, content creators, and individuals who need sophisticated planning tools without overwhelming complexity. AI analyzes user inputs to suggest optimal timelines, allocate resources efficiently, and identify potential risks.

### Key Impact
- 🎯 **Smart Template Generation**: AI creates customized planning templates based on event type and requirements
- ⏰ **Intelligent Timelines**: Automatic timeline creation with critical path analysis
- 📋 **Dynamic Checklists**: Adaptive task lists that evolve as your project progresses
- 🤖 **AI Assistant**: Natural language planning assistance and smart recommendations
- 👥 **Team Collaboration**: Real-time updates and permission management
- 📊 **Progress Tracking**: Visual dashboards with KPI tracking and analytics

---

## 🌟 Features

### 1. **Template System**
- 500+ pre-built templates for events, projects, and goals
- AI-powered template customization
- Drag-and-drop template builder
- Template versioning and history
- Shareable template marketplace
- Industry-specific templates (weddings, conferences, launches, etc.)

### 2. **Timeline Management**
- Automatic critical path calculation
- Dependency tracking between tasks
- Gantt chart visualization
- Milestone marking and tracking
- Resource allocation planning
- Timeline analytics and predictions

### 3. **Task & Checklist Management**
- Hierarchical task organization
- Automatic subtask generation
- Conditional task logic (show/hide based on status)
- Task dependencies and sequencing
- Recurring task automation
- Task automation with webhooks

### 4. **AI Planning Assistant**
- Natural language command processing
- Smart suggestion engine
- Budget estimation AI
- Risk assessment and mitigation
- Timeline optimization
- Vendor recommendation system

### 5. **Collaboration Features**
- Real-time collaborative editing
- Role-based permission system
- Comment threads and discussions
- Activity feed and notifications
- User @mentions and assignments
- Shared workspaces

### 6. **Analytics & Reporting**
- Project status dashboards
- Budget tracking and forecasting
- Resource utilization reports
- Timeline variance analysis
- Risk assessment reports
- Export to PDF/Excel

---

## 🎓 Target Audience

| Audience | Use Case |
|----------|----------|
| **Event Planners** | Plan weddings, conferences, corporate events |
| **Project Managers** | Manage software projects, product launches |
| **Content Creators** | Plan content calendars, campaign timelines |
| **Marketers** | Coordinate marketing campaigns |
| **Teams** | Collaborative project management |
| **Enterprises** | Large-scale program management |

---

## 📋 Requirements

### Functional
- **Template Generation**: Create customized templates in <10 seconds
- **Task Processing**: Handle 10,000+ tasks without performance degradation
- **Collaboration**: Support 1,000+ concurrent users editing same project
- **AI Processing**: Generate suggestions within 5 seconds
- **API Response**: <100ms latency for all endpoints
- **Export**: Generate PDF/Excel reports in <30 seconds

### Technical
- **Frontend**: React 18+ with Vite, TypeScript
- **Backend**: Node.js Express or Python FastAPI
- **Database**: PostgreSQL with Redis cache
- **AI**: OpenAI API or similar LLM provider
- **Real-time**: WebSocket for collaboration
- **Storage**: S3 or similar for file uploads
- **Build**: Docker with Kubernetes ready

### Non-Functional
- **Scalability**: 100K+ concurrent users
- **Uptime**: 99.9% SLA
- **Security**: End-to-end encryption for sensitive data
- **Accessibility**: WCAG 2.1 AA
- **Performance**: Lighthouse >90

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js 18+ or Python 3.9+
- PostgreSQL 14+
- Redis 7+
- OpenAI API key
- Docker (optional)

### Quick Start

```bash
# Clone repository
git clone https://github.com/svend4/daten4.git
cd daten4/ai-planner

# Backend setup
cd backend
npm install
cp .env.example .env
# Add OPENAI_API_KEY to .env
npm run build
npm start

# Frontend setup (new terminal)
cd ../frontend
npm install
npm run dev
# Access at http://localhost:3000
```

### Docker Setup

```bash
docker-compose up -d
# Services available on localhost:3000 (frontend), localhost:4000 (API)
```

### Configuration

```env
# .env
OPENAI_API_KEY=sk-...
DATABASE_URL=postgresql://user:pass@localhost:5432/planner
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret
NODE_ENV=production
```

---

## 💻 Usage

### Create Project with AI Template

```bash
# Generate template from description
curl -X POST http://localhost:4000/api/projects \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Company Conference 2025",
    "description": "Annual tech conference with 500 attendees",
    "event_type": "conference",
    "start_date": "2025-06-15",
    "budget": 100000,
    "team_size": 10
  }'

Response:
{
  "project_id": "proj_123",
  "name": "Company Conference 2025",
  "timeline": {
    "total_duration": "180 days",
    "phases": [
      {
        "name": "Planning & Venue Selection",
        "duration": "30 days",
        "tasks": 15
      },
      {
        "name": "Speaker & Program Development",
        "duration": "60 days",
        "tasks": 24
      },
      {
        "name": "Marketing & Ticket Sales",
        "duration": "90 days",
        "tasks": 32
      },
      {
        "name": "Logistics & Execution",
        "duration": "30 days",
        "tasks": 28
      }
    ]
  },
  "tasks_count": 99,
  "ai_suggestions": [
    "Consider booking venue by day 7 for optimal selection",
    "Budget allocation: Venue 30%, Speakers 20%, Marketing 25%, Logistics 25%",
    "Risk: Speaker cancellations - mitigation: backup speakers"
  ]
}
```

### Task Management

```bash
# Get project tasks
GET /api/projects/proj_123/tasks

# Create task with AI assistance
POST /api/projects/proj_123/tasks
{
  "title": "Book keynote speaker",
  "description": "Need tech industry expert",
  "ai_estimate": true,  # Request AI time estimate
  "priority": "high"
}

# Update task status
PATCH /api/tasks/task_456
{
  "status": "in_progress",
  "assignee": "john@company.com"
}

# Generate subtasks with AI
POST /api/tasks/task_456/generate-subtasks
{
  "expand_level": "medium"  # low, medium, high
}
```

### Timeline & Gantt Chart

```bash
# Get Gantt data
GET /api/projects/proj_123/gantt

# Calculate critical path
POST /api/projects/proj_123/calculate-critical-path

# Get timeline optimization suggestions
POST /api/projects/proj_123/optimize-timeline
{
  "constraints": {
    "budget_limit": 100000,
    "team_capacity": 50,
    "hard_deadline": "2025-06-15"
  }
}
```

### Collaboration

```bash
# Add team member
POST /api/projects/proj_123/members
{
  "email": "alice@company.com",
  "role": "editor"  # owner, editor, viewer, commenter
}

# Real-time updates via WebSocket
ws://localhost:4000/api/projects/proj_123/live

# Post comment on task
POST /api/tasks/task_456/comments
{
  "text": "@john Let's sync on this. Meeting at 2pm?",
  "mentions": ["john@company.com"]
}
```

### Reports & Analytics

```bash
# Get project dashboard
GET /api/projects/proj_123/dashboard

Response:
{
  "completion_percentage": 42,
  "timeline_status": "on_track",
  "budget_spent": 25000,
  "budget_remaining": 75000,
  "team_capacity": "85%",
  "risks": [
    {
      "title": "Venue confirmation",
      "probability": "medium",
      "mitigation": "Contact backup venues"
    }
  ]
}

# Generate PDF report
POST /api/projects/proj_123/reports/generate
{
  "format": "pdf",
  "include": ["timeline", "budget", "risks", "team_capacity"],
  "recipient_email": "manager@company.com"
}
```

---

## 🏗️ Architecture

### Frontend Components
```
src/
├── components/
│   ├── TemplateSelector.jsx
│   ├── Timeline/
│   │   ├── GanttChart.jsx
│   │   └── TimelineView.jsx
│   ├── Tasks/
│   │   ├── TaskList.jsx
│   │   ├── TaskCard.jsx
│   │   └── TaskEditor.jsx
│   ├── Collaboration/
│   │   ├── Comments.jsx
│   │   └── ActivityFeed.jsx
│   └── Analytics/
│       ├── Dashboard.jsx
│       └── Reports.jsx
├── hooks/
│   ├── useProject.js
│   ├── useWebSocket.js
│   └── useAI.js
├── services/
│   ├── api.js
│   ├── ai-assistant.js
│   └── collaboration.js
└── App.jsx
```

### Backend Services
```
backend/
├── routes/
│   ├── projects.js
│   ├── tasks.js
│   ├── templates.js
│   ├── ai.js
│   └── collaboration.js
├── services/
│   ├── TemplateService.js
│   ├── AIAssistant.js
│   ├── TimelineCalculator.js
│   └── CollaborationEngine.js
├── models/
│   ├── Project.js
│   ├── Task.js
│   ├── Template.js
│   └── Comment.js
└── middleware/
    ├── auth.js
    └── validation.js
```

---

## ❓ FAQ

**Q: How accurate are AI time estimates?**  
A: AI learns from historical projects. Accuracy improves to 85-90% after analyzing 50+ similar projects in your workspace.

**Q: Can I customize templates?**  
A: Yes! Clone any template and customize it. AI can also generate custom templates from descriptions.

**Q: Does the tool work offline?**  
A: Offline sync is in development. Currently requires internet connection.

**Q: How secure is my project data?**  
A: Enterprise-grade encryption, SOC 2 Type II certified.

**Q: Can I integrate with Slack/Teams?**  
A: Yes! Webhooks and official integrations available.

---

## 🗺️ Roadmap

### Phase 1: Core (Complete)
- ✅ Template system
- ✅ Task management
- ✅ AI suggestions
- ✅ Collaboration

### Phase 2: AI Enhancements (In Progress)
- 🚀 Predictive analytics
- 🚀 Budget optimization AI
- 🚀 Resource balancing
- 🚀 Risk prediction

### Phase 3: Integrations (Planned)
- 📅 Slack/Teams integration
- 📅 Google Workspace
- 📅 Jira/Asana sync
- 📅 Calendar integration

---

## 🔧 Troubleshooting

### AI Assistant not responding
```bash
# Check OpenAI API key
echo $OPENAI_API_KEY

# Check API connectivity
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"

# View logs
docker-compose logs backend | grep -i openai
```

### Real-time collaboration not updating
```bash
# Check WebSocket connection
curl -i -N -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  http://localhost:4000/api/projects/proj_123/live

# Restart services
docker-compose restart
```

---

## 📞 Support

| Channel | Response Time |
|---------|---|
| **GitHub Issues** | 48 hours |
| **Email** | 24 hours |
| **Slack** | 1-2 hours |
| **Premium Support** | 1 hour |

---

## 📄 License

MIT License - Free for personal and commercial use.

---

**Version:** 2.0  
**Last Updated:** December 2024  
**Status:** ✅ Production Ready
