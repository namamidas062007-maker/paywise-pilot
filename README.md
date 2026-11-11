# Paywise Pilot

Build a complete, functional, full-stack fintech web application called:

PayPilot AI — Your Money. Your Decisions. Smarter Payments.

IMPORTANT:

This is a hackathon submission for the PayPal AI Hackathon.

The application MUST meaningfully integrate:

1. PayPal Developer Platform Sandbox using Orders API v2.

2. Google Gemini API for genuine AI-powered financial analysis.

Do not create just a UI mockup. Build working functionality, backend logic, database integration and real sandbox payment processing.

==================================================

1. PRODUCT PURPOSE

==================================================

PayPilot AI is an AI-powered financial planning and payment assistant for students, freelancers and small business owners.

It helps users:

- Understand their available balance.

- Plan their expenses.

- Create personalised budgets.

- Analyse payment affordability.

- Identify unusual transaction patterns.

- Prepare payments through PayPal.

- Review transaction history and financial insights.

The central feature is an AI-to-PayPal payment workflow.

The AI analyses a user's budget, recommends a payment and explains its reasoning. The user must explicitly approve the payment before PayPal Checkout is opened.

The AI must NEVER independently execute a payment.

==================================================

2. DESIGN SYSTEM

==================================================

Create a premium, modern fintech dashboard.

Visual direction:

