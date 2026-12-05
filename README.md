# Orderly

**Work order, in order.**

Orderly is an AI-native facility-management (FM) work-order system, designed and built by a solo founder. It runs the daily operations of property and facility teams — work orders, inspections, preventive maintenance, statutory checks, asset ledgers, contractor KPIs — and it is built from the ground up so that **AI agents can operate it through MCP (Model Context Protocol) interfaces**, under human approval.

- Product site: https://zhixingfm.com
- Live pilot: running on a real deployment since December 2026
- Founder: [@lemexwang](https://github.com/lemexwang) · X [@adorerlemex](https://x.com/adorerlemex)

> This repository is Orderly's public showcase: product overview, architecture notes, and the official customer Skill. The core product source is commercial and remains private.

## Why AI-native

Most FM software treats AI as a chatbot bolted onto a form. Orderly treats the AI agent as an operator with a work pass:

- **MCP is the foundation.** Intake, asset ledgers, inspection plans, preventive-maintenance plans (PPM) and per-asset statutory inspection plans are exposed as MCP tools that agents can call end-to-end.
- **Two-stage confirmation, always.** Agents prepare and preview; a human approves; only then does the system commit. Every step leaves an audit trail.
- **AI runtime accounts ("work passes").** Every agent call runs under a dedicated, scoped, revocable runtime account whose permissions match a normal user account — never an operator account. Customer-side tools can never reach operator functions; the separation is enforced server-side.
- **Skills are the delivery form.** Customers receive an official Skill that packages the correct workflows (report, onboard ledgers, manage plans) on top of the MCP interface — credentials always ship separately from the Skill package.

## What agents can do today

- **Work-order intake**: turn free-form repair reports (text, voice, photos, email) into structured draft work orders, with a decision model for classification, urgency and multi-fault splitting — drafts only, humans confirm.
- **Asset ledger onboarding**: import a customer's asset spreadsheet, resolve locations, flag ambiguities instead of guessing, preview, get approval, commit.
- **Plans**: create and adjust inspection plans, PPM schedules and per-asset statutory inspection plans through the same preview → approval → commit flow.
- **Operator assistance**: the one-person company's back office (provisioning, module entitlements, configuration) is being MCP-enabled under the same rules, so the founder directs and the agent executes.

## How it is built

Orderly is developed AI-assisted end-to-end: the founder sets requirements and acceptance criteria; AI coding agents (including Grok Build) implement, test and document. The codebase carries a strict acceptance discipline — lint plus end-to-end UI verification for every change, and a new automated guard rule whenever a defect class is found, so the same mistake cannot recur.

## Repository contents

- `ARCHITECTURE.md` — high-level architecture and the permission model
- `skills/orderly-customer-operations/` — the official customer Skill (v0.1 batch): asset-ledger onboarding and inspection / PPM / statutory-plan management via Orderly MCP

## 中文简介

秩行 Orderly 是一套 AI 原生的设施管理（FM）工单系统，由一位独立创始人设计与开发。系统覆盖工单、巡检、预防性保养（PPM）、法定强检、设备台账与包商 KPI，并从第一天起就为 AI Agent 设计了 MCP 接口：Agent 在人工审批的前提下端到端操作系统，凭可撤销的运行账号（工作证）干活，全程留痕。试点环境已于 2026 年 12 月上线运行。本仓库为公开展示仓库，包含产品说明、架构说明与官方客户 Skill；产品源码为商业代码，不在此公开。

## Status

Live pilot with a separated operator console and customer workspace. In active development.
