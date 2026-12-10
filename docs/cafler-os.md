# Cafler OS for Claude

Cafler OS is the management system for car workshops. The Cafler OS connector lets Claude read and run your workshop in plain language: clients, vehicles, appointments, work orders, budgets, stock, purchasing, invoices and staff.

It is available as:

- **A connector** for Claude on the web, desktop and mobile apps.
- **A plugin** for Claude Code and Cowork. It adds the same connector and a short guide that tells Claude how to use the tools.

Both use the same server, `https://os.api.cafler.com/mcp`, and the same tools.

## Requirements

- An active Cafler OS account. It is a business product: accounts are created for workshops and their staff, not for individual consumers.
- A Claude plan that supports connectors or plugins.

## Connect

1. Add **Cafler OS** from the Claude directory. In Claude Code you can also run:
   ```
   /plugin marketplace add cafler/claude-plugins
   /plugin install cafler-os@cafler
   ```
2. When Claude asks, sign in with your Cafler OS account.
3. Pick the workshop you want Claude to work on and press **Allow**.

Claude then works only on that workshop. To use another workshop, connect again and pick it.

## Permissions and approvals

- **Same permissions as in Cafler OS.** Claude only sees the tools your role, your plan and your country allow. A user who cannot issue invoices in Cafler OS cannot issue them through Claude either.
- **Claude asks before every change.** Tools that only read data run directly. Any tool that creates, changes, sends or deletes something is marked as a write tool, and Claude asks you to approve it before it runs.
- **Some actions are destructive.** Cancelling an appointment, creating, changing or sending a budget, creating a purchase order, receiving an order and changing prices are marked as destructive, so Claude warns you more clearly before running them.
- **Nothing is approved by Claude on its own.** Claude has no tool to approve its own requests.

## What you can do

| Area | Examples |
|------|----------|
| Clients | Search clients, view details, contacts and documents; create or update a client; add notes, tasks and contacts; log a call or message |
| Vehicles | Find a vehicle by number plate; see its service history; create or update a vehicle; upload documents |
| Appointments and schedule | See appointments and free slots; book, move or cancel an appointment; view and change opening hours and holidays |
| Work orders | Open, update and close work orders; change their status; add photos; get the work order report; tell the client the car is ready |
| Budgets | Prepare, update, send, approve or reject budgets; get the budget PDF |
| Stock | Check stock and stock movements; add, adjust or transfer stock between stores |
| Purchasing | Browse the parts marketplace and supplier offers; use the cart; place, receive and return orders; report an incident on an order |
| Invoicing | Create an invoice from a work order, send invoices, see the billing dashboard and the status of the ERP sync; register and scan supplier invoices |
| Staff | Employees, job positions, absences, clock-in and clock-out, team presence |
| Workshop | Dashboard summary, reports, alerts, warranties, fleet contracts, branding |

## Purchases, wallet and billing

- **Purchases stay inside Cafler OS.** The purchasing tools (`add_to_cart`, `update_cart_line`, `create_order`, `create_marketplace_order` and related) place parts orders for your workshop with suppliers that are already set up in your Cafler OS account. Claude does not pay anyone directly. It creates the same order your staff would create in Cafler OS, after you approve it.
- **The wallet is a balance inside Cafler OS.** `get_wallet_balance` shows the workshop's balance in Cafler OS. It is not a bank account or a payment method: no tool moves money to or from a bank, card or third party, and no tool lets Claude send money.
- **Billing is always business to business.** Orders are invoiced to the workshop, the business that holds the Cafler OS account, under its existing commercial agreement. No consumer is ever charged through this connector.
- **Every order needs your approval.** Creating a purchase order or a marketplace order is marked as destructive and always needs your approval.

## Data and privacy

- Claude works with the data of the workshop you picked when you signed in, and only within your permissions.
- Data stays in Cafler OS. The connector reads and writes it through the Cafler OS API. Our logs record which tool was used and the user and workshop ids, not the content of your data.
- Privacy policy: https://cafler.ai/es/politica-de-privacidad

## Disconnect

Remove the Cafler OS connector, or uninstall the plugin, in Claude. To revoke every session linked to your account, contact support.

## Support

eserra@cafler.com
