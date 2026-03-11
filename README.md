# APEX_DEBUG Instrumentation Demo

This repository contains a small Oracle APEX demo application that shows how **APEX_DEBUG can be used to instrument PL/SQL business logic behind an APEX page**.

The goal of this example is to demonstrate how developers can trace the execution flow of database routines during runtime.

---

## Scenario

The application simulates a simplified **Accounts Payable scheduling routine**.

A supplier payment must respect a minimum lead time between the **entry date** and the **payment date**.

The rules used in this example are:

* **15+ days** → Payment can be scheduled normally
* **10–14 days** → Payment allowed but flagged as an operational alert
* **< 10 days** → Payment cannot be scheduled and must be renegotiated

The APEX page collects:

* Supplier Name
* Entry Date
* Due Date
* Payment Date
* Amount

The PL/SQL package evaluates the rule and records the result.

---

## Debug Instrumentation

The routine is instrumented using `APEX_DEBUG` to expose the execution flow.

Example debug messages:

```
[AP_PAYABLES] Starting payables scheduling routine
[AP_PAYABLES] Lead time calculated: 2 day(s)
[AP_PAYABLES] Classification completed: status=BLOCKED
[AP_PAYABLES] Operational risk detected
```

All messages use the prefix:

```
[AP_PAYABLES]
```

This makes it easy to filter them inside the APEX debug log.

---

## How to Use

1. Import the application file into Oracle APEX.

2. Run the page and enable **Debug Mode**.

3. Submit the form.

4. Open the **Debug log** and filter by:

```
[AP_PAYABLES]
```

You will see the full execution path of the routine.

---

## Files

```
f126.sql
```

Contains the APEX application export and the database objects used in the demo.

---

## Author

Denio Flavio
Oracle APEX Developer
Oracle ACE Apprentice 

---
