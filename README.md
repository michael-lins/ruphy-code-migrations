# Ruphy Code Migrations

> Deterministic AI-driven code evolution for Ruby projects.

## What is this?

Ruphy Code Migrations brings a familiar idea from Rails — migrations — into the world of AI-assisted development.

Instead of manually prompting an LLM and hoping for consistent results, you define **versioned, replayable code changes**.

Think:

- `db:migrate` → evolves your database  
- `code:migrate` → evolves your codebase via AI  

---

## Why?

LLMs are powerful, but:

- outputs are not deterministic  
- prompts are not versioned  
- results are hard to reproduce  

This project solves that by introducing:

- **structured prompts (migrations)**
- **controlled execution**
- **snapshots + lockfiles for reproducibility**

---

## Core Concepts

### 1. Code Migrations

Each migration defines intent:

```ruby
class CreateUser < Ruphy::CodeMigration
  def up
    prompt <<~PROMPT
      Create a User model with name and email.
    PROMPT
  end
end
```

---

### 2. Structured Output

LLMs must return machine-readable actions:

```json
{
  "actions": [
    {
      "type": "create_file",
      "path": "app/models/user.rb",
      "content": "class User < ApplicationRecord\nend"
    }
  ]
}
```

---

### 3. Snapshots

Every execution is recorded:

- prompt
- actions
- affected files

This enables auditing and replay.

---

### 4. Lock Mode

Lock a migration to reuse its previous result:

```yaml
locked:
  create_user: true
```

This turns a non-deterministic system into a reproducible one.

---

## CLI

```bash
rails ruphy:migrate
```

---

## Vision

Ruphy is not just an AI tool.

It is an attempt to bring:

- structure  
- reproducibility  
- discipline  

into AI-assisted software development.

---

## Status

Early prototype.

Focus:
- Ruby-first
- minimal, composable core
- real-world experimentation

---

## Roadmap

- [ ] Real LLM integration (Claude / OpenAI)
- [ ] Diff-based updates
- [ ] Validation + test feedback loop
- [ ] Multi-project support
- [ ] Gem extraction

---

## Philosophy

LLMs are not deterministic.

So instead of forcing determinism, we:

> **build deterministic systems around them**

---

## License
MIT
