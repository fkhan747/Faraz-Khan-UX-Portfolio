# FinVista Case Study Preview

> Draft for review. This is a new editorial draft only. It does not replace the live FinVista page or change the default branch. The client remains anonymized. Before any live deployment, confirm that publishing NDA work openly is intended.

## FinVista: Designing the Handoff in Assisted Lending

**A lending app run by sales staff, designed around the moments they turn the phone around and hand it to the borrower.**

**Role** Senior UX Lead · **Duration** 5 months · **Team** 2 designers, 1 PM, 8 engineers · **Platform** Native Android · **Scope** Six lending products

### The short version

I led the redesign of a paper-heavy loan origination process into an 11-step Android workflow for a large Indian non-bank lender. The app was primarily used by sales and call-centre staff, not by borrowers. Borrowers took the phone only for identity checks, consent, document capture and signatures.

That distinction shaped the product. I designed a fast working mode for staff and a focused handoff mode for borrowers, then built a shared component system so the approach could extend beyond the two-wheeler loan used as the proving ground.

The project reports 60% faster loan processing and 40% less training time for new staff. In five rounds of usability testing with 24 participants, task success rose from 62% to 94%, while the System Usability Scale score increased from 58 to 86.

## The challenge

A loan application involved more than 40 fields, several staff roles and a borrower who had to step in at specific points. On paper, consent and signatures could be collected out of sequence, documents could arrive days later, and data-entry errors could mean another visit.

The digital product had to work across six lending products, on budget Android phones and unreliable connections. It also had to protect borrower information when a staff member handed over a device that contained other applications and customer records.

The key design problem was not simply how to digitize a long form. It was how to make the handoff clear, safe and understandable without slowing down the person who used the app all day.

## My role

I led UX across the six-product scope, with the two-wheeler journey as the first implementation. My work included the workflow architecture, field observation, competitive review, prototyping and usability testing, interaction and visual design, and the reusable component system. I partnered with product, engineering and operational stakeholders on the delivery.

## What I learned

I reviewed the paper process and five Indian lending apps, then observed staff working through applications in stores. The competitor review showed a useful pattern: many products handled a single borrower-led flow, but this product had multiple staff roles and a shared device. Store managers also needed a portfolio view for monitoring work, rather than another data-entry flow.

The most important distinction was between the person who operated the app and the person who had to make a legally meaningful decision in it. Staff moved through many applications. A borrower might see only a handful of screens, briefly, at moments involving identity, consent or commitment.

So I treated the product as two modes within one journey:

- **Work mode:** compact, predictable and efficient for staff completing applications throughout the day.
- **Handoff mode:** focused on one borrower action, with plain-language context and unrelated application information out of view.

## The design decisions

### 1. Break the application into focused steps

The first concepts used long, scrollable forms and accordions. They made a large set of fields difficult to scan, and the viewport behaved unpredictably on lower-end devices. I moved the journey to 11 steps, with one primary job on each screen.

This added steps and taps, but reduced the amount of information someone had to hold in mind at once. I paired the step count with journey-level progress so staff could understand both where they were and how far remained.

### 2. Make handoff a distinct interaction state

At borrower handoff, the app shifts from staff data entry to a single focused task. The screen explains what is being requested and what happens next. The staff queue and internal information are hidden while the borrower is using the device.

This was not just a readability treatment. During testing, people could leave a consent screen and expose other applications or customer information. I treated that as a privacy and workflow failure, then constrained the handoff to the relevant step until the borrower completed it.

### 3. Design consent for understanding

In store observations, borrowers sometimes signed without reading dense compliance copy. I rewrote the handoff screens around one clear question, why the information was needed, and what would happen next. The intent was to make the required action understandable, not to remove required disclosures.

### 4. Design for interruption and unreliable connections

Staff could be interrupted or lose connectivity while moving through a dealership. The journey needed clear resumption, visible progress and saved application state. Credit-bureau and banking checks could also take several seconds, so the interface needed a clear waiting state and protection against repeated submissions.

## How the work changed through testing

I ran five rounds of moderated usability testing with 24 participants across staff, store managers and borrowers, using prototypes on budget Android devices.

Three observations changed the design:

- **The long form created fatigue.** I replaced it with the 11-step flow and a single main task per screen.
- **Completed steps felt like dead ends.** After six sales executives struggled to find how to edit previous information, I made edit controls persistent and the route back visible.
- **Borrowers agreed without understanding.** I simplified the language and made the reason for each handoff action and its next step explicit.

Across the rounds, task success rose from 62% to 94%, and the System Usability Scale score moved from 58 to 86.

## From one journey to a product system

The first journey was for two-wheeler loans, but the same foundation needed to support consumer durables, personal loans, used cars, tractors and three-wheelers. I created a library of more than 100 Android components and shared foundations for type, spacing, forms, cards and feedback.

The product logic could then adapt to different evidence requirements without rebuilding the experience from scratch. For example, a tractor application could use land revenue information where a salaried applicant flow asked for employment details.

## Results

The project reports the following outcomes:

| Measure | Reported result |
|---|---:|
| Loan processing time | 60% faster than the paper flow |
| New-staff training time | 40% less |
| Usability testing | 5 rounds, 24 participants |
| Task success | 62% to 94% |
| System Usability Scale | 58 to 86 |
| Shared design system | 100+ components across six products |

The operational figures describe the live two-wheeler flow compared with the paper process. The usability scores describe the prototype testing rounds. These are different kinds of evidence, so I have kept them separate.

## What I would do differently

I would involve field staff in the first design round and test outdoors on lower-end devices sooner. The work also reinforced that visual polish in a design tool does not guarantee legibility in bright daylight. I would make field conditions, latency and error recovery explicit acceptance criteria from the start.

## The takeaway

The most consequential part of this lending product was not the form. It was the moment responsibility moved from staff to borrower. Designing that transition as a first-class part of the workflow made the product clearer for borrowers, safer for staff and more reusable across the wider lending portfolio.
