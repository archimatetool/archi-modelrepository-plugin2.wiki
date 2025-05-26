## The Change History

### Background

The Change History is a record of all changes made to an Archi model in a repository over time, stored as a series of commits. Each commit represents a snapshot of the repository at a specific point, capturing modifications to the model, along with metadata like the author, date, and a commit message describing the changes.

- **Commits**: Each change to the Archi model (e.g., adding a business process or updating a diagram) is saved as a commit, forming a chronological history. Merges create commits with multiple parents.

- **Branches**: Teams can work on separate branches for different features or experiments, with each branch maintaining its own history until merged. Branches are pointers to specific commits in the history. They allow parallel development, and the history diverges when branches are created. The default branch is called "main". Merging branches integrates their histories.

- **Merges**: coArchi handles merges to integrate changes from multiple contributors, potentially creating merge commits with multiple parents.

- **Immutability and Integrity**: The history is immutable—once a commit is made, it cannot be altered unless you undo a commit.

### Features

<img src="https://github.com/user-attachments/assets//9029216a-374d-4b81-8088-853522b12067" width="708" alt="Change History" title="Change History">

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
