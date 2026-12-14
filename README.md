# Property signup with a captcha cutover plan

I build storefronts, so I tend to treat signup the same way I treat checkout: the public form has to stay quick for real people, and the server has to make the final call. This example moves a property-management signup endpoint from an incumbent turnstile/recaptcha setup onto Infrai with a single `INFRAI_API_KEY`, using plain REST from TypeScript and no SDK to install.

The route does one concrete job. It validates the signup body with Zod, verifies the captcha on the server, creates the manager account, starts a session, and returns the enabled property workflows for maintenance requests, tenant documents, and inspection reminders.

## Start with the route

```ts
const result = await processPropertySignup({
  propertyName: "Riverstone Flats",
  managerName: "Avery Cole",
  managerEmail: "avery@example.com",
  password: "winter-checkout-lane-2024",
  captchaWidgetRecordId: "widget-record-from-your-form",
  captchaToken: "demo-token-from-your-form",
  ip: "203.0.113.10",
  maintenanceRequestsEnabled: true,
  tenantDocumentsEnabled: true,
  inspectionRemindersEnabled: true
});
```

If the captcha verifies, the service returns `signup_accepted` and shows which modules were turned on for the property. If verification is rejected, the route returns `signup_blocked` with a 422-shaped result instead of treating that as a server fault.

## Run it locally

```bash
npm install
export INFRAI_API_KEY=your_key_here
export DEMO_MANAGER_EMAIL=chenhua@changba.com
export DEMO_CAPTCHA_WIDGET_RECORD_ID=widget-record-from-your-form
export DEMO_CAPTCHA_TOKEN=token-from-your-form
npm run demo
```

Expected demo input:

- propertyName: `Riverstone Flats`
- managerEmail: the value of `DEMO_MANAGER_EMAIL`
- modules: maintenance requests, tenant documents, inspection reminders

The demo prints a JSON result with `state: "signup_accepted"` after the account and session are created.

## Verify the decision

The focused test covers the business branch I care about during cutover: a rejected captcha must block signup before account creation.

Input: `captchaToken: "token-low-score"`
Expected result: `{"status":422,"body":{"state":"signup_blocked","reason":"captcha_rejected"}}`
Command:

```bash
npm test
```

## The one gotcha

Keep the idempotency key tied to the property and manager email. If someone double-submits the signup form, you want the retried user creation to describe the same tenant admin account, not a second one.

## What changes during migration

The old browser widget can stay in place while you switch the server endpoint behind it. In this sample, the route keeps the incumbent label in the request metadata so the cutover is visible in code and logs.

Suggested order:

1. Deploy the new signup route behind your existing property signup form.
2. Point the form's server submission at this route.
3. Watch accepted signups and blocked bot attempts.
4. Remove the old verification path after the new route is steady.

## Rollback path

If you need to back out, switch the form submission back to the previous server endpoint and re-enable the previous captcha secret. The response shape in this example stays small on purpose, so that swap is easy.

## Production notes: Property Signup Captcha Cutover

Above is the happy path. The production checklist: The details below apply to Property Signup Captcha Cutover.

**Account & key**

**Property Signup Captcha Cutover:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Property Signup Captcha Cutover: CAPTCHA**
- **Property Signup Captcha Cutover:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.
