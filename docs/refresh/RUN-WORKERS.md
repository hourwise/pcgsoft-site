# Running PCG-R1 (Rodney) and PCG-N1 (Nellie)

These run on phil-AI-Towers, following `~/Projects/ai-towers/HANDBOOK.md`. Both are report-only,
so they need no secrets, no pushes and no deploys. Stagger the starts, and don't start them
between 23:45 and 01:00 UTC.

```bash
cd ~/Projects
git clone -q https://github.com/hourwise/pcgsoft-site.git pcgsoft-worker
git clone -q https://github.com/hourwise/pcgsoft-site.git pcgsoft-nellie
git -C pcgsoft-worker fetch -q origin ccr-ef8dd4e9-wswhtv   # the packets live on the refresh branch
B=FETCH_HEAD:docs/refresh/packets
for T in PCG-R1 PCG-N1; do
  mkdir -p ai-towers/tasks/$T
  git -C pcgsoft-worker show $B/AGENTS.md    > ai-towers/tasks/$T/AGENTS.md
  git -C pcgsoft-worker show $B/$T/PACKET.md > ai-towers/tasks/$T/PACKET.md
done

ai-towers/bin/rodney-run.sh ai-towers/tasks/PCG-R1 ~/Projects/pcgsoft-worker > ai-towers/tasks/PCG-R1/run.log 2>&1 &
sleep 120
ai-towers/bin/nellie-run.sh ai-towers/tasks/PCG-N1 ~/Projects/pcgsoft-nellie > ai-towers/tasks/PCG-N1/run.log 2>&1 &
```

Both clones stay on a clean `main`; the packets are read with `git show` and never checked out.
The receipts land in `~/Projects/pcgsoft-worker/.task/` and `~/Projects/pcgsoft-nellie/.task/`.
