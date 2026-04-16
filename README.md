# Personal AI Agentic Assistant

Personal AI Assistant is a social media marketing system that helps a user plan, approve, and execute marketing work across multiple channels.

The product combines a web dashboard with a WhatsApp chatbot. A user can send a request through WhatsApp, the assistant will understand the goal, create an execution plan, send that plan back for approval, and only start agent actions after the user approves it.

## Core Product Idea

The assistant is built to act like an AI marketing operator for an individual user or business. It should be able to:

- understand a marketing request from the user
- generate a clear action plan
- ask for approval before executing anything
- execute approved tasks through connected tools and APIs
- keep campaign, content, and schedule data organized
- support ongoing social media marketing workflows

## Main Use Cases

- Create social media marketing plans from simple user prompts
- Prepare campaign ideas, posting calendars, and task breakdowns
- Draft content for Facebook, LinkedIn, and Instagram
- Coordinate schedules using Google Calendar
- Track campaign and content data in Google Sheets
- Allow the user to manage work through WhatsApp chat and a web app

## Workflow

1. User sends a request in the web app or WhatsApp chatbot
2. The AI assistant interprets the goal and context
3. The planning agent creates a step-by-step plan
4. The plan is sent back to the user for approval
5. After approval, the execution agent starts the tasks
6. The system updates the user with progress and results

## WhatsApp Chatbot Flow

The WhatsApp chatbot is a key interface for this product.

- The user sends a query to the WhatsApp chatbot
- The assistant creates a plan based on that query
- The assistant returns the plan to the user for review
- The user approves the plan
- After approval, the agent starts working on the approved tasks
- The assistant can report status, ask for missing information, and share outputs back to the user

This approval-first flow is important because the system should not take external actions until the user explicitly confirms the plan.

## Tech Stack

### Frontend

- Next.js
- TypeScript

### Backend

- FastAPI
- Python

### AI / Agent Framework

- LangChain
- LangGraph

## Planned Integrations

The assistant will connect to external APIs and services including:

- Google Sheets API
- Google Calendar API
- Facebook API
- LinkedIn API
- Instagram API
- WhatsApp integration for chatbot messaging

## Proposed High-Level Architecture

### Frontend

The Next.js + TypeScript frontend can provide:

- dashboard for user requests and approvals
- campaign and content views
- integration settings
- activity history and execution logs

### Backend

The FastAPI + Python backend can provide:

- API endpoints for the frontend and WhatsApp webhook handling
- authentication and user session logic
- integration with third-party APIs
- task orchestration and execution services

### Agent Layer

The LangChain / LangGraph layer can provide:

- intent understanding
- planning
- approval gating
- multi-step task execution
- tool calling across connected APIs

## Initial Feature Scope

- User submits marketing requests
- Assistant generates an approval-ready plan
- User approves or rejects the plan
- Approved tasks execute through agent workflows
- Social platform content workflows for Facebook, LinkedIn, and Instagram
- Scheduling and planning support with Google Calendar
- Tracking and reporting support with Google Sheets
- WhatsApp chatbot as a primary conversational interface

## Vision

Build a personal AI assistant that does real social media marketing work for the user, not just chat. The system should combine planning, approval, execution, and reporting into one agent-driven workflow.
