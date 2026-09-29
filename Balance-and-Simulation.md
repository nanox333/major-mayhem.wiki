## The balance check
`npm run check` plays **9,000 seeded simulated runs** and fails if the balance drifts out of range. CI runs it on every change, so a rating tweak that makes one strategy dominant gets caught before deploy.

## Seeding
Runs are seeded, so the same seed always produces the same cases and results. That is what makes the daily the same for everyone, and what lets draft duels replay the same cases.

## Changing ratings
1. Edit the values in `data/`.
2. Run `npm run check` locally.
3. Open a PR explaining the change. Include the check's output if the numbers moved.

Full detail: [How it works](https://github.com/nanox333/major-mayhem/blob/main/docs/HOW-IT-WORKS.md).
