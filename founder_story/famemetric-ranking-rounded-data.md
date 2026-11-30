# What happens to a leaderboard when the source rounds the counts?

When we built FameMetric’s side-by-side follower rankings, we compared two measurements for the same 3,036 public profiles on Instagram and X after excluding one obsolete Instagram handle. The Instagram counts produced 602 distinct ranks. The X counts produced 3,035. Both rankings used the same profiles. The rounding flag appeared on 3,014 Instagram counts and zero X counts. Assigning each sorted row a unique number would make the tables look equally precise while hiding a difference in the inputs.

## Decide what a tie means before sorting

We give each profile a rank equal to one plus the number of profiles with a strictly larger observed count. For 120, 100, 100 and 90, that gives ranks 1, 2, 2 and 4. Both rows at 100 stay at rank 2. The row at 90 is fourth because three profiles have higher observed counts.

SQL’s `RANK() OVER (ORDER BY followers DESC)` implements the same rule for a table with one row per profile. Keep any alphabetical or ID sort in the outer query, where it can make the display deterministic without affecting the rank. The distinction matters when the output is filtered to a cutoff. A top ten defined as rank 10 or better can contain more than ten rows, so the export should make that boundary rule clear.

## Keep the original evidence alongside the result

The comparison starts with profiles that have a dated observed count on both platforms. Each row carries the source account links, UTC observation times and rounding flags alongside the two ranks. In the published example, Instagram observations span November 16–28, 2026, and X observations span November 16–20. The resulting ranks describe the measured cohort and its observation windows. Reproducing the calculation requires those observations and the same set of profiles.

Two quick checks are valuable before publishing. Recalculate ranks from counts and verify that every tied observation receives the same rank. Then group by platform and count distinct ranks and flagged measurements. The first catches an accidental tie-breaker. The second makes differences in how the platforms expose their data visible to readers.

The [worked comparison](https://famemetric.com/en/research/social-profile-coverage/ig-x?via=fm-data-engineering-weekly#paired-rank-gaps) and [CSV](https://famemetric.com/data/paired-social-profile-ranks/ig-x.csv) are public. To reproduce the checks, recalculate both ranks from the follower columns. If you are using the original 3,037-row snapshot, exclude the profile with creator ID `wd-Q127471` before ranking. Its older Instagram handle was replaced by the one listed on Ashley French's own site. The live export can change as measurements are updated. [Current account source](https://byashleyfrench.com/pages/contact)
