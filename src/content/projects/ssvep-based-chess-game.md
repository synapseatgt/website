---
title: SSVEP-based Chess Game
summary: >-
  The team will build a brain-computer interface that lets a player play a full
  game of chess using only their brain signals. 
category: Engineering Projects
status: Recruiting
featured: false
leads:
  - William Xu
skills:
  - Cerelog ESP-EEG
  - Applied Machine Learning
  - Signal Processing
  - Data Collection
goals: Demo, potential poster, and a technical blogpost.
start_date: 2027-01-11
end_date: 2026-12-04
recruitment_url: https://forms.gle/weTRYAQHNMHxLDeJ9
draft: false
---
The team will build a brain-computer interface that lets a player play a full game of chess using only their brain signals. We'll use SSVEP, the brain's response to a flickering light. Each piece with a legal move flickers at its own rate, and the player simply looks at the piece they want, then at its destination square, then at a Confirm or Undo tile. Chess is a great fit for this because it's slow, turn-based, and every move only needs a handful of choices. We'll record EEG from electrodes over the visual cortex, whether that be Oz, O1, or O2, using our Cerelog board and Ultracortex headset.

We'll then build the decoder in Python in three stages: FBCCA, which needs no training at all; TRCA, which only needs a few minutes of calibration per person; and a deep learning model pretrained on public SSVEP datasets and fine-tuned on our own club members. Along the way we'll add dynamic stopping so easy selections happen faster, an idle detector so nothing gets selected while the player is thinking, and eye blinks (EOG) as an extra Confirm or Undo input. We'll compare each decoder's accuracy and speed side by side, which will give the team a clear picture of what each method does well and where it falls short.

We'll connect the whole system to Lichess through its official Board API, the same interface electronic chessboards use, so our players can compete in real online games against both the Lichess computer and real people. Our goal is to record a full game, and a real win, played entirely with EEG. Our project will result in an exciting, interactive end product that will acts as a great medium for members to learn real skills in signal processing, machine learning, and software. We'll also make a poster that we hope to present at UROP, giving everyone on the team an end goal to work toward and something valuable to add to their resumes.