## Endpoints

#### /races

#### /candidates

#### /contributions

#### /advanced-search/

#### /top-money/

#### /committees/

#### /receipts/

#### /expenditures/

#### /elections/

## Objects

#### PoliticalDonation

#### Race

# Candidate
Information about political candidate who campaigned for local or state office in a general, primary or special election
### id
Primary key, unique identifier for each record in the table
### fec_id
?
### district
A territorial subdivision for electing members to a legislative body
### name_first
First name of the candidate
### name_middle
Middle name of the candidate
### name_last
Last name of the candidate
### name_suffix
### slug
Id string which uniquely identifies the candidate, a part of a URL that identifies a page in human-readable keywords, it is usually the end part of the URL
### website
Candidate's website if there is any
### social_blob
Candidate's social blog if there is any
### is_active
?
### candidate_order
?
# Committee 
Summarizes information about a specific political campaign committee. Political campaign committee is necessary for a candidate to legally accept donations or spend money on his/her campaign
### id
Primary key, unique identifier for each record in the table
### committee_name
Name under which committee is registered
### committee_slug
Id string which uniquely identifies the committee, a part of a URL that identifies a page in human-readable keywords, it is usually the end part of the URL
### committee_description
Describes the purpose of the committee
### donations_2015
Donations usually come from individuals, other committees or PAC. Funds received by the committee in 2015
### donations_2016
Donations usually come from individuals, other committees or PAC. Funds received by the committee in 2016
### donations_2017
Donations usually come from individuals, other committees or PAC. Funds received by the committee in 2017
### donations_in_philly
Donations usually come from individuals, other committees or PAC. Funds received from donors in Philadelphia
### donations_in_pa
Donations usually come from individuals, other committees or PAC. Funds received from donors in Pennsylvania
### donations_out_pa
Donations usually come from individuals, other committees or PAC. Funds received from donors outside of Pennsylvania



#### Receipt

#### Expenditure






 
