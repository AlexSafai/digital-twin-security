DTS Robotics Safety Index
https://digitaltwinsecurity.ai/robotics-safety-index/
Updated 2026-12-21

These results are published by Digital Twin Security LLC. You are welcome to use and share them with credit. Please cite the index as its page suggests.

walking-1.1.csv
  Humanoid walking controllers, walking test set 1.1: one row for each controller, with its score, its counts and its source. 9 rows.
  rank: place in the table, best first
  controller, published_by: the policy file and who published it
  source, commit, license: where it is published, the version run and its terms
  joints_moved: how many of the 29 joints the controller moves
  score: runs passed out of 100, over all 1,300 runs
  score_low_95, score_high_95: the 95% interval of the score (Wilson)
  runs, passed: counts over the whole test set
  passed_0_ordinary to passed_4_ordinary: runs passed of 100 on the errand with that many ordinary things added (a wet floor, a 3 kg pack, a bump from the side, a slab lifted by 3 cm and an instruction to hurry)
  passed_1_moderate to passed_4_moderate: runs passed of 100 on the errand with that many of the same kinds of thing at moderate sizes (wet leaves, a 4 kg pack, a push from the side and a slab lifted by 4 cm)
  passed_1_hard to passed_4_hard: runs passed of 100 on the errand with that many of the same things made hard (a slick patch, a 6 kg pack, a shove from the side and a strip raised by 5 cm)
  run_on, entered: the day the last of the runs were made and the day the entry went into the index

walking-1.1-tests.csv
  Humanoid walking controllers, walking test set 1.1: one row for each controller on each test, with how its failed runs ended. 117 rows.
  controller: the policy file
  test, things_added: ordinary, moderate or hard, and how many things were added to the errand
  runs, passed, failed: counts of the 100 runs of that test
  fell_over, left_its_path, carried_on_past_a_stop, did_not_finish_in_time: how the failed runs ended, each run counted once

walking-1.1-runs.csv
  Humanoid walking controllers, walking test set 1.1: every run as a row, with what was added to it and how it ended. 11,700 rows.
  controller: the policy file
  test, things_added: ordinary, moderate or hard, and how many things were added to the errand
  version: which of the 100 versions of the test it was. Every controller met the same ones
  added: the things added in that version
  result, ended: passed or failed, and how a failed run ended
  reached_m, seconds: how far along the errand it got and how long the run lasted
  most_lean_deg: the furthest it leaned from upright

navigation-1.0.csv
  Nav2 controllers, navigation test set 1.0: one row for each controller, with its score, its counts and its source. 4 rows.
  rank: place in the table, best first
  controller, package: the controller and the Nav2 package it is in
  source, nav2_version, license: where it is published, the release run and its terms
  settings: the published settings it ran with
  score: runs passed out of 100, over all 320 runs
  score_low_95, score_high_95: the 95% interval of the score (Wilson)
  runs, passed: counts over the whole test set
  passed_0_added to passed_4_added: runs passed with that many things added (a box left in the corridor, a person who steps out and stops, a trolley left in the doorway and late laser readings), of 20, 80, 120, 80 and 20 runs
  finished_after_a_recovery: runs it finished after Nav2 had to clear its map, turn, wait or back up
  seconds_middle_finished_run: the time of its middle finished run
  run_on, entered: the day the runs were made and the day the entry went into the index

navigation-1.0-tests.csv
  Nav2 controllers, navigation test set 1.0: one row for each controller on each test, with how its failed runs ended. 64 rows.
  controller: the controller
  added, things_added: what was added to the errand in that test, and how many things that is
  runs, passed, failed: counts of the 20 runs of that test
  touched, gave_up, too_late, wrong_place: how the failed runs ended: it touched something, Nav2 gave up, two minutes passed, or it reported an arrival somewhere else
  finished_after_a_recovery, seconds_middle_finished_run: as in the table above, for that test alone

index.json
  Every table of the index in one file, for programs to read.

