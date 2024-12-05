Welcome to the testbed_micropython wiki!

# Background

* There are many tests in https://github.com/micropython/micropython/tree/master/tests.

  * These tests require one board to be connected to the computer and will take about 1 hour per board.
  * So testing 10 boards will take about 10h.

* Release testing

  * To release a new version of micropython, all above tests should succeed.
  * This is a lot of manual work!

# Main usecase

  * The aim of `testbed_micropython` is to automate these tests.
  * Minimalize flakeness.
  * Minimalize the need for manual interaction to keep the infrastructure running.
  * Be able to run multiple test instances to distribute knowledge, workload.

* Flexibility

  * Octoprobe github action: The tests should be triggered by github actions and the testresults returned to github
  * Octoprobe command line: The tests may be started from the command line.
  * No Octoprobe, no powercycling, no flashing: Test may run against a connected tentacle withoug involving octoprobe.

# Implementation

