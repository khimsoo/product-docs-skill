# Discovery & Delivery Strategy

## Purpose
A discovery & delivery strategy document explains HOW a product team will work —
how they will identify what to build and how they will build it reliably.

This is grounded in Cagan's SVPG product operating model and Perri's outcome-oriented framework.

---

## Core Principle: Dual-Track (Not Sequential)

The biggest mistake teams make is treating discovery and delivery as phases:
"We discover first, then we deliver."

Cagan's model: discovery and delivery run in PARALLEL, continuously, by the SAME cross-functional team.
Separating them into separate teams or phases creates handoffs, misalignment, and the Build Trap.

---

## Section 1: Discovery Strategy

### What is Product Discovery?
Discovery answers two questions before full investment in building:
1. Are there real users who want this?
2. Can we design a solution that is valuable, usable, feasible, and viable?

### Cagan's Four Discovery Risks
Every significant feature or initiative should be tested against:
- **Value risk**: Will customers actually want this? Will it solve the problem?
- **Usability risk**: Can users figure out how to use this without help?
- **Feasibility risk**: Can we build this with available technology, skills, time?
- **Viability risk**: Does this work for the business (legal, financial, ethical, market)?

### Discovery Techniques (by risk type)
| Risk | Techniques |
|------|-----------|
| Value | Customer interviews, demand testing, concierge MVP, Wizard of Oz |
| Usability | Prototype testing, usability sessions, task analysis |
| Feasibility | Spike / proof of concept, architecture review |
| Viability | Business model canvas, regulatory check, legal review |

### When to Use Discovery
- New product or significant new initiative
- Significant uncertainty about the problem or solution
- Team disagreement about approach
- High cost of failure
For low-risk, well-understood work: proceed directly to delivery.

### Perri's Product Kata (Discovery Loop)
1. What is the outcome we are trying to achieve? (direction)
2. Where are we now in relation to it? (current state)
3. What is the biggest obstacle standing in our way? (identify)
4. What is the smallest experiment we can run to learn? (experiment)
Repeat until confidence justifies delivery investment.

---

## Section 2: Delivery Strategy

### What is Product Delivery?
Once discovery yields sufficient confidence, delivery builds, tests, and deploys the validated solution.

Cagan's delivery principles:
- Small, frequent, reliable releases — at least every 2 weeks (true user-facing releases)
- Instrumentation: observe how features are actually used
- Monitoring: detect problems before customers do
- Nail it before you scale it: validate that capabilities deliver value before scaling investment
- Accountable for outcomes, not just shipping

### Delivery Health Indicators
- Deployment frequency
- Lead time from commit to production
- Change failure rate
- Mean time to recovery
- Team satisfaction and psychological safety

---

## Section 3: Operating Model for Discovery & Delivery

### Team Structure
- Cross-functional: product manager, product designer, engineers — all on ONE team
- Accountable for both discovery and delivery
- Empowered with a problem to solve, not a feature list to ship
- The PM is responsible for value and viability risks
- The designer is responsible for usability
- The engineers are responsible for feasibility

### Cadence
Recommended rhythm:
- **Daily**: Sync on what is being discovered/delivered today
- **Weekly**: Discovery review: what did we learn? What do we test next?
- **Bi-weekly/Sprint**: Delivery review: what shipped? What is the outcome data?
- **Monthly**: Outcome review: are we moving the metric? What should we change?
- **Quarterly**: Strategy review: are our bets still the right ones?

### What a Good Discovery/Delivery Brief Looks Like
For each initiative, document:
1. Problem to solve (outcome framing, not feature request)
2. Target customer / user segment
3. Risks identified (Cagan's four)
4. Discovery plan: what questions we need to answer, what techniques we will use
5. Definition of confidence: what evidence is sufficient to begin delivery?
6. Delivery approach: MVP scope, release plan, instrumentation plan
7. Success metric: what outcome change will we observe if this worked?

---

## Anti-Patterns to Avoid
- Discovery team and delivery team are separate groups
- Discovery is a "requirements" phase run by PMs before engineers are involved
- Delivery is measured by features shipped, not outcomes achieved
- No instrumentation — teams cannot see how users actually use the product
- Roadmap is planned 12+ months ahead with no room for learning
