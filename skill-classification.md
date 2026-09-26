---
type: guide
title: Skill classification
description: Rules for adding, naming, reclassifying, and preserving personal and vendor-backed skills.
tags: [skills, maintenance, provenance]
---

# Skill classification

There are exactly three repository types: personal skills, original vendor skills, and customized vendor skills. Classification controls README placement and `update.py`; `setup.py` installs all discovered types uniformly.

## Personal skills

Create `skills/<skill-name>/SKILL.md`, keep supporting files in that directory, and add the skill to `README.md` under **My Skills**. Do not add it to `UPSTREAM` or `PATCHED`. This is the correct class for locally authored behavior that has no vendor synchronization contract.

## Original vendor skills

Use the official upstream skill name as the directory name. Add an `UPSTREAM["<name>"]` mapping in [`update.py`](https://github.com/stanley50z/sz-skills/blob/main/update.py), add a source link and description to the README vendor table, and leave it out of `PATCHED`. The updater will refresh its files from the GitHub Contents API.

## Customized vendor skills

Customization is a conversion, not a way to create a new vendor skill from scratch:

1. Start with an installed original vendor skill.
2. Make local edits while retaining its official local name.
3. Keep the upstream mapping for provenance.
4. Add the name to `PATCHED` so updates skip it.
5. Move or list it under **Vendor Skills (customized)** and record the rationale when useful.

This prevents an upstream pull from overwriting deliberate local behavior. The current customized inventory is maintained in [the catalog](skill-catalog); rationale for the Matt Pocock suite is in [`docs/mattpocock-customization-rationale.md`](https://github.com/stanley50z/sz-skills/blob/main/docs/mattpocock-customization-rationale.md).

## Safe change checklist

Verify `SKILL.md`, official naming, README category, `UPSTREAM`/`PATCHED` consistency, and installation with `python setup.py`. Run the focused tests in [validation and tests](validation-and-tests). Do not special-case a type in `setup.py`: its contract is discovery and installation, not ownership.
