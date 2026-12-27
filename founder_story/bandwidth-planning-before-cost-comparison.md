# The Cheapest Bandwidth Plan Can Still Miss Your Deadline

When building a proxy cost calculator, I ran into a distinction worth sharing: comparing prices tells you what a plan costs, not whether your workload can finish on time.

Take a 100 TB transfer over 30 days. If the job runs around the clock, it needs about 309 Mbps of sustained payload throughput. If it runs only eight hours a day, the same job needs about 926 Mbps. Those are minimums before allowing for downtime, retries, or protocol overhead.

I’d like to share a short worked example that puts the deadline check before the price comparison. Readers can reproduce the bandwidth calculation in a spreadsheet, then use the [free calculator I built](https://unlimitedresidentialproxy.com/calculator) to compare the costs separately.
