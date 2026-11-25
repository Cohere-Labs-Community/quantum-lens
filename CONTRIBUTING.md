# Contributions and Reviews

Thank you for your interest in contributing! We welcome individuals from all backgrounds and experience levels. You do not need prior quantum research experience to make a meaningful contribution.

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) and [Roadmap](ROADMAP.md) before getting started.

## Ways to contribute

Contributions may include:

- Mathematical derivations, scientific experiments and literature reviews.
- Quantum simulations, software implementations and analytical tools.
- Interactive visualizations, interface design and accessibility improvements.
- Scientific and technical reviews.
- Testing, debugging and reproducibility improvements.
- Documentation, original explanations and demonstrations.
- Community support, mentorship and knowledge sharing.

Anyone can contribute or review work based on their interests, knowledge and expertise. Contributors are not restricted to specific roles or disciplines.

## Getting started

1. Browse open issues and the current milestone. Look for `good first issue`, `help wanted` or `needs review`.
2. Comment on an issue with your interest, proposed approach and any support you need. Coordinate with maintainers before starting substantial work to avoid duplication.
3. If you have an idea, open an issue describing the problem, expected behaviour, relevant references and how the proposed solution could be tested.
4. Fork the repository if you do not have write access, clone it and create a dedicated branch for your changes.
5. Follow the setup instructions in the README. Coordinate significant tooling, dependency and architectural decisions through an issue before implementation.
6. Add or update tests and documentation alongside your changes.
7. Personally open a draft pull request early if feedback would help.

If you can no longer work on an assigned issue, please communicate this so it can be made available to another contributor.

## Branching and development workflow

The `main` branch must remain stable and contain reviewed, validated contributions.

All contributors, including maintainers, must:

- Create a dedicated branch for each feature, fix or contribution.
- Create branches from an up-to-date version of `main`.
- Keep changes focused on the associated issue.
- Write clear and meaningful commit messages.
- Submit changes through a pull request.
- Resolve required review comments and automated checks before merging.

Suggested branch naming conventions include:

- `feat/12-bloch-coordinates`
- `fix/24-phase-validation`
- `docs/31-measurement-bases`
- `test/42-gate-identities`
- `research/51-phase-interventions`

Direct pushes to `main`, force pushes to `main`, and merging unreviewed contributions are prohibited. Contributors must not approve or merge their own pull requests.

Only authorized maintainers may merge approved contributions.

## Contributor identity and attribution

We value accurate attribution, intellectual honesty and recognition of human contributions.

All contributors must:

- Provide their full professional or chosen name in the pull request.
- Ensure Git commit author information accurately reflects their identity.
- Acknowledge all human collaborators and their contributions.
- Provide accurate attribution for external work, ideas and resources.

Nicknames, aliases, pseudonyms and anonymous identities are not accepted as substitutes for the required full name. GitHub usernames may differ from contributors' full names.

Pull requests that do not comply with the attribution requirements will be closed. Contributors may resubmit their work once the requirements have been satisfied.

Contributors should understand that attribution information may become part of the project's publicly accessible Git history.

## Pull requests

All pull requests must be personally created and submitted by a human contributor. Autonomous AI agents, bots and automated systems must not create or submit pull requests on behalf of contributors.

Approved repository automation, such as continuous integration workflows and maintainer-authorized dependency management tools, is exempt from this restriction.

Follow the [pull request template](.github/pull_request_template.md) when submitting changes.

Keep changes focused and explain why they are needed. Link the associated issue using `Closes #12` when applicable.

Each pull request should include:

- The contributor's full name and relevant human collaborators.
- A summary of the changes and their motivation.
- The associated issue or requirement.
- Implementation details and relevant scientific assumptions.
- Testing performed and actual results.
- Relevant references, limitations and dependencies.
- Disclosure of AI-assisted development.
- Screenshots, demonstrations or examples where applicable.

Avoid unrelated refactoring. Do not commit credentials, generated environments, private data, proprietary materials or unauthorized third-party content.

Before requesting review, check that:

- [ ] I personally created and submitted this pull request.
- [ ] I have provided my full name and credited human collaborators.
- [ ] My changes address the agreed issue and acceptance criteria.
- [ ] I understand and have independently reviewed all submitted changes.
- [ ] Existing tests pass and new behaviour is appropriately tested.
- [ ] Documentation and examples are updated where applicable.
- [ ] Numerical conventions, units and assumptions are explicit where applicable.
- [ ] External sources and dependencies are attributed and license-compatible.
- [ ] All AI-assisted development has been disclosed.
- [ ] Known limitations and remaining uncertainties are disclosed.
- [ ] I have the right to submit the contributed material.

Pull requests that do not satisfy mandatory contribution requirements may be closed.

## AI-assisted development

We permit responsible AI-assisted development while maintaining human ownership, accountability and scientific integrity.

AI tools may assist with brainstorming, implementation, debugging, mathematical exploration, testing, documentation and other development activities.

However, contributors must:

- Personally review, understand and verify all AI-assisted work.
- Take full responsibility for the correctness, originality, security and licensing of submitted contributions.
- Disclose AI-assisted development in the pull request, including the tools used, the nature of assistance, affected components and verification performed.
- Independently verify AI-generated mathematical derivations, calculations, references and scientific claims.
- Explicitly state that no AI assistance was used when applicable.
- Ensure AI-assisted contributions comply with all project standards.

The following are prohibited:

- Autonomous AI agents creating or submitting pull requests.
- Autonomous AI agents submitting reviews or approvals on behalf of contributors.
- Submitting generated content that the contributor cannot explain, verify or maintain.
- Fabricating references, experimental results, test results or mathematical derivations.
- Concealing AI-assisted development.
- Sharing confidential, private or restricted information with external AI tools.

AI tools are not recognized as contributors or authors. Human contributors retain responsibility for all submitted work.

Failure to comply with this policy may result in closure of the pull request. Deliberate or repeated violations may result in further action under the project's Code of Conduct.

## Scientific and technical standards

QuantumLens is committed to mathematical correctness, scientific integrity, reproducibility and maintainable software.

For scientific functionality, contributors should document, where applicable:

- Mathematical definitions and derivations.
- Assumptions and boundary conditions.
- Reference values and expected behaviour.
- Numerical precision and tolerances.
- Experimental configurations and reproducibility instructions.
- Relevant scientific references.
- Known limitations and uncertainties.

Validate implementations using analytical examples and, where appropriate, independently verified results or an independent simulator.

Clearly distinguish between exact probabilities and empirical measurement frequencies, statevector simulations and physical quantum hardware observations, and illustrative experiments and validated research claims.

Use controlled random seeds where sampling reproducibility matters. Report actual experimental and test results rather than expected or assumed outcomes.

Software implementations should prioritize readability, modularity, maintainability, appropriate testing, security and compatibility with agreed project conventions.

Significant architectural changes and new dependencies must be discussed before implementation.

## Review and approval process

All contributions must undergo independent human review before being merged into `main`.

Anyone may participate in reviews based on their knowledge and expertise. Reviewers should assess the following, where applicable:

- Mathematical and scientific correctness.
- Experimental validity and reproducibility.
- Code correctness, quality and maintainability.
- Test coverage and reliability.
- Security and performance.
- Accuracy of documentation and references.
- Licensing, attribution and compliance with project policies.

Reviewers should only approve work within their competence and seek additional input where necessary.

The level of review required depends on the nature and complexity of the contribution. A minor documentation correction may require a straightforward review, while a scientific implementation may require validation across multiple areas.

If the required expertise is unavailable, the contribution should remain in draft or be deferred rather than bypassing review requirements.

Reviewers should communicate their reasoning, identify unresolved concerns and distinguish mandatory corrections from optional suggestions.

Contributors must not approve their own pull requests. All required approvals, automated checks and outstanding review concerns must be resolved before a maintainer merges a contribution.

## Originality, attribution and licensing

QuantumLens is licensed under the Apache License 2.0. By intentionally submitting a contribution for inclusion, you agree to license it under the project's license, subject to its terms.

Only contribute material you have the right to share. Disclose any employer, institutional or third-party restrictions before submission.

Textbooks, papers and other resources may inform scientific work, but contributions must use independently written explanations, implementations, exercises and visualizations, or materials with compatible permissions.

Contributors must:

- Cite relevant scientific and technical sources.
- Respect copyright and intellectual property rights.
- Preserve required third-party license and copyright notices.
- Verify the licensing compatibility of external code, datasets, dependencies and assets.
- Obtain appropriate permission before reproducing protected material.

Free online access and attribution alone do not grant permission to reproduce copyrighted content.

Do not copy distinctive textbook examples, illustrations, exercises or explanations without authorization or a clearly applicable license or legal exception.

These requirements apply equally to independently authored and AI-assisted contributions.

## Recognition and research outputs

QuantumLens recognizes the value of all meaningful contributions, including software development, research, reviews, documentation, testing, mentorship and community support.

Contributions will be acknowledged through GitHub history and, where appropriate, release notes, contributor acknowledgements and other project materials.

All attribution must accurately reflect the nature and extent of individual contributions.

Any future academic publication will establish authorship criteria separately, based on actual scholarly contributions and applicable publication venue policies.

Participation does not automatically guarantee academic authorship, payment, certification, employment or other benefits.

## Security and responsible disclosure

Do not disclose security vulnerabilities, credentials, confidential information or sensitive personal data through public issues or pull requests.

Report security vulnerabilities privately through the project's designated security reporting channel.

Do not intentionally introduce malicious code, unauthorized data collection, hidden tracking mechanisms or insecure dependencies.

## Community and governance

Treat feedback as collaborative. Ask questions, explain reasoning and review the work rather than the person.

Maintainers coordinate priorities, facilitate reviews, resolve disagreements and document significant decisions through issues or pull requests.

Participation is voluntary. Communicate changes in availability so tasks can be reassigned without pressure.

For general questions, use the project's issues or agreed community channel.

For conduct or safety concerns, follow the confidential reporting process in the [Code of Conduct](CODE_OF_CONDUCT.md). Do not report sensitive incidents through public issues.

Thank you for helping us build a scientifically grounded, accessible and collaborative open-source project.