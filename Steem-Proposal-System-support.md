In this document we describe added functionality to support Steem Proposal System in steem-python library.

## Usage in steempy CLI ##
### Create new proposal ###
Create new proposal in Steem Proposal System.
```
steempy createproposal -h
usage: steempy createproposal [-h]
                              creator receiver start_date end_date daily_pay
                              subject url

positional arguments:
  creator     Creator name
  receiver    Receiver name
  start_date  Start date for proposal
  end_date    End date of proposal
  daily_pay   Daily pay for proposal
  subject     Subject of the proposal
  url         Link to detailed description of the proposal
```

### Update proposal votes ###
Allows for voting for selected proposals.
```
steempy updateproposalvotes -h
usage: steempy updateproposalvotes [-h]
                                   voter [proposal_ids [proposal_ids ...]]
                                   approve

positional arguments:
  voter         Voter name
  proposal_ids  List of proposal ids to vote
  approve       Approve proposals given with ids

optional arguments:
  -h, --help    show this help message and exit
```

### Remove proposal ###
Allows to remove given proposals by proposal creator.
```
steempy removeproposal -h
usage: steempy removeproposal [-h]
                              proposal_owner [proposal_ids [proposal_ids ...]]

positional arguments:
  proposal_owner  Proposal owner name
  proposal_ids    List of proposal ids to vote

optional arguments:
  -h, --help      show this help message and exit
```

### Find proposals ###
Find proposals with given ids.
```
steempy listproposals -h
usage: steempy listproposals [-h]
                             start
                             {by_creator,by_start_date,by_end_date,by_number_of_votes}
                             {direction_ascending,direction_descending} limit
                             {0,1,-1}

positional arguments:
  start                 Starting value for search
  {by_creator,by_start_date,by_end_date,by_number_of_votes}
                        Results will be ordered by this field
  {direction_ascending,direction_descending}
                        Results will be ordered ascending or descending
  limit                 Limit resut of the query to number defined in this
                        parameter
  {0,1,-1}              List only results with given active state (0 -
                        inactive, 1 - active, -1 - all)

optional arguments:
  -h, --help            show this help message and exit
```

### List proposals ###
Query for proposals with search criteria.
```
steempy listproposals -h
usage: steempy listproposals [-h]
                             start
                             {by_creator,by_start_date,by_end_date,by_number_of_votes}
                             {direction_ascending,direction_descending} limit
                             {0,1,-1}

positional arguments:
  start                 Starting value for search
  {by_creator,by_start_date,by_end_date,by_number_of_votes}
                        Results will be ordered by this field
  {direction_ascending,direction_descending}
                        Results will be ordered ascending or descending
  limit                 Limit resut of the query to number defined in this
                        parameter
  {0,1,-1}              List only results with given active state (0 -
                        inactive, 1 - active, -1 - all)

optional arguments:
  -h, --help            show this help message and exit
```

### List voter proposals ###
Query for proposals voted by given voter.
```
steempy listvoterproposals -h
usage: steempy listvoterproposals [-h]
                                  voter
                                  {by_creator,by_start_date,by_end_date,by_number_of_votes}
                                  {direction_ascending,direction_descending}
                                  limit {0,1,-1}

positional arguments:
  voter                 Name of the voter account
  {by_creator,by_start_date,by_end_date,by_number_of_votes}
                        Results will be ordered by this field
  {direction_ascending,direction_descending}
                        Results will be ordered ascending or descending
  limit                 Limit resut of the query to number defined in this
                        parameter
  {0,1,-1}              List only results with given active state (0 -
                        inactive, 1 - active, -1 - all)

optional arguments:
  -h, --help            show this help message and exit
```

## Usage in python scripts ##
### Create new proposal ###
### Update proposal votes ###
### Remove proposal ###
### Find proposals ###
### List proposals ###
### List voter proposals ###

