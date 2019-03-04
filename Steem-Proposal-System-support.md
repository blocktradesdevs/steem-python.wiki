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
```python
 def create_proposal(self, creator, receiver, start_date, end_date, daily_pay, subject, url):
        """ Create new proposal in Steem Proposal System
            :param str creator: Proposal creator
            :param str receiver: Receiver of the funds
            :param str start_date: Stating date of proposal
            :param str end_date: Ending date for the proposal
            :param str daily_pay: Amount of assets to be paid daily
            :param str subject: Short description of the proposal
            :param str url: Url with long description of the proposal
        """
```

### Update proposal votes ###
```python
def update_proposal_votes(self, voter, proposal_ids, approve):
        """ Allows for voting for selected proposals
            :param str voter: Voter account name
            :param list proposal_ids: List with proposal ids. Voter will vote
                for proposals given in this list
            :param bool approve: If set to true proposals will be approved
        """
```

### Remove proposal ###
```python
def remove_proposal(self, proposal_owner, proposal_ids):
        """ Allows to remove given proposals by proposal creator
            :param str proposal_owner: Proposal owner/creator account
            :param list proposal_ids: Ids of the proposal to be removed
        """
```

### Find proposals ###
```python
def find_proposals(self, id_set):
        """ Find proposals with given ids
            :param list id_set: List of the proposal ids to be found
        """
```

### List proposals ###
```python
def list_proposals(self, start, order_by, order_direction, limit, active):
        """ Query for proposals with search criteria
            :param str start: Starting value for search. This option is coupled
                with order_by option. If you select by_creator in order_by
                start have to be an account name
            :param str order_by: Results will be ordered with respect to given
                field name. Allowed: by_creator, by_start_date, by_end_date, 
                by_number_of_votes
            :param str order_direction: Results will be ordered descending or
                ascending depending on this option. Allowed:
                direction_ascending, direction_descending
            :param int limit: Limit results to this value
            :param int active: Results will be filtered according to the active
                status. 0 - inactive, 1 - active, -1 - all
        """
```

### List voter proposals ###
```python
def list_voter_proposals(self, voter, order_by, order_direction, limit, active):
        """ Query for proposals voted by given voter
            :param str voter: Voter account name
            :param str order_by: Results will be ordered with respect to given
                field name. Allowed: by_creator, by_start_date, by_end_date, 
                by_number_of_votes
            :param str order_direction: Results will be ordered descending or
                ascending depending on this option. Allowed:
                direction_ascending, direction_descending
            :param int limit: Limit results to this value
            :param int active: Results will be filtered according to the active
                status. 0 - inactive, 1 - active, -1 - all
        """
```
