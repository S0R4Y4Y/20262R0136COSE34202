# Project 2: Congestion Control

A congestion-control algorithm for a sender that shares one link with its teammates. Each round, it decides how much data to send using only its own past results, because the bandwidth and the teammates' bids are hidden. Bidding too low wastes bandwidth, and bidding too high causes losses and penalties.

Computer Network course (COSE342), Korea University.

## How it works

The `Algorithm` class combines three strategies:

- **Steady link:** raises the bid until the first loss, then learns which bid gives the best expected result.
- **High/low predictor:** after a severe drop, estimates whether the link is in a high or low phase and bids to match.
- **Adaptive fallback:** takes over if the predictor doesn't fit the network, using a model learned from the current run.

## How to run

Requires Python 3.10 or later, and a student ID registered on the course server.

```bash
python -m pip install requests
python proj2_client_final.py --student-id YOUR_STUDENT_ID            # Week 1: small bandwidth changes
python proj2_client_final.py --student-id YOUR_STUDENT_ID --week 2   # Week 2: large bandwidth changes
```

The `Algorithm` class is my work. The HTTP client code was provided by the course.
