Tests for Steem Proposal System support has been added to the `tests/steem` subdirectory in file `test_proposals.py`. 

These test have to be run in sequence. In order to run those tests one have to call:

`py.test-3 -m "serial"`

Original tests can be executed with:

`py.test-3 -m "not serial"`

Calling `python3 setup.py test` will most likely fail on testing SPS system due to running not in sequence.