<h1 align="center">Jyothiranand S.</h1>
<p align="center"><strong>Full-stack software engineer</strong> · Pune, India</p>
<p align="center">I build TypeScript and PostgreSQL backends for workflows people use every day.</p>
<p align="center">
  <a href="https://www.jyothiranand.com/">Portfolio</a> ·
  <a href="https://www.jyothiranand.com/Jyothiranand-S-CV.pdf">Résumé</a> ·
  <a href="mailto:jyothiranands@gmail.com">Email</a>
</p>

## Featured projects

<table>
  <thead>
    <tr>
      <th align="left" width="50%"><a href="https://github.com/Spydero/PQERP">PQERP</a> · Inventory and order management</th>
      <th align="left" width="50%"><a href="https://github.com/Spydero/atrium-crm">Atrium CRM</a> · Real estate brokerage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/Spydero/PQERP/tree/main/screenshots#36-partial-sales-shipment">
          <img src="https://raw.githubusercontent.com/Spydero/PQERP/086e9213d4bf73e41bc9ff1339afb600cc307f2c/screenshots/36-partial-sales-shipment.png" width="400" alt="PQERP sales order showing three units shipped and two still reserved" />
        </a><br />
        Purchasing, stock, fulfilment, and finance in one workspace.<br />
        <a href="https://github.com/Spydero/PQERP/tree/main/screenshots">Product walkthrough</a>
      </td>
      <td valign="top">
        <a href="https://github.com/Spydero/atrium-crm/tree/main/design/screenshots#crm">
          <img src="https://raw.githubusercontent.com/Spydero/atrium-crm/9e8d69533e847b387855e42bf544a06c6b894ac6/design/screenshots/current/06-listings.jpg" width="400" alt="Atrium CRM property inventory with listing cards and search filters" />
        </a><br />
        Listings, buyer enquiries, viewings, and client shortlists for brokers.<br />
        <a href="https://github.com/Spydero/atrium-crm/tree/main/design/screenshots">Product walkthrough</a>
      </td>
    </tr>
  </tbody>
</table>

**Shared stack** · TypeScript, Node.js, Next.js, Express, Prisma, PostgreSQL

### Inside the projects

- **PQERP · One sales draft per source order.** Signed WooCommerce deliveries can be retried and missed orders recovered without duplicating drafts. Confirmed orders can reserve stock and ship in parts. Finance can trace FIFO and moving-average valuations to their source transactions. [Commerce integration tests](https://github.com/Spydero/PQERP/blob/main/tests/commerce.integration.ts) · [Local recovery rehearsal](https://github.com/Spydero/PQERP/blob/main/docs/m8-acceptance.md#timed-load-and-recovery)
- **Atrium CRM · One lead record with its history intact.** A transactional merge keeps the selected lead and moves source events, notes, activity, and viewings to it. Brokers can then share a shortlist or start a PIN-protected chat. [Lead merge tests](https://github.com/Spydero/atrium-crm/blob/main/api/tests/leads-bulk-merge.test.ts#L299) · [Client shortlist preview](https://github.com/Spydero/atrium-crm/blob/main/design/screenshots/current/10-client-shortlist.jpg)

## Experience

**Axium Studios LLP** · Full-stack software engineering intern · Mar–Sep 2026

- Built shipment operations and tracking features for a freight logistics SaaS with Next.js, Express, Prisma, and PostgreSQL.
- Worked on React and Next.js interfaces and NestJS services for a healthcare SaaS, including LLM integrations.

Open to full-time backend and full-stack roles.
