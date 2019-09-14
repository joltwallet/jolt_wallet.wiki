## CI on Everything (all PRs):
* Must pass and build all test configs
* Run CLI tests on Raspberry Pi


## CI on TAGs (releases)
* Pass Automated Hardware tests (relay board)
* build with "make prod" -> produces binary file
* Do all Binary Diffz
* Upload to Firebase
