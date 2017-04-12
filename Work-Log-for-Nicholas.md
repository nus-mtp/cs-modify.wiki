# Work Log for [@nlzz22](https://github.com/nlzz22)

## Week 2
**Tuesday:**
### As a team
* Interview Prof Ooi to learn more about the project scope and requirements
* Brainstorm and come up with list of software requirements (user stories)

**Wednesday:**
### As a team
* Meet Prof Ooi to review software requirements
* Refine some of the software requirements

## Week 3
**Tuesday:**
### As a team
* Discuss the general flow of the program
* Discuss and come up with schema and ER diagram

**Wednesday:**
### As a team
* Continue discussion and refinement of schema/ER
* Discuss and come up with UI sketches (based on user requirements)
* Discuss and create rough sketch of program's architecture
* Meet Prof Ooi to review progress

## Week 4
**Tuesday:**
### As a team
* Discuss and refine some of the user requirements
* Discuss and refine some parts of the UI

**Wednesday:**
### As a team
* Discuss and come up with architecture diagram v1

### Individual
* Discuss and come up with schema/ER v1

## Week 5
### As a team
* Project setup (Travis, Heroku, Database)

### Individual
* Commit <code>[2d33b01](https://github.com/nus-mtp/cs-modify/commit/2d33b01be8dcd65d28080b5198f5f4432b257c22)</code>: Set up Heroku
* Commit <code>[9660724](https://github.com/nus-mtp/cs-modify/commit/966072441dac9356c9ebe66883425f36040ab492), [71ecfd2](https://github.com/nus-mtp/cs-modify/commit/71ecfd24c2579270739d64af73c9098cc2e38efa), [df24fae](https://github.com/nus-mtp/cs-modify/commit/df24fae8870893d8e9fee305a13075c717ee221e)</code>: Integrate UI with template functions and with database

## Week 6
### As a team
* Plan list of features for sprint 2
* Did group code review via pull request [#1](https://github.com/nus-mtp/cs-modify/pull/1)

### Individual
* Backend code for Queries #3: See how many students belong to a certain group (group by focus area, year of study) via Pull Request [#5](https://github.com/nus-mtp/cs-modify/pull/5)
* Commit <code>[11e28cd](https://github.com/nus-mtp/cs-modify/commit/11e28cd3cbea851e90e3af3d42b9258ad53557df), [edd37b5](https://github.com/nus-mtp/cs-modify/commit/edd37b5b95b6a673d81491ec04943a8a650073a4)</code>: Backend code for Queries #8: List of modules with more interested students than preset quota

## Week 7
### As a team
* Plan list of features for sprint 3

### Individual
* Commit <code>[820f637](https://github.com/nus-mtp/cs-modify/commit/820f637bde373cf28a93217b6879589de26c74e1), [43ad9eb](https://github.com/nus-mtp/cs-modify/commit/43ad9eb94b56628723c64d22a33553615a99813a), [0a7e80f](https://github.com/nus-mtp/cs-modify/commit/0a7e80f427f66de5248755aedb40383d0df4e222)</code>: Backend code for Queries #11: See modules usually taken together in the same semester with respect to specified module, and with respect to all modules.
* Commit <code>[79b4b1d](https://github.com/nus-mtp/cs-modify/commit/79b4b1dd7eba5445751808e4c50b49d2dd08366b), [243d6b0](https://github.com/nus-mtp/cs-modify/commit/243d6b0543a61c36577707a91e289526001203be), [243d6b0](https://github.com/nus-mtp/cs-modify/commit/243d6b0543a61c36577707a91e289526001203be)</code>: Debugged some frontend and backend features.

## Week 8
### As a team
* Plan list of features for sprint 4

### Individual
* Commit <code>[507b24e](https://github.com/nus-mtp/cs-modify/commit/507b24eb33bc79f5595f6ec2f2109721718edf65)</code>: Backend code for High Level 2: Get list of students who plan to take a certain module
* Commit <code>[ccac9c5](https://github.com/nus-mtp/cs-modify/commit/ccac9c511b397ae4cdd6581752c5dcbce6243406), [3a9e12e](https://github.com/nus-mtp/cs-modify/commit/3a9e12eefbb827d65bc54c77a99637b3afb07ecf),  [2cc9824](https://github.com/nus-mtp/cs-modify/commit/2cc9824c61f4c2c075b82e79ee3b4f9b44051f48)</code>: Added additional module name return fields for Oversubscribed modules and Modules Usually Taken Together.
* Commit <code>[1c4a2e9](https://github.com/nus-mtp/cs-modify/commit/1c4a2e9a2d289c26bc782d120099904e22cc103e), [e104010](https://github.com/nus-mtp/cs-modify/commit/e104010452ca0b6bbc7886cb3badb307ac50d6bb), [5594ecd](https://github.com/nus-mtp/cs-modify/commit/5594ecd45846e6ba3a42072a3b21d39d02c6c631)</code>: Backend code for High Level 5: Find pairs of modules that do not have any student that are planning to take both at the same semester.  
* Python script to automatic clean and repopulate database via Pull Request [#23](https://github.com/nus-mtp/cs-modify/pull/23)

## Week 9
### As a team
* Plan list of features for sprint 5

### Individual
* Commit <code>[1483290](https://github.com/nus-mtp/cs-modify/commit/1483290b80f94122601cacf994086e40db5b5d4f), [656119c](https://github.com/nus-mtp/cs-modify/commit/656119c65ab513c79a4d577f30fee2e91d8a19be)</code>: Backend code for High Level 4: See what modules students have taken before they go for internship
* Commit <code>[c2b2e17](https://github.com/nus-mtp/cs-modify/pull/53/commits/c2b2e1712a3c89896ea8517f77572df58547c472)</code>: Parsing preclusion from CSV file into SQL file to populate the database
* Implemented Queries 2: View all other modules associated with a module (prerequisite and preclusion) via Pull Request [#53](https://github.com/nus-mtp/cs-modify/pull/53)
* Implemented High Level 8: See all modules with a specified class size via Pull Request [#49](https://github.com/nus-mtp/cs-modify/pull/49)

## Week 10
### As a team
* Plan list of features for sprint 6

### Individual
* Commit <code>[ffbc3a3](https://github.com/nus-mtp/cs-modify/commit/ffbc3a33db49860069208eed987c4c363d416593)</code>: Implemented backend code for getting overlapping modules in specified ay-sem for specified module (This also fixes issue [#59](https://github.com/nus-mtp/cs-modify/issues/59))
* Fixes Issues [#42](https://github.com/nus-mtp/cs-modify/issues/42) and [#57](https://github.com/nus-mtp/cs-modify/issues/57) via Pull Request [#75](https://github.com/nus-mtp/cs-modify/pull/75)

## Week 11
### As a team
* Plan list of features for sprint 7

### Individual
* Backend code for editing prerequisite and preclusions via Pull Request [#84](https://github.com/nus-mtp/cs-modify/pull/84)
* Backend code to satisfy issue [#78](https://github.com/nus-mtp/cs-modify/issues/78) via Pull Request [#90](https://github.com/nus-mtp/cs-modify/pull/90)

## Week 12
### As a team
* Plan list of features for sprint 8
* Settled all pull requests

### Individual
* Created the SUS Survey
* Tested application with ZAP
* Created the draft for the security report

## Week 13
### As a team
* Project Documentation

### Individual
* Created video for STEPS and project website
* Completed Security Evaluation Report