# deegtal organization defaults

Default issue templates and pull request template for every repository in the `deegtal` organization that does not define its own.

- **Feature**, **Bug** and **Task** forms: a short summary at the top (goal, done-when criteria, links to QMS requirement and risk IDs), then optional details.
- **Bug** form also covers problem resolution (IEC 62304 §9): affected version, safety and security relevance, investigation, fix verification, regression tests.
- **Feature** form includes a change-impact section: released software affected, possible regulatory impact, regression scope.
- **Pull request template**: linked tickets and requirement IDs, unit tests, SOUP changes, and the review checklist that records code review and unit verification (IEC 62304 §5.5).

Design-control records (requirements, risks, verification) live in `deegtal/dEEGtal-QMS`, which has its own forms.

This repository must stay public for GitHub to apply the defaults. Do not put product information here.
