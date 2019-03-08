Tests for Steem Proposal System support has been added to the `tests/steem` subdirectory in file `test_proposals.py`. 

These test have to be run in sequence. In order to run those tests one have to call:

`py.test-3 -m "serial"`

One can call `test_proposals.py` directly by using:

`pytest-3 tests/steem/test_proposals.py -vv`

Original tests can be executed with:

`py.test-3 -m "not serial"`

Calling `python3 setup.py test` will most likely fail on testing SPS system due to running not in sequence.