- Dark navy background (#0B1020).

- Slightly lighter card backgrounds (#131C2E).

- Emerald green (#19C37D) primary accent.

- Cyan (#36C5F0) secondary accent.

- White headings.

- Muted grey secondary text.

- Subtle gradients.

- Glass-like card surfaces.

- Rounded 16px corners.

- Soft shadows.

- Smooth micro-animations.

- Professional typography.

- Excellent spacing and alignment.

The product should look like a polished real fintech SaaS platform.

Make the application responsive for desktop, tablet and mobile.

Avoid excessive gradients, excessive glow and clutter.

==================================================

3. APPLICATION NAVIGATION

==================================================

Create a collapsible sidebar containing:

1. Overview

2. AI Copilot

3. Smart Budget

4. Payments

5. Transactions

6. Insights

7. Settings

Top navigation:

- PayPilot AI logo.

- Search.

- Notifications.

- Demo user profile.

- Sandbox environment indicator.

==================================================

4. OVERVIEW DASHBOARD

==================================================

Display:

- Available demo balance.

- Total monthly income.

- Total monthly expenses.

- Savings target.

- Upcoming planned payments.

- Recent transactions.

- Monthly spending chart.

- Expense category chart.

- AI-generated financial insights.

Use clearly labelled sample data for first-time demo users.

Show a prominent "Ask PayPilot AI" action.

Include a visible Sandbox TEST MODE indicator.

==================================================

5. AI FINANCIAL COPILOT

==================================================

Integrate Google Gemini through a secure server-side function.

Never expose the Gemini API key in frontend code.

Create a conversational assistant that understands requests such as:

"I have $500 and need to pay $120 for my course. Can I afford it?"

"Help me save $100 this month."

"Where am I spending too much?"

"Create a budget for my monthly income."

"Can I afford another $80 purchase?"

The AI must use the actual financial information provided by the user.

It should:

- Calculate available balance.

- Categorise expenses.

- Generate a proposed budget.

- Identify potential overspending.

- Explain its recommendations.

- Suggest affordable payment amounts.

Return structured JSON for calculations and recommendations.

Do not allow the model to invent transaction records or balances.

Perform financial arithmetic using deterministic backend calculations, not only AI-generated text.

If there is insufficient financial information, ask the user for it.

==================================================

6. SMART BUDGET PLANNER

==================================================

Build an interactive budget planner.

Allow users to enter:

- Monthly income.

- Rent.

- Food.

- Education.

- Transport.

- Entertainment.

- Savings goal.

- Other expenses.

Calculate:

- Total expenses.

- Remaining balance.

- Savings percentage.

- Budget utilisation.

Allow the AI to generate a suggested allocation.

Show the difference between the original budget and AI suggestion.

Allow the user to accept or edit recommendations.

==================================================

7. PAYPAL SANDBOX INTEGRATION

==================================================

THIS IS A CRITICAL REQUIREMENT.

Implement an actual PayPal Sandbox Checkout using the PayPal JavaScript SDK and Orders API v2.

Use the Sandbox environment.

Create secure backend functions:

A. create-paypal-order

B. capture-paypal-order

Store these server-side environment secrets:

PAYPAL_CLIENT_ID

PAYPAL_CLIENT_SECRET

PAYPAL_ENV=sandbox

The PayPal client ID may be used by the PayPal JavaScript SDK in the browser. The client secret must NEVER be exposed in frontend code.

Backend payment workflow:

1. Receive a user-approved payment request.

2. Validate the requested amount and currency on the server.

3. Check that the amount is within the user's available demo budget.

4. Obtain a PayPal OAuth 2.0 access token using the Sandbox API.

5. Create an order through:

   POST https://api-m.sandbox.paypal.com/v2/checkout/orders

6. Use intent CAPTURE.

7. Return the PayPal order ID.

8. Display the actual PayPal JavaScript SDK checkout buttons.

9. Let the user approve the order using a Sandbox Personal account.

10. Send the approved order ID to the backend capture function.

11. Capture the order through:

    POST https://api-m.sandbox.paypal.com/v2/checkout/orders/{id}/capture

12. Verify the returned capture status, amount and currency.

13. Only after successful verification mark the payment as completed.

14. Store the transaction in Supabase.

15. Refresh the dashboard and transaction history.

Use a unique request identifier where appropriate to prevent duplicate order creation.

Validate that the order belongs to the expected application and amount before capture.

Handle:

- User cancellation.

- Payment rejection.

- Network errors.

- Duplicate capture attempts.

- Pending payments.

- Failed payments.

Never mark an order as paid merely because the browser reports that the user clicked Approve.

Never simulate a successful PayPal payment.

If PayPal credentials are missing, display a clear configuration error instead of pretending a payment succeeded.

Show a prominent SANDBOX TEST MODE label.

Use USD for the initial demonstration.

==================================================

8. PAYMENT CENTRE

==================================================

Build a professional payment page.

Features:

- Payment title.

- Recipient or merchant name.

- Amount.

- Currency.

- AI affordability explanation.

- Budget impact preview.

- PayPal Checkout button.

Before checkout, show a confirmation screen:

"You are about to pay $120.00 using PayPal Sandbox. Your estimated remaining balance will be $380.00."

The user must click Confirm & Continue before opening PayPal Checkout.

After a verified successful payment:

- Show a success message.

- Display the PayPal transaction/capture reference.

- Update the transaction list.

- Update the demo balance.

- Update spending analytics.

==================================================

9. TRANSACTION MANAGEMENT

==================================================

Create a transaction history page.

Columns:

- Transaction ID.

- Merchant.

- Category.

- Date.

- Amount.

- Payment method.

- Status.

Statuses:

- Completed.

- Pending.

- Failed.

- Cancelled.

Clearly distinguish seeded sample transactions from actual PayPal Sandbox transactions.

Allow filtering by date, amount, category and status.

==================================================

10. AI FINANCIAL INSIGHTS

==================================================

Create an insights page containing:

- Monthly spending trends.

- Expense category breakdown.

- Savings progress.

- Budget overspending warnings.

- Unusual transaction pattern alerts.

Use charts and meaningful explanations.

Risk detection must be labelled as AI-generated alerts, not confirmed fraud detection.

==================================================

11. DATABASE AND BACKEND

==================================================

Use Supabase for database and backend functions.

Create appropriate tables:

profiles

- id

- display_name

- created_at

financial_profiles

- id

- user_id

- monthly_income

- savings_goal

- currency

budgets

- id

- user_id

- category

- planned_amount

- actual_amount

- month

transactions

- id

- user_id

- merchant

- category

- amount

- currency

- status

- payment_provider

- paypal_order_id

- paypal_capture_id

- created_at

ai_insights

- id

- user_id

- insight_type

- title

- description

- created_at

Use Supabase authentication where practical.

Enable Row Level Security and ensure users can only access their own records.

Use secure server-side functions for Gemini and PayPal requests.

Never expose:

- PayPal client secret.

- Gemini API key.

- Supabase service role key.

Do not store card numbers, PayPal passwords or sensitive payment credentials.

==================================================

12. SAMPLE DEMO DATA

==================================================

Provide a first-time demo profile.

Use these clearly labelled illustrative values:

Monthly income: $2,000

Rent: $650

Food: $250

Transport: $100

Education: $200

Entertainment: $100

Savings target: $300

Available amount before additional spending: $400.

Create realistic sample transaction history, but clearly label it as demo data.

Provide a reset demo data option.

==================================================

13. SECURITY AND RELIABILITY

==================================================

- Validate all inputs.

- Validate payment amounts on the server.

- Do not trust AI-generated payment instructions.

- Require explicit user confirmation.

- Verify PayPal capture responses server-side.

- Handle duplicate requests safely.

- Do not expose API keys.

- Implement appropriate RLS policies.

- Display honest errors.

- Never fabricate successful transactions.

- Do not describe simulated AI or sample data as live financial data.

==================================================

14. FINAL ACCEPTANCE CRITERIA

==================================================

The project is not complete until:

1. The dashboard loads.

2. The budget planner calculates correctly.

3. Gemini responds to actual user questions.

4. AI recommendations use the entered financial data.

5. PayPal Sandbox can create an actual order.

6. The Sandbox buyer can approve the order.

7. The backend can capture the approved order.

8. The transaction is verified before it is marked completed.

9. The transaction appears in the dashboard.

10. The application handles cancellation and failure.

11. The application works on mobile and desktop.

Build this as a real, working hackathon product.

Do not leave placeholder buttons for core features.

Do not claim that integrations are complete until they have been tested.

First build the complete application structure, database and screens. Then implement and test Gemini and PayPal integration in separate stages.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://paywise-pilot.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/8392876f-511b-58cc-a061-13f54156fc5b).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
