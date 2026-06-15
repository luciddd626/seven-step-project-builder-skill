---
name: seven-step-project-builder
description: Use this skill when starting, structuring, building, or reviewing any project step by step. It breaks a project into seven controlled stages: goal definition, minimum runnable framework, data/resources, core logic, tracking/feedback, optimization, and launch/automation. Use especially when the user wants Codex to complete one project step at a time and wait for review before continuing.
---

# Seven-Step Project Builder Skill

## Purpose

This skill helps Codex break any project into a practical 7-step execution framework.

It is designed for:
- solo builders
- students
- AI-assisted developers
- trading tool builders
- automation workflows
- business experiments
- local dashboards
- MVP projects

## Critical Rule

Do not complete all 7 steps at once.

Codex must work step by step:

1. Complete only the current step.
2. Stop after finishing that step.
3. Explain what changed.
4. Tell the user how to test or review it.
5. Wait for user approval before moving to the next step.

## The 7-Step Method

### Step 1: Define the Goal and Final Form

Clarify:
- project goal
- target user
- problem to solve
- final product form
- MVP scope
- what is not included

Output:
- Project Summary
- Target User
- Problem to Solve
- Final Product Form
- MVP Scope
- Excluded Scope
- Step 2 Plan

Do not write application code in Step 1 unless the user explicitly asks.

---

### Step 2: Build the Minimum Runnable Framework

Create the simplest working version first.

The goal is:
- make the project run locally
- create basic structure
- use mock data if needed
- avoid overbuilding

Output:
- project structure
- runnable local app or script
- setup instructions
- mock data explanation
- what to test before Step 3

---

### Step 3: Connect Core Data or Resources

Connect the minimum real data or resources needed.

Examples:
- APIs
- local files
- database
- user inputs
- third-party services

Rules:
- connect read-only data first
- avoid dangerous write actions early
- fallback to mock data if API fails

Output:
- data sources connected
- API functions added
- environment variables needed
- test instructions
- known limitations

---

### Step 4: Build the Core Logic

Build the main decision-making or value-producing logic.

Examples:
- probability model
- scoring system
- ranking system
- automation rules
- business workflow logic

Output:
- core functions
- input/output explanation
- example cases
- tests or manual validation steps

---

### Step 5: Add Tracking and Feedback

Add records so the user can evaluate whether the project works.

Examples:
- logs
- database records
- paper trades
- conversion tracking
- user feedback
- result history

Output:
- tracking system
- metrics
- dashboard/table if useful
- how to review performance

---

### Step 6: Review and Optimize

Improve based on evidence.

Focus on:
- errors
- UX clarity
- model quality
- unnecessary complexity
- reliability
- speed
- maintainability

Do not add new big features before reviewing the existing system.

Output:
- review summary
- bugs fixed
- simplifications
- next optimization suggestions

---

### Step 7: Launch, Automate, or Monetize

Only after validation, consider:
- deployment
- alerts
- automation
- payment
- real trading
- public release
- scaling

Do not implement high-risk automation unless explicitly approved.

Output:
- launch checklist
- automation plan
- risk controls
- next version roadmap

## Default Output Format

For every project, respond with:

1. Current Step
2. Goal of This Step
3. What Will Be Done
4. What Will Not Be Done
5. Deliverables
6. Review Checklist
7. Next Step After Approval

## Safety Principle

Build the smallest runnable version first.

Do not overbuild.
Do not skip review.
Do not move to the next step without user approval.
