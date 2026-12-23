# LedgerLab

[![Tests](https://github.com/bdonkers04/ledger-lab/actions/workflows/test.yml/badge.svg)](https://github.com/bdonkers04/ledger-lab/actions/workflows/test.yml)

A banking transaction simulator in Java 21, with no third-party dependencies. It explores how to move money safely when many transfers happen at once.

## The problems it solves

| Problem | Approach |
|---|---|
| Two transfers in opposite directions can deadlock | Account locks are always taken in the same order, by account ID |
| A retried request could charge someone twice | Each operation has an idempotency key, so a repeat returns the first result |
| Decimal rounding can lose cents | All amounts use `BigDecimal` with two decimal places |
| A failed transfer could leave money half-moved | Debit and credit happen while both accounts are locked |
| Someone needs to review what happened | Every posted transaction goes into an append-only ledger |

It also flags transfers of $10,000 or more and supports scheduled payments.

## Run it

You need JDK 21 or newer and Maven.

```bash
mvn compile
java -cp target/classes dev.portfolio.bank.Main
```

## Test it

```bash
mvn test-compile
java -ea -cp "target/classes:target/test-classes" dev.portfolio.bank.BankServiceTest
```

On Windows, use `;` instead of `:` between the two paths.

One test runs 100 transfers at once on virtual threads and checks that the total balance hasn't changed.

## How it's organized

- **`BankService`** runs every transaction and owns the ledger, idempotency keys and payment schedule.
- **`Account`** controls changes to a single balance.
- **`LedgerEntry`** is the record of what happened.
