# work-items

A simple repository for tracking work items.

## Purpose

`work-items` serves as a lightweight, markdown-based place to capture and organize
work items — tasks, ideas, and follow-ups — without the overhead of an external
tool. Each item is just a file (or entry) that can be read, edited, and reviewed
through normal git workflows.

## Setup

No build step or dependencies are required. Clone the repository and start editing:

```sh
git clone https://github.com/boxcee-interview/work-items.git
cd work-items
```

## Usage

- Add a work item by creating or updating a markdown file in the repository.
- Track progress directly in the file (status, owner, notes, due date, ...).
- Commit changes with a clear message so the item history stays auditable in git.

The repository intentionally has no runtime; `.gitignore` excludes common editor
and OS noise files so working copies stay clean.
