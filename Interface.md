## Endpoints

#### /races
Summarizes donations based on either race or election information. User may provide the following in a request:
* race_id
* race_slug
* election_type
* election_year

Information is summarized in the following way:
* number of candidates
* total_money_donated
* total_money_donated_by_year
* total_money_in_philly
* total_money_out_philly
* total_money_in_pa
* total_money_out_pa
* total_money_spent
* top_donors

This information is sent back in a json format

#### /candidates
Summarizes donations to candidates based on either race or candidate information. User may provide the following in a request:
* race_id
* race_slug
* candidate_id
* candidate_slug

Donations are summarized in the following way:
* total_money_donated
* total_money_donated_by_year
* total_money_in_philly
* total_money_out_philly
* total_money_in_pa
* total_money_out_pa
* total_money_spent

This information is sent back in a json format

#### /contributions
Summarizes donations based on either race or candidate information. User may provide the following in a request:
* race_id
* race_slug
* candidate_id
* candidate_slug

Donations are summarized in the following way:
* total_money_donated
* total_money_donated_by_year
* total_money_in_philly
* total_money_out_philly
* total_money_in_pa
* total_money_out_pa
* total_money_spent
* top_donors
* donations_by_zipcode
* donations_by_ward

This information is sent back in a json format

#### /advanced-search/

#### /top-money/

#### /committees/

#### /receipts/

#### /expenditures/

#### /elections/

## Objects

#### PoliticalDonation

Voluntary gift made to a political committee to support specific candidate or party

- **id**: Primary key, unique identifier for each record in the table
- **is_annonymous**: Whether donation is anonymous vs not
- **contributor_id**: Primary key, unique identifier for a contributor who made donation
- **contributor**: Contributor name
- **contributor_type_id**: Primary key, unique identifier for a contributor type who made donation
- **contributor_type**: Currently unused
- **contribution_type_id**: Primary key, unique identifier for a contribution type
- **contribution_type**: Label that Philadelphia government assigns to every contribution
- **committee_id**: Primary key, unique identifier for a committee to which donation was made
- **committee**: Committee that filed donation
- **filing_period_id**: Id of the period when donation was made
- **filing_period**: Period when donation was made (could be prior or after elections)
- **employer_name_id**: Primary key, unique identifier for a employer of the contributor who made donation
- **employer_name**: An employer name of the contributor who made donation
- **employer_occupation_id**: Primary key, unique identifier for an employer occupation
- **employer_occupation**: Employer occupation
- **donation_date**: Date when donation was made
- **donation_amount**: Donation amount
- **provided_name**: Contributor name provided
- **provided_address**: Contributor address provided
- **is_fixed_asset**: Whether donation is a monetary vs non-monetary asset


#### Race

- **id**: Primary key, unique identifier for each record in the table
- **election_type**: Primary or general elections
- **election_year**: Year election took place
- **election_date**: Date of election
- **seat_status**: Filled or open
- **race_order**: Custom order field related to current race popularity would be used for ordering races on the website
- **race_name**: Name of a position or political office that candidates are running for in this particular elections
- **race_district**: District name where the elections take place
- **race_description**: Description of a position or political office that candidates are running for in this particular elections
- **num_candidates**: Number of candidates who participate in this particular elections
- **parties_short_text**: Political party name
- **slug**: Id string which uniquely identifies the race, a part of a URL that identifies a page in human-readable keywords, it 
- **is_statewide**: Statewide or not
- **area**: Currently unused

#### Candidate

Information about political candidate who campaigned for local or state office in a general, primary or special election

- **id**: Primary key, unique identifier for each record in the table
- **fec_id**: Currently unused, placeholder for national candidates (US House, Senate and President)
- **district**: A territorial subdivision for electing members to a legislative body
- **name_first**: First name of the candidate
- **name_middle**: Middle name of the candidate
- **name_last**: Last name of the candidate
- **name_suffix**: name suffix
- **slug**: Id string which uniquely identifies the candidate, a part of a URL that identifies a page in human-readable keywords, it is usually the end part of the URL
- **website**: Candidate's website if any
- **social_blob**: Candidate's social blog if any
- **is_active**: Currently unused
- **candidate_order**: Custom order field related to current candidate popularity would be used for ordering candidates on the website

#### Committee

Summarizes information about a specific political campaign committee. Political campaign committee is the entity through which as candidate legally accepts donations for or spends money on his/her campaign

- **id**: Primary key, unique identifier for each record in the table
- **committee_name**: Name under which committee is registered
- **committee_slug**: Id string which uniquely identifies the committee, a part of a URL that identifies a page in human-readable keywords, it is usually the end part of the URL
- **committee_description**: Describes the purpose of the committee
- **donations_2015**: Donations usually come from individuals, other committees or PAC. Funds received by the committee in 2015
- **donations_2016**: Donations usually come from individuals, other committees or PAC. Funds received by the committee in 2016
- **donations_2017**: Donations usually come from individuals, other committees or PAC. Funds received by the committee in 2017
- **donations_in_philly**: Donations usually come from individuals, other committees or PAC. Funds received from donors in Philadelphia
- **donations_in_pa**: Donations usually come from individuals, other committees or PAC. Funds received from donors in Pennsylvania
- **donations_out_pa**: Donations usually come from individuals, other committees or PAC. Funds received from donors outside of Pennsylvania

#### Receipt

#### Expenditure






 
