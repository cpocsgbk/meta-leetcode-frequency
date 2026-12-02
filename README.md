# Meta Tagged LeetCode Questions: The Current Top 50 by Frequency, a Prep Plan for 2 Problems in 40 Minutes, and Whether Premium Is Worth Buying

Meta asks **two coding questions per round and gives you about 40 minutes for both**, and candidates consistently report those questions come from the top of Meta's tagged list on LeetCode. So a search for "meta tagged leetcode questions" is really asking three things: where do I get the frequency-sorted list, how do I possibly finish two problems in 40 minutes, and is LeetCode Premium the only way in. This article covers all three, plus the trap almost nobody warns you about: Meta loves asking variants of the tagged questions, not the originals.

> **Short version.** If your loop is a few weeks out and your fundamentals are solid, one month of LeetCode Premium at $35 (late-2026 pricing) to grab the live frequency list is the highest-ROI spend. If you keep failing mediums or stall on follow-ups, fix pattern recognition first. AlgoMonster's free plan lets you judge the course before paying, and Pro adds company question banks on top of its pattern training. 👉 [Check AlgoMonster's current plans and free tier](https://algo.monster/subscribe?fpr=li69)

## How Meta's coding rounds actually work

The pattern shows up over and over in candidate reports: every coding round is two LeetCode problems, about 40 minutes total, meaning roughly 20 minutes per problem including explanation, edge cases, and whatever follow-up the interviewer throws at you. On paper that sounds brutal. Two unseen mediums in 40 minutes while narrating your thinking?

The reports also contain the answer to why this is survivable: the questions are largely drawn from the most frequent Meta tagged problems on LeetCode. The pool is small and, as we'll see below, its head barely changes year to year. The real skill being tested under that clock is recall plus clean implementation, not raw novel problem-solving. That reframes your entire prep.

## The top 50 Meta tagged questions (30-day frequency, June 2025)

A user with LeetCode Premium posted this list on r/leetcode in June 2025, sorted by how often each question appeared in Meta interviews over the previous 30 days. It's community data, not anything official from Meta or LeetCode, and acceptance rates are LeetCode's at posting time. Treat the ordering as directional, but the top of it has held up well historically.

| # | Problem | Difficulty | Acceptance |  |
| --- | --- | --- | --- | --- |
| 1 | 1249 | Minimum Remove to Make Valid Parentheses | Med | 70.7% |
| 2 | 408 | Valid Word Abbreviation | Easy | 36.9% |
| 3 | 314 | Binary Tree Vertical Order Traversal | Med | 57.1% |
| 4 | 680 | Valid Palindrome II | Easy | 43.0% |
| 5 | 215 | Kth Largest Element in an Array | Med | 68.0% |
| 6 | 227 | Basic Calculator II | Med | 45.8% |
| 7 | 199 | Binary Tree Right Side View | Med | 67.0% |
| 8 | 1650 | Lowest Common Ancestor of a Binary Tree III | Med | 82.5% |
| 9 | 162 | Find Peak Element | Med | 46.5% |
| 10 | 236 | Lowest Common Ancestor of a Binary Tree | Med | 66.7% |
| 11 | 528 | Random Pick with Weight | Med | 48.3% |
| 12 | 339 | Nested List Weight Sum | Med | 85.5% |
| 13 | 543 | Diameter of Binary Tree | Easy | 63.6% |
| 14 | 129 | Sum Root to Leaf Numbers | Med | 68.5% |
| 15 | 1762 | Buildings With an Ocean View | Med | 80.8% |
| 16 | 1 | Two Sum | Easy | 55.8% |
| 17 | 71 | Simplify Path | Med | 47.8% |
| 18 | 347 | Top K Frequent Elements | Med | 64.5% |
| 19 | 56 | Merge Intervals | Med | 49.4% |
| 20 | 121 | Best Time to Buy and Sell Stock | Easy | 55.2% |
| 21 | 125 | Valid Palindrome | Easy | 50.9% |
| 22 | 560 | Subarray Sum Equals K | Med | 45.5% |
| 23 | 791 | Custom Sort String | Med | 72.0% |
| 24 | 938 | Range Sum of BST | Easy | 87.5% |
| 25 | 973 | K Closest Points to Origin | Med | 67.9% |
| 26 | 20 | Valid Parentheses | Easy | 42.3% |
| 27 | 23 | Merge k Sorted Lists | Hard | 56.7% |
| 28 | 133 | Clone Graph | Med | 62.4% |
| 29 | 138 | Copy List with Random Pointer | Med | 60.5% |
| 30 | 1091 | Shortest Path in Binary Matrix | Med | 49.8% |
| 31 | 31 | Next Permutation | Med | 43.0% |
| 32 | 50 | Pow(x, n) | Med | 37.0% |
| 33 | 1570 | Dot Product of Two Sparse Vectors | Med | 89.9% |
| 34 | 3545 | Minimum Deletions for At Most K Distinct Characters | Easy | 72.4% |
| 35 | 76 | Minimum Window Substring | Hard | 45.3% |
| 36 | 88 | Merge Sorted Array | Easy | 52.9% |
| 37 | 721 | Accounts Merge | Med | 59.6% |
| 38 | 977 | Squares of a Sorted Array | Easy | 73.2% |
| 39 | 1004 | Max Consecutive Ones III | Med | 65.9% |
| 40 | 1539 | Kth Missing Positive Number | Easy | 62.3% |
| 41 | 14 | Longest Common Prefix | Easy | 45.5% |
| 42 | 34 | Find First and Last Position of Element in Sorted Array | Med | 46.8% |
| 43 | 146 | LRU Cache | Med | 45.2% |
| 44 | 498 | Diagonal Traverse | Med | 63.2% |
| 45 | 827 | Making A Large Island | Hard | 54.9% |
| 46 | 19 | Remove Nth Node From End of List | Med | 48.9% |
| 47 | 173 | Binary Search Tree Iterator | Med | 74.8% |
| 48 | 346 | Moving Average from Data Stream | Easy | 79.9% |
| 49 | 480 | Sliding Window Median | Hard | 38.7% |
| 50 | 647 | Palindromic Substrings | Med | 71.7% |

Beyond rank 50, the same June 2025 list included 921, 958, 163, 249, 415, 489, 636, 708, 863, 987, plus 1857 Largest Color Value in a Directed Graph, 2566, 2929, and older staples like 2 Add Two Numbers, 15 3Sum, 53 Maximum Subarray, 78 Subsets, 295 Find Median from Data Stream, 301 Remove Invalid Parentheses, 394 Decode String, and 503 Next Greater Element II.

One warning hidden in this table: the acceptance rates. "Easy" problems like 408 Valid Word Abbreviation (36.9%) are harder than their label suggests, and a problem like 65 Valid Number sits at 21.6% acceptance for a reason. Low acceptance on a tagged question usually means a messy implementation, which is exactly what gets exposed when you have 20 minutes.

## The head of the list barely moves

Compare this June 2025 list against an equivalent frequency-sorted list posted in November 2023 and the headline finding is stability. Of the 2025 top 15, at least a dozen problems (1249, 408, 314, 680, 215, 227, 199, 1650, 162, 236, 528, 339, plus 1762 and 1570) were also in the 2023 top 15. The practical implication for your prep is straightforward: **the top 50 is the highest-density set of problems you can drill, and it stays high-density for years.**

What does churn is the tail. The 2025 list picked up genuinely new questions (3545, 2566, 2929, 1857) and some resurfacers (Two Sum, 3Sum, Valid Parentheses, Find Median from Data Stream, Remove Invalid Parentheses). Users have also reported that the tag itself was renamed from facebook to meta and that the problem list changed noticeably afterward, with people who had finished around 120 tagged problems finding new Easy questions appear. Don't build a three-month plan around rank 60 to 100.

## A prep plan that makes 2-in-40 feasible

The strategy thread on LeetCode Discuss that laid out the 2-problems-40-minutes format also laid out the prep, in two steps:

1. **Build the base first.** Work through a patterns-based list like NeetCode 150 (free on NeetCode's site; Pro runs about $95/year if you want videos), repeating it more than once. The goal is recognizing the pattern before you write a line, so a "new" problem resolves into something you've solved a version of.
2. **Then drill the tagged list, repeatedly.** The thread's phrasing is worth taking literally: repeat each problem "as many times as possible" until muscle memory spits out the code. With a small, stable question pool, that's exactly the right investment.

On the 40-minute anxiety: it's real if you genuinely face two cold problems. It's mostly not real if you've drilled the head of this list. A candidate who has solved 1249, 680, and 227 five times each doesn't experience those as unseen problems; they experience them as recall exercises with an interviewer watching. So when you practice, simulate the real format: one problem, 20 minutes, timer running, explaining out loud while you code. If you can't narrate and type at the same time in practice, you won't magically do it in the round.

## The variant trap: knowing LC 1091 isn't enough

Here's the increment most "Meta top questions" posts skip. Take 1091 Shortest Path in Binary Matrix, a top-20 Meta tagged problem. A detailed breakdown on LeetCode Discuss notes that while the original does get asked, **its variants are more likely to be asked**, and the two main ones pull in opposite directions:

- **Variant 1: return the actual shortest path itself**, i.e., the sequence of {row, col} coordinates. This calls for BFS.
- **Variant 2: return a single valid path.** This calls for DFS.

Pick the wrong traversal and you can expect the interviewer to ask "So… why not BFS?" with five minutes left in your round. The same post mentions a third wrinkle: variant 1 has a more space-efficient solution that maintains a cell-to-cell map instead of tracking full paths.

This is the strongest argument against treating the tagged list as a set of 50 exact statements to memorize. Meta is testing whether you can adapt a known problem to a twist under pressure, which is a pattern-recognition skill. Drilling templates and the reasoning behind BFS-vs-DFS decisions transfers; memorizing one solution per problem number does not.

## Where to actually get the list, and what each option costs

**LeetCode Premium** is the canonical source. As of late 2026 it runs **$35/month (list $39) or $159/year (list $299)**, and it's non-refundable under its terms. It unlocks company-tagged lists sortable by frequency, premium-only problems, the full official editorials, timed interview simulations, an in-browser debugger, and faster judging. The frequency sort is exactly what produced the table above.

My honest take on the billing: **buy monthly.** The company frequency list only matters in the final weeks before your loop, and at the late-2026 sale prices you'd need five separate paid months before the annual plan saves you even a dollar. Two caveats from user reports worth knowing before you pay: coverage thins out badly for smaller companies, some company tags are inaccurate or stale, and at least one candidate reported their loop questions didn't match the tagged list at all. Meta's tag is among the most active, so your odds are better here than elsewhere, but nothing is guaranteed.

**Free routes** exist. A community-maintained GitHub repo collects company-wise questions, and frequency-sorted lists get reposted on r/leetcode regularly (that's where both the 2023 and 2025 lists above came from). The tradeoff is staleness: you get the head of the list, which is the part that matters most, but no live 30-day sort and no progress tracking.

**AlgoMonster** solves the other half of the problem. Its whole premise is that interviews test maybe a few dozen reusable patterns, and its Pro content reflects that: a Foundation course for data structures, roughly 48 reusable templates, a flowchart that maps any new problem to its pattern, 300 curated problems built to teach those patterns, and speedrun drills to verify a pattern stuck. Pro also includes Company Question Banks, AI coding interview practice, Low-Level Design, and an AI teaching assistant for when you're stuck at 11pm with nobody to ask. Their pricing page markets the cost as "less than an hour of salary," and both Pro (subscription) and a Lifetime (one-time) option exist alongside a free plan. I'm not quoting a dollar figure here because their promo pricing shifts; the live number is at checkout.

Full plan breakdown from their pricing pages:

| Plan | What you get | Billing | Price | Link |
| --- | --- | --- | --- | --- |
| Free | A limited sample of the core content, enough to judge the teaching style | Free | $0 | — |
| Pro | Foundation course, ~48 templates, flowchart, 300 curated problems, speedrun drills, company question banks, AI coding interviews, low-level design, AI teaching assistant, Discord | Subscription | Live price at checkout | [Open AlgoMonster's Pro pricing page](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same Pro content, paid once, with free content updates | One-time payment | Live price at checkout | [See what Lifetime includes and the current offer](https://algo.monster/special-offer?fpr=li69) |

Who AlgoMonster fits: people who can solve problems they've seen but freeze when the twist arrives, and people early in their career who will be interviewing again and again. Who it doesn't replace: nobody should buy a patterns course *instead of* the tagged list two weeks before a Meta loop. They're different tools for different halves of the same test.

## FAQ

**Is doing the top 50 enough?** This exact question gets asked on Reddit constantly. The defensible answer: the top 50 is the highest-ROI set because the head is stable, but "enough" depends on luck and variants. A better rule is the top 50 solved cold, the next 50 skimmed so nothing at rank 51-70 is a total stranger, and variant practice layered on top. Nobody can promise a specific round won't pull from rank 80.

**Does the Meta tag list change?** Yes, in two ways. The tag was renamed from facebook to meta and the problem list changed noticeably around that transition. And frequency shifts within months, which is why a 30-day window looks different from an all-time sort. Buy Premium late, close to your loop, so the list you drill is the list that's live.

**Can I prep without paying anything?** Partially. Free reposts and community repos get you the head of the list, and NeetCode 150 covers the pattern base at no cost. What you lose is the live frequency sort and the ability to track which tagged problems you've actually internalized. If budget forces a choice, free lists plus disciplined repetition will take you further than a Premium subscription you bought three months early and never finish.

## The decision, in one paragraph

If your Meta loop is scheduled and your fundamentals are fine: one month of LeetCode Premium, drill the top 50 above with 20-minute timers and out-loud narration, and read the LC 1091 variant breakdown so the BFS-vs-DFS question doesn't blindside you. If you're failing mediums or getting wrecked by follow-ups: fix patterns first, starting free and upgrading only if the format works for you 👉 [view AlgoMonster's current pricing and plans](https://algo.monster/special-offer?fpr=li69). Two things to verify before any purchase: LeetCode Premium is non-refundable, so don't pay annually on a guess about your loop date, and check that whatever frequency list you use is dated within the last couple of months, because the tail of this list moves faster than the internet's cached versions of it.
