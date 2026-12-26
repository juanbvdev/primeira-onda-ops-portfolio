# Primeira Onda OPS

**English** · [Português](README.pt-BR.md) · **Production · v1.0.0 · December 26, 2026**

A mobile-first web app I built for a surf school in southern Brazil. It connects the people booking lessons, the instructors teaching them and the team keeping track of credits and money.

![The same 8:30 lesson on the instructor dashboard, management dashboard and family portal](assets/cover.png)

*Screens from the v1.0 interface in Brazilian Portuguese. I used a local test environment with fictional people, schedules and amounts. The source code and live systems are private.*

## One lesson, three views

A family can book two places using one package. The instructor needs a headcount, the parent needs to know whose credits are reserved, and the school needs to know what it owes the instructor. When those answers live in separate messages and records, a change of plan is easy to miss.

I designed OPS around the lesson that connects those decisions. **At 8:30, four students and two instructors share one class.** Here’s what each person can do.

| Who | What they see and do |
|---|---|
| [School staff](assets/screenshots/gestao.png) | Review requests, assign instructors, spot lessons awaiting completion and record attendance. |
| [Instructor](assets/screenshots/minha-area.png) | See the next class, the day’s assignments and their own outstanding earnings. |
| [Parent or student](assets/screenshots/portal.png) | Switch between linked profiles, request a time, respond to a counteroffer and check lesson history. |

### Booking for a child

Marina and her daughter Lia have a lesson together. For the next one, Marina wants to book **only Lia**. The form starts with nobody selected. Marina picks Lia and reviews how the lesson will be covered before submitting a request for staff approval.

<p align="center">
  <a href="assets/screenshots/portal-family.png"><img src="assets/screenshots/portal-family.png" width="44%" alt="Only Lia selected in the family booking form"></a>
  <a href="assets/screenshots/portal-history.png"><img src="assets/screenshots/portal-history.png" width="44%" alt="Marina’s history with three completed lessons"></a>
</p>

The family’s 12-lesson package has **7 credits available, 2 reserved and 3 used**. Reserving a place and consuming a credit are separate steps. That distinction matters when someone cancels.

### From the beach to the front desk

Staff can check upcoming classes on a phone or compare groups side by side on a larger screen. A suggested student-to-instructor ratio flags classes for review without blocking a valid booking.

![Desktop schedule with four groups, assigned instructors and confirmation status](assets/screenshots/desktop.png)

[Mobile schedule](assets/screenshots/agenda.png) · [Student lookup](assets/screenshots/alunos.png) · [Packages and single lessons](assets/screenshots/pacotes.png)

### Money and board storage

The finance view separates sales, receipts, instructor earnings and payouts. Board storage adds another distinction. **Ten boards at R$50 each** project R$500 a month if occupancy holds. Three prepaid January fees leave **R$350 to collect in January**. The prepayments still count toward January revenue.

<p align="center">
  <a href="assets/screenshots/financeiro.png"><img src="assets/screenshots/financeiro.png" width="44%" alt="December sales, receipts, instructor earnings and current balances"></a>
  <a href="assets/screenshots/guardaria.png"><img src="assets/screenshots/guardaria.png" width="44%" alt="Ten stored boards, monthly projection and outstanding fees by month"></a>
</p>

An instructor can look up a board and enlarge its photo without seeing the customer’s contact details, payment history or balance. The backend returns a limited read-only view.

## Engineering decisions

**What if someone closes the wrong lesson?** Completion can consume credits, create a charge and record instructor earnings. I made reversal a single transaction. It checks which effects belong to that completion cycle and preserves independent payments. An incorrectly recorded receipt from the cycle can be corrected without inventing a cash refund. If later changes prevent a safe reversal, staff get a reason instead of a partial correction.

**What if a request expires while the screen is open?** The UI updates at the deadline. The server checks the effective deadline again on a decision, even if the scheduled job hasn’t run yet. A reschedule uses the proposed start time. A cancellation stays actionable until the original lesson ends, provided the lesson is still eligible.

<details>
<summary><strong>Stack, permissions and reliability</strong></summary>

- **Client** · React, TypeScript, Vite and Tailwind CSS. An installable PWA with light and dark themes, mobile navigation and contextual Web Push links.
- **Backend** · Supabase Auth, PostgreSQL, row-level security, database functions, private Storage and Edge Functions. Role checks apply to data access as well as navigation.
- **Consistency** · Version checks, transactional locks and idempotent writes protect against concurrent edits and repeat submissions. Scheduled processing and a notification outbox keep delivery separate from operational decisions.
- **Delivery** · Separate demonstration and production environments, reproducible builds, file hashes, post-release checks and an identified rollback target.

</details>

<details>
<summary><strong>How I verified the stable release</strong></summary>

The release candidate passed **187 automated tests across 16 files** in the selected regression suite. I combined Vitest and Testing Library checks with isolated SQL scenarios and browser automation. Tests covered family access, package sales, booking requests, role restrictions and PWA updates. School management also reviewed the product on a physical device.

I checked recovery separately. An encrypted off-site backup was downloaded and restored in isolation. The rehearsal passed **17 checks**. Recovery of real board photos remains a follow-up.

</details>

## My role

I worked across product discovery, mobile interaction design, full-stack implementation, database integrity, testing and production releases. The school’s feedback shaped details such as explicit participant selection and the ability to undo a lesson safely.

[Juan Vieira](https://github.com/juanbvdev) · Software Developer
