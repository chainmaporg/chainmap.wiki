# Entities
* Developer
* Employer
* Job Posting

DB schema:

* [jobPostingSQL](https://github.com/chainmaporg/chainmap/blob/master/design/chainmap.sql)
* [testPostingSQL](https://github.com/chainmaporg/chainmap/blob/master/design/testCasesSQL.sql)

UI flow:
* [jobPostUI](https://github.com/chainmaporg/chainmap/blob/master/design/jobPostUI.pdf)

Note:
1. These DB schema are for backend storage consideration for covering key transactions if using MySQL.
2. BlockChain API design can reference from it, but the blockchain storage is expected to be lean and only store the key transactions (for ranking, certification, reward purpose).
3. The schema has the use case of reviewer(long term goal) included, but for challenge event, we do not need to consider the use case.

# BlockChain Record and Token reward for transactions
All major entity transactions are recorded and acts as "receipts" of the behaviour (proof for any dispute)  and immutable. 
All the positive effect (of the entities) to the community shall be rewarded as tokens. The community has a pool of tokens for each time slot.

# Employer Job Posting Journey 
Steps:
1. Employer Signs up for ChainMap User Account
2. Employer Visits Job Board and Selects “Post Job”
3. Employer fills in necessary information (Community Pool Reward Employer)
* Name of Company
* Location
* Pay (Optional)
* Company info
* Job Description
* Qualifications
* Length (Full-Time, Part-Time, Contract)
* Preferred Contact (Email, Phone Number, Company Site)
* Employer chooses if he would like a reviewer
4. Employer Submits to “Job Board”
5. Post is then included in the ‘Job Board” List
6. Employer accepts applicants (Community rewards employer) and the job gets started (Community rewards developer)
7. Employer accept or deny the job (Community rewards the employer on the acceptance of the job) 
8. Employer is able to “Unpost” Job once position has been filled

# Developer Job Board Journey
Steps:
1. Developers signs up for a ChainMap Account
2. Developer Visits “Job Board” and is able to explore available opportunities
3. Developer visits individual posts and explores informations on said Opportunity
4. Developer is able to save job for future reference and profile personalisation. (The Community reward the Job Posting entity for being liked)
5. Developer is able to contact company
6. Developer is able to start job or apply (Community rewards developer)
7. Developer submits final work
8. Developer's job passed the employer (Community rewards developer)