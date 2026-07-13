# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repository stores general-purpose, reusable **skills** for AI coding assistants. It is a
content/storage repo, not an application — there is no build, test, or run step. Skills are meant
to be portable across projects, so keep them free of project-specific assumptions.

## Conventions

- One skill per directory, named in kebab-case.
- Each skill directory contains a `SKILL.md` defining what it does and when to use it, plus any
  supporting scripts or reference files.
- Because skills are general-purpose, avoid hardcoding paths, tooling, or details specific to any
  single downstream project.
