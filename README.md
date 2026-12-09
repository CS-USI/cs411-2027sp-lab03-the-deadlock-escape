# CS411 Spring 2027 · Lab 3: The Deadlock Escape

Read the included assignment handout. `Transfer` deliberately takes locks in caller order, so opposing transfers can deadlock. Preserve the public API and account balance invariant while implementing one consistent lock order.

```sh
go test -run '^TestTransfersSequential$' ./...
go test -run '^TestTransfers$' -count=50 -timeout=10s ./...
go test -race ./...
```

The stress test can time out before the repair. Keep the timeout option on exploratory runs. The included tests don't cover every case, so try a few of your own.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-lab03-the-deadlock-escape.git
cd cs411-2027sp-lab03-the-deadlock-escape
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

