# 🤖 LUNA AI Chatbot Agent

AI-powered chatbot agent built with n8n and GPT-4.1, currently live on [lunarprojects.net](https://lunarprojects.net). Handles real conversations, manages appointments, and escalates to humans when needed.

## 🎯 The Problem

Service businesses lose leads because they can't respond instantly 24/7. Manual appointment booking creates back-and-forth friction. No memory between conversations means repeating context every time.

## ✅ The Solution

A fully autonomous AI agent that handles the entire client interaction flow — from first message to booked appointment — without human intervention.

## 🧠 Agent Capabilities

- **Conversational Memory** — remembers context across the conversation using n8n memory module
- **Appointment Booking** — creates, updates, and cancels Google Calendar events autonomously
- **Google Sheets Integration** — searches and updates appointment records in real time
- **Smart Notifications** — sends confirmation notifications after key actions
- **Multi-tool Orchestration** — decides which tool to use based on user intent

## 🔧 Workflow Nodes

| Node | Function |
|------|----------|
| Chat Trigger | Receives incoming messages |
| Preparar Contexto | Builds system prompt with business context |
| LUNA AI Agent | Core GPT-4.1 agent with tool access |
| Memoria LUNA | Persistent conversation memory |
| Ver Disponibilidad | Checks calendar availability |
| Crear / Actualizar / Cancelar Cita | Full CRUD on Google Calendar |
| Buscar / Guardar / Actualizar Cita en Sheets | Google Sheets sync |
| Enviar Notificacion | Confirmation alerts |

## 🛠️ Tech Stack

- **n8n** — workflow orchestration
- **GPT-4.1 (OpenAI)** — core language model
- **Google Calendar API** — appointment management
- **Google Sheets API** — data persistence
- **n8n Memory Module** — conversation context

## 📊 Result

Live in production handling real client inquiries for Lunar Projects. Qualifies leads, books appointments, and responds instantly 24/7 without human intervention.

## 🔧 Built With

Designed and deployed by **Iván Luna** — AI Automation Specialist at [Lunar Projects](https://lunarprojects.net)
