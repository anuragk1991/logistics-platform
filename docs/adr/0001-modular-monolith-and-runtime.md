# ADR 0001: TypeScript Modular Monolith

- Status: Superseded by ADR 0008
- Date: 2026-12-23
- Superseded: 2026-12-23

## Context and historical decision

The initial architecture exploration selected Node.js 24, TypeScript strict mode and Express 5 for a modular monolith. That decision was documented before the project implementation began.

## Outcome

The project owner subsequently selected PHP and Laravel to align the logistics domain project with their substantial PHP engineering experience and the Laravel ecosystem. ADR 0008 records the current decision and its rationale.

This ADR is retained as an architectural history record. It is not the active implementation specification. No TypeScript/Express application scaffold was created, and no production code needs a framework migration.

## Lessons retained

The original decision to start with a modular monolith, keep domain logic independent from delivery adapters, enforce explicit module ownership and extract services only when evidence justifies it remains valid. Those principles are carried forward in ADR 0008.
