# COBOL Account System Documentation

This directory documents the COBOL application in `src/cobol/`. The application
provides a command-line account-management interface with an in-process account
balance. It is a legacy account model and does not yet include student records,
student identifiers, or persistent database storage.

## Source files

### `src/cobol/main.cob`

**Program:** `MainProgram`

This is the application entry point. It displays the account menu, accepts the
user's menu choice, and dispatches work to `Operations`.

Key functions:

- Runs the menu loop until the user chooses Exit.
- Accepts menu choices 1 through 4.
- Calls `Operations` with `TOTAL ` to view the balance.
- Calls `Operations` with `CREDIT` to credit the account.
- Calls `Operations` with `DEBIT ` to debit the account.
- Sets the continue flag to `NO` for Exit and reports invalid choices.

### `src/cobol/operations.cob`

**Program:** `Operations`

This program implements the account operations exposed by the menu. It reads
and updates the stored balance through calls to `DataProgram`.

Key functions:

- **View balance (`TOTAL `):** Reads the stored balance and displays it.
- **Credit account (`CREDIT`):** Prompts for an amount, reads the current
  balance, adds the amount, writes the new balance, and displays the result.
- **Debit account (`DEBIT `):** Prompts for an amount, reads the current
  balance, and performs the debit only when sufficient funds are available.
- **Insufficient-funds handling:** Displays `Insufficient funds for this debit.`
  and leaves the stored balance unchanged.

### `src/cobol/data.cob`

**Program:** `DataProgram`

This program acts as the application's in-memory data store. It holds the
single account balance and supports read and write operations.

Key functions:

- **`READ`:** Copies `STORAGE-BALANCE` into the caller's balance field.
- **`WRITE`:** Copies the caller's balance into `STORAGE-BALANCE`.

## Student account business rules

The application currently represents one shared account rather than individual
student accounts. The following rules are implemented in the COBOL sources:

- The account balance starts at **1000.00** on each application run.
- Credits increase the account balance.
- Debits are permitted only when `final balance >= debit amount`.
- A debit that exceeds the available balance is rejected with no balance change.
- The balance and amount fields use `PIC 9(6)V99`, providing six digits before
  the decimal point and two digits after it.
- Account balances are stored in process working storage, not in a file or
  database. Restarting the application resets the balance to 1000.00.
- The application does not define overdraft, credit limits, negative balances,
  fees, transaction histories, or student-specific access controls.

## Program call flow

```text
MainProgram
  -> Operations ('TOTAL ', 'CREDIT', or 'DEBIT ')
       -> DataProgram ('READ' or 'WRITE')
```

The operation names and menu values are expected to match exactly. `TOTAL ` and
`DEBIT ` include trailing spaces because they are defined as six-character
`PIC X(6)` values.

## Data flow sequence diagram

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations
    participant Data as DataProgram

    loop Until user exits
        Main->>User: Display menu
        User->>Main: Select 1-4

        alt View balance
            Main->>Ops: Call Operations("TOTAL ")
            Ops->>Data: Call DataProgram("READ", balance)
            Data-->>Ops: Return stored balance
            Ops->>User: Display current balance
        else Credit account
            Main->>Ops: Call Operations("CREDIT")
            Ops->>User: Prompt for credit amount
            User-->>Ops: Enter amount
            Ops->>Data: Call DataProgram("READ", balance)
            Data-->>Ops: Return stored balance
            Ops->>Ops: Add amount to balance
            Ops->>Data: Call DataProgram("WRITE", balance)
            Data-->>Ops: Store updated balance
            Ops->>User: Display new balance
        else Debit account
            Main->>Ops: Call Operations("DEBIT ")
            Ops->>User: Prompt for debit amount
            User-->>Ops: Enter amount
            Ops->>Data: Call DataProgram("READ", balance)
            Data-->>Ops: Return stored balance
            alt Sufficient funds
                Ops->>Ops: Subtract amount from balance
                Ops->>Data: Call DataProgram("WRITE", balance)
                Data-->>Ops: Store updated balance
                Ops->>User: Display new balance
            else Insufficient funds
                Ops->>User: Display insufficient-funds message
            end
        else Exit
            Main->>Main: Set continue flag to "NO"
            Main->>User: Display goodbye message
        else Invalid choice
            Main->>User: Display invalid-choice message
        end
    end

    Main->>Main: STOP RUN
```

