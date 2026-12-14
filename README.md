# Life Control Plane

I wanted one place to see what was happening across my life instead of checking a ridiculous number of apps, spreadsheets and accounts.

This is the public frontend of that idea. It brings tasks, projects, content, career activity, finances, relocation, vehicles and other personal administration into one interface.

## Run it

```sh
npm ci
npm run dev
```

For a local network device, use `npm run dev -- --host 0.0.0.0`. The development port is 5188. The production app can be installed as a PWA over HTTPS.

## What's actually here

- A synthetic dashboard and local interaction state.
- A career/recruiter workflow with user-approved actions.
- Project, content, financial and administrative views.
- A browser-local passcode for the demo. It is not a server authentication system.

The private installation has its own connectors. This repo has no private connector credentials or personal corpus. It never sends recruiter messages on its own.

See [PRIVACY.md](PRIVACY.md) and run `npm run privacy:scan` before publishing changes. [Deployment and local setup reference](https://github.com/lukejones3/life-control-plane/blob/feea3a92/README.md).
