# Life Control Plane

**What can I finish before lunch?**

I wanted to see tasks and deadlines across several projects without bouncing between apps. I built one dashboard to decide what to tackle next.

**[Plan a work session](https://luke-jones.ljjones31.chatgpt.site/control/)** · [View the demo code](demo/index.html)

Set a time budget, check something off and see which tasks now fit.

With 45 minutes, the first two tasks fit. Mark the edit complete and the planner can fit the proposal and schedule update too. It reads the list in order and skips anything that would take too long.

## What’s here

The demo works with a temporary checklist. The public app also has project, career and planning views.

To run the example offline, download [demo/index.html](demo/index.html) and open it in a browser. Reset starts over.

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

[Luke Jones](https://github.com/lukejones3) · [All demos](https://luke-jones.ljjones31.chatgpt.site/)
