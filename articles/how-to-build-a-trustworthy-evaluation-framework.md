# How to Build a Trustworthy Evaluation Framework

I built a demo once that worked on every example I tried. Then real users arrived and it fell apart in ways I had never seen. I had tested the happy paths because those were the examples I could think of. Users brought the rest.

That experience is why I ended up building a repository on evaluation. It has 144 questions, 18 eval types, 23 concept notes and 7 Python labs. I built it to force myself to write down the parts I kept relearning. This article is the short version of that repo, with the code level details left in.

## Start with the cases

An eval starts with a set of cases. Each case has an input, the output the system produced, and a label that says how good that output was.

Where the labels come from changes everything downstream.

Human annotators with a written rubric give the best labels I know of. They also cost the most. An expert can take several minutes on one document extraction case. Price out 1,000 cases before you promise a launch date around them.

Beta users give cheaper labels. Their corrections on real work carry context that a test set writer misses. The labels arrive incomplete, and beta users skew toward power users, so I treat beta data as a strong source with known holes.

Production logs give volume. A log line has an input and an output and usually a weak signal attached, a retry, an escalation, a completed task. Someone still has to turn a sample of those logs into labeled cases. The first lab in the repo does exactly that. It takes raw logs, samples them, and writes out a set you can score against.

Synthetic labels from a model are fast. I use them for coverage, for rare cases and adversarial cases. I check them against a human labeled slice before I trust any score built on them, because the labeling model and the system under test tend to miss the same things.

Rules cover the last category. Schema checks, format checks, required fields, numeric ranges. They run in code, they cost almost nothing, and they catch a narrow set of failures very reliably. In my stacks the rules run first, on every case.

## The parser example

A document parser I worked with scored around 80 percent on table recognition. The team had no labeled set at the start, so that 80 percent came from a small internal sample. Leadership wanted a broad launch. The engineering argument in the room was mostly opinion, because the measurement underneath was thin.

The team ran a limited beta with business users and told them the accuracy up front. Users corrected wrong cells. Staff verified the corrections, and those verified corrections became the labeled set.

Two things followed. Accuracy moved from 80 percent to the 86 to 88 percent range, because tuning now aimed at real failures. And the team had a fixed set to rerun on every later change. That set became the regression set. Every prompt change, model change and parser change after that point got scored against the same cases, so the team could see movement instead of arguing about it.

## How many cases you need

Sample size decides what a score can support. The repo has a small table I keep coming back to, for a score near 85 percent.

50 cases gives you plus or minus 10 points. 200 cases gives plus or minus 5. 500 cases gives plus or minus 3. 1,000 cases gives plus or minus 2.

So a claim like version B beat version A by 2 points, measured on 200 cases, falls inside the noise. I have sat in reviews where that claim drove a launch decision. The fix is dull. Write the sample size next to the score in every report, and decide the sample size before scoring starts. Changing the sample after you see a result you like will manufacture confidence out of nothing.

Paired scoring helps when labels are expensive. Score both versions on the same cases, with the same annotators, blind to which version produced which output. Item difficulty cancels out. In practice pairing gives the sensitivity of a sample two to four times larger, at the same labeling cost.

## Setting the bar

Before a launch I want one number written down per use case, the score a version has to clear. I set that number from the cost of a wrong output reaching a user.

A wrong cell in a table that feeds a regulated report carries a high cost, so that bar sits high. A draft summary that a human edits before sending carries a lower cost, so the bar can sit lower. I write the bar down before the eval run, along with the sample size and the segments I will report. Segments matter because averages hide damage. A release can gain two points overall and lose nine points on scanned documents, and the average will look fine.

A voice product I worked on used three levels. Speech success measured whether the system heard the words. NLP success measured whether it got the meaning. Goal success measured whether the user finished the task they came for. The bar was 85 on goal success, scored by blind human annotators. Component scores helped the team debug. The launch call used the goal level, because that is where the user feels the result.

## Judges need checks too

Human labeling runs out of road fast when you have ten thousand outputs to grade. That is where an LLM judge earns its place. You still have to check the judge.

The repo lab for this is simple Python. It runs pairwise judging in both orders, A against B and then B against A, and counts how often the winner flips when the order swaps. A flip rate above roughly 10 percent tells you the judge is reading position. The same lab correlates judge scores with answer length. A strong correlation on answers carrying the same facts tells you the judge rewards length. The lab judge is a stub with those biases planted in it, so you can see the checks catch something real before you point them at a live judge.

For calibration I use human agreement as the reference. Take a few hundred human labeled cases, run the judge, and compute agreement, percent agreement and Cohen's kappa in the calibration lab. Report that agreement next to every judge score. A judge score with no agreement number behind it is hard to defend in a review, and reviewers know it.

## Score the failure buckets

After a run I sort failures into buckets and rank the buckets by count. Retrieval missed the right chunk. The parser split a merged cell. The answer used the source and still added a claim the source never made. The format broke.

The bucket ranking drives the next sprint of work. It also keeps the team honest about where the losses actually sit. In extraction work, scoring at three levels taught me this quickly. Cell level accuracy can look strong while row level and table level scores lag, because one wrong cell poisons its row and its table. Which level you report changes the story the numbers tell, so I report all three.

Retrieval gets its own scoring for the same reason. Recall at k and mean reciprocal rank on the retrieved chunks tell you whether the answer stage ever had the evidence it needed. Grading final answers alone mixes retrieval failures and generation failures into one number, and then nobody knows which stage to fix.

## Wire it into the build

The last lab is a regression gate. It reads two JSON files, baseline metrics and current metrics, compares them metric by metric, and blocks when a drop passes a threshold, 0.02 by default. It exits with code 1, so CI fails and a human looks at the failing items.

That small script changed how eval results felt on my teams. Scores stopped living in a slide deck that someone presented monthly. They lived in the build, next to the unit tests, and a regression stopped a release the same week it appeared.

One warning from running this loop for a while. If the team tunes against the same set it reports on, the score climbs and production stays flat. Engineers start to recognize individual cases. Fixes land for items rather than for the failure class behind them. I keep a held out set that the tuning work never touches, I rotate fresh production cases into the working set, and I report the held out score in reviews. It usually reads lower. It also tracks production much better.

## What I would do on a new project

Day one, I would write the rubric and collect the first cases from real traffic, even if the first set has only 100 cases in it. I would run the rule checks in CI from the first week. I would recruit annotators early and calibrate them on shared cases, because annotator disagreement sets a ceiling on every score that follows. I would add a judge only after I had a human labeled slice to calibrate it against. And I would write the bar down before the first launch run, with the sample size and segments attached.

None of this requires a platform. The labs in the repo run on the Python standard library and small sample data. A spreadsheet and a shared folder can carry the first version of this for months. The platform work matters later, when ten teams need the same gates and the same reporting.

The repo is llm-eval-interview-system on GitHub. The parts I return to most are the taxonomy of 18 eval types, the ground truth note, the statistics note with the sample size table, and the judge bias lab. The rest grew out of questions I got asked in interviews and in launch reviews, and the answers kept pointing back to the same few mechanics: where the labels came from, how many there were, who graded them, and what number had been agreed before the run started.
