# Security policy

## Reporting a vulnerability

Please report security problems in donka-scorecard privately, through GitHub's
[private vulnerability reporting](https://github.com/youmssi/donka-scorecard/security/advisories/new)
("Report a vulnerability" on the repository's **Security** tab). Do not open a public issue,
pull request or discussion for a vulnerability.

Include what you can of:
- the version or commit affected;
- the steps to reproduce, or a proof of concept;
- what an attacker gains;
- any suggested fix.

## What happens next

| Step | Target |
| --- | --- |
| We acknowledge your report | 3 business days |
| We confirm whether it is a vulnerability, and its severity | 10 business days |
| A fix is released, depending on severity | Critical 7 days, high 30 days, medium 90 days |

We keep you informed until the fix is released. We credit you in the advisory unless you prefer
otherwise.

## Scope

The tool runs on the data scientist's machine and uploads nothing. A problem in what it writes
into a pack (a graph Studio would import wrongly, a sample scenario holding a training row that
should not be there) is in scope, as is a dependency it pins.

## Safe harbour

Research done in good faith is welcome. Within this policy, we will not take legal action
against you. Good faith means:
- testing only installations you own or are allowed to test;
- not accessing, keeping or changing other people's data beyond what you need to show the
  problem;
- giving us reasonable time to fix it before you disclose.
