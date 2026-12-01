---
id: 668e1b85-b480-4849-b29c-4824952f42e6
title: About pilot 10
weight: 10
lastmod: 2026-12-01T23:23:10+01:00
last_editor: Erik Hagen

---
## Background

The pilot will try out a minimum viable product (MVP) of the data space concept, here called a *dataområde* in Norwegian, and learn how the concept works under Norwegian conditions in public administration and across sectors. It is important to try out a data space on a small, controlled scale before building heavy or extensive infrastructure.

Upcoming pan-European frameworks such as EHDS (European Health Data Space), and collaboration around children, young people and welfare, make it important to govern what data is used for. Access should be limited to a specific purpose, governed by machine-readable terms and possible to withdraw when the basis changes.

See also [Simpl](/en/innsikt/eu-relatert/data-spaces/loesninger/simpl/) under Insight.

## Objectives

The objective is to gain practical experience with setting up a data space, both in terms of technical solutions and other aspects.

It has not yet been decided which use cases will be in scope, but it has been proposed to start by making pupil data from two municipalities available to a county authority without sending copies, and to be able to withdraw access and data where possible. The pupil data is then still managed and stored by the municipalities, while the county authority gets access to the data it needs. Access is regulated by a digital, machine-readable agreement stating who gets access to which data, for what purpose and on what terms. These are rules that the systems can understand and enforce, not just a traditional signed agreement or a PDF document. It must be possible to change or withdraw access when needed.

The pilot will show that the five basic pillars that distinguish a data space from an ordinary integration work in practice under Norwegian conditions:

| Pillar | What it means in the pilot |
|---|---|
| 1. Data sovereignty | The municipalities keep ownership and control of pupil data locally (federated custody). They do not lose control through copies that cannot be governed once sent. |
| 2. Decentralised collaboration | The county authority uses data from two municipal sources through standardised interfaces, without building point-to-point integrations. |
| 3. Controlled data exchange | Access is governed by a machine-readable usage agreement that sets limits on how the data can be used (usage control). |
| 4. Withdrawal of access and insight | The municipalities can close access and insight at any time, with immediate effect. |
| 5. Common rules and trust | The parties collaborate within agreed limits, with a simple rulebook, verified identities and traceable logging. |

The pilot will also provide a basis for updating the project's playbook for this type of pilot.

## Architecture

The architecture sketch for the MVP, "data space Oppvekst" (childhood and education), has three actors:

- **Municipality A and municipality B** are data providers. They manage the pupil data locally in their own case-handling systems, and the data stays with them.
- **The county authority** is the data consumer, with controlled insight and no local copies.
- **Shared services** are managed jointly by the participants: identity and access, finding data, trust and verification, common concepts, logging and common rules.

How the technical solutions will be implemented has not been decided. To keep the threshold low and in-house development small, X-Road and [Simpl-Open](/en/innsikt/eu-relatert/data-spaces/loesninger/simpl/simpl-open/) are currently being considered, possibly in combination. Integration with Norwegian common solutions such as Maskinporten, [data.norge.no](http://data.norge.no) and others may be considered, depending on what is most useful for getting started quickly.

The pilot uses a limited dataset on competences and skills in a controlled sandbox.

## Capabilities to be tested

The pilot will establish and test ten capabilities, in line with the description from IDSA:

| # | Capability | What it provides | Simpl component | National solution or alternative |
|---|---|---|---|---|
| 1 | Common governance and rules | Common rules for participation, responsibility, data sharing and use for all actors | Simpl Governance | Rulebook drawn up for the MVP, based on the Sitra/1001 Lakes template and the DSSC building blocks |
| 2 | Participant onboarding | A new municipality can be connected without a new bilateral integration | Simpl Onboarding | Manual approval between the parties, X-Road onboarding |
| 3 | Identity and trust | Participants can identify and verify each other and relevant roles | Simpl Identity & Access Management | Maskinporten and enterprise certificates, X-Road |
| 4 | Discovery and data catalogue | The county authority can find and understand data products from several municipalities | Simpl Data Catalogue | data.norge.no (DCAT-AP-NO), X-Road Catalog |
| 5 | Common semantics | Pupil information means the same and can be used across actors | Simpl Schema / Vocabulary Support | Begrepskatalogen, ESCO (skills), X-Road Catalog |
| 6 | Access and usage rules (policy and usage control) | Rules govern who gets access to which data, for what purpose and how it can be used | Simpl Policy / Usage Control | In-house rule engine or ODRL policies, access groups in X-Road |
| 7 | Contract negotiation | Participants can establish terms for access and use automatically, with one agreement instead of one data processing agreement per municipality | Simpl Contract Negotiation (Dataspace Protocol) | Manual agreement signed in advance, X-Road 8 |
| 8 | Governed data access | The county authority gets controlled access to pupil information managed by the municipality | Simpl Data Transfer / Connector | X-Road nodes or own API gateways |
| 9 | Access revocation | Access can be changed or withdrawn when responsibility, role or purpose changes | Simpl Access Revocation | Manual blocking in an API gateway or Maskinporten, X-Road nodes |
| 10 | Observability and auditability | It can be documented who got access to which data, when, why and on what terms | Simpl Monitoring & Logging | Logging and monitoring in X-Road |

With these capabilities in place, the pilot will show that three independent actors can collaborate through common mechanisms, instead of new point-to-point integrations for each pair of actors.

## Scope

The pilot uses selected parts of Simpl as a ready-made toolkit, and will also look more closely at X-Road, which is already used towards the municipal sector in Norway. This makes it possible to test identity, data catalogue, contract negotiation, usage control and revocation quickly and with little technical adaptation for the municipalities.

Outside the pilot:

- full production deployment of the whole Simpl platform and integration with the municipalities' live case-handling systems (the pilot uses synthetic or limited test data)
- marketplaces, settlement and billing
- advanced solutions for processing, data trustee and escrow (confidential compute)
- AI agents and automated agent-to-agent collaboration
- federation of many data spaces and cross-border data sharing
- implementation of EHDS or a complete data space for health and welfare data

## Participants

| Name | Role | Organisation |
| --- | --- | --- |
| Andreas A. Grønbekk | Pilot lead and enterprise architect: leads the MVP work, coordinates the parties and has overall responsibility for architecture, rulebook and scope | KS |
| Torbjørn Moen | SAMT-BU project manager: link to the main project, framework and joint demos | KS Digital |
| Hans Morten Smines | Technical architect | KS Digital |
| Rune Smistad |  | KS Digital |
| Anders Alstad | County authority context, data consumer perspective and assessment of the solution flow | Novari |
| Martin Zeiffert | Subject-matter and data contact for the county authority: data consumer needs, insight and controlled access without local copies | Novari |
| Erik Hagen | Knowledge and technical support for Simpl-Open components in a sandbox | Digdir |

The project owner is Digdir. Subject-matter and data contacts in the two municipalities, with knowledge of pupil data and synthetic test data, have not been settled.

## Not yet settled

The draft plan does not yet cover benefit owners, duration, work packages, dependencies, milestones, objectives (OKR/KPI), budget, risk analysis or communication plan.
