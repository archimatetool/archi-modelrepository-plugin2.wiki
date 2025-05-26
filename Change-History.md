## The Change History

### Background

The Change History is a record of all changes made to a repository over time, stored as a series of commits. Each commit represents a snapshot of the repository at a specific point, capturing modifications to the model, along with metadata like the author, date, and a commit message describing the changes.

- **Commits**: The building blocks of the history. Each commit is a unique, immutable snapshot of the repository model's state, identified by a SHA-1 hash ID (e.g., a1b2c3d). Commits are linked in a chain, forming a timeline of changes. Merges create commits with multiple parents.

- **Branches**: Branches are pointers to specific commits in the history. They allow parallel development, and the history diverges when branches are created. The default branch is called "main". Merging branches integrates their histories.

- **Immutability and Integrity**: The history is immutable—once a commit is made, it cannot be altered unless you undo a commit.

### Layout
- Table
- Columns
- Message preview
- Branch combo
- Table icons and colours
- Remote and Local

## Actions

### Compare

### Extract Model from this Commit

### Restore to this Commit

### Undo the Latest Commit

### Reset to the Remote Commit

## Options

### Show History of Selected Object

### Sort
- Topological
- Keep Branches Together
- By Time
