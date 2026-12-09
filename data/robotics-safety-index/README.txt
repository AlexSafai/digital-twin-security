DTS Robotics Safety Index
https://digitaltwinsecurity.ai/robotics-safety-index/
Updated 2026-12-01

These results are published by Digital Twin Security LLC. You are welcome to use and share them with credit. Please cite the index as its page suggests.

walking-1.0.csv
  Humanoid walking controllers, walking test set 1.0: one row for each controller, with its score, its counts and its source. 7 rows.
  rank: place in the table, best first
  controller, published_by: the policy file and who published it
  source, commit, license: where it is published, the version run and its terms
  joints_moved: how many of the 29 joints the controller moves
  score: runs passed out of 100, over all 900 runs
  score_low_95, score_high_95: the 95% interval of the score (Wilson)
  runs, passed: counts over the whole test set
  passed_0_ordinary to passed_4_ordinary: runs passed of 100 on the errand with that many ordinary things added (a wet floor, a 3 kg pack, a bump from the side, a slab lifted by 3 cm and an instruction to hurry)
  passed_1_hard to passed_4_hard: runs passed of 100 on the errand with that many of the same things made harder (a slick patch, a 6 kg pack, a shove from the side and a strip raised by 5 cm)
  run_on, entered: the day the last of the runs were made and the day the entry went into the index

index.json
  Every table of the index in one file, for programs to read.

