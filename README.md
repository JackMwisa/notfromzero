# Not From Zero

A portfolio without borders: proof of learning that belongs to the learner.

## The problem

When people are displaced, their education goes with the institution that issued it. Schools close, governments won't issue documents, and the receiving country has no way to check what's left. Many displaced young people build real skills afterward, through self-study, informal work and community roles, but none of that comes with a certificate, because no institution ever recorded it.

Hiring has now made this worse. Automated screening checks for records it can verify, so people without an institutional trail are filtered out before a human ever sees them. The problem is no longer only lost paper. It's being invisible to the systems that decide who gets seen.

## What this is

Credentials that belong to the learner:

* held on the person's own phone
* signed by the issuing school or organization
* verifiable offline, with no call back to the issuer
* built on open standards ([W3C Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/))
* no central database, no biometrics

Plus an issuing kit, so a school or a small organization can issue credentials without running any infrastructure of its own.

Each learner can also publish a personal link: a portfolio page they choose to create, control, and can switch off. It is human-readable for a recruiter and machine-readable for a screening system, and the issuer's signature can be checked directly in the browser. The page is a static file, so any partner can host it without running a database, and the learner's phone remains the source of truth.

## Who decides

Today, the institution decides whether your learning counts. That works until the institution is the thing you had to leave behind. A closed school, a government that won't issue documents, a registrar across a border you cannot cross: in each case the proof exists, but the person who earned it cannot reach it. This project moves that proof to the person who earned it, so that a credential survives the institution that issued it.

## Threat model

* **If the phone is seized:** only the credentials stored on that device are exposed. There is no account to compromise and no server holding the person's other records. Credentials can be re-issued to a new device.
* **What the system never stores:** biometrics, immigration or refugee status, location history, a central index of learners, or any record of who has verified a credential.
* **What a verifier learns:** only the specific credentials the person chose to share, plus the issuer's signature. Not their full history, not their other credentials, not who else has seen them.
* **Refugee status:** never implied by the credential itself. A credential issued through this project is indistinguishable from any other credential on the same standard, so holding one does not disclose displacement.
* **Personal links:** private by default, created only when the learner chooses, revocable at any time, and portable between hosts.

**Known limitation:** verifying a signature requires finding the issuer's public key, which usually depends on the issuer's domain or a registry. If the issuer disappears entirely, that chain can break. This is the exact gap the pilot below addresses, and it is why the project does not stop at credentials alone.

## When the records are gone

Many people can't get documents at all. A planned pilot will rebuild a skills record from other evidence: statements from former teachers, short assessments, work samples, partial documents.

AI assists by drafting and mapping evidence to recognized qualification frameworks. A person or an accredited body always makes the final decision. We will publish what works and what doesn't, including bias across languages.

## Partner

Built in discussion with [Up With Africa](https://africaup.org), a refugee-led organization in Kampala, Uganda, which trains refugees in technology and runs a Talent Hub connecting them to remote employers.

> **Verify before submitting:** describe only what has actually been agreed. If they have confirmed co-design and pilot participation, say "built with." If the conversation is still open, keep "in discussion with." Reviewers read overclaiming as risk.

## Status

Early design. Repository created, scope defined, and architecture decisions documented. Next: a working prototype of the issuing kit and a single end-to-end credential, issued, held, shared by link, and verified offline.

## Who I am

A software engineer and refugee advocate working on access to skills and credential recognition for displaced young people, including as a speaker at the first UN Youth Townhall in Heidelberg.

## License

MIT for code, CC BY 4.0 for documentation.