# Work Log for [@xaterz](https://github.com/nus-mtp/cs-modify/commits/master?author=xaterz)

***

## Week 2
**Tuesday:**
### As a team
* Interview Prof Ooi to learn more about the project scope and requirements
* Brainstorm and come up with list of software requirements (user stories)

**Wednesday:**
### As a team
* Meet Prof Ooi to review software requirements
* Refine some of the software requirements

***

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

***

## Week 4
**Tuesday:**
### As a team
* Discuss and refine some of the user requirements
* Discuss and refine some parts of the UI

**Wednesday:**
### As a team
* Discuss and come up with architecture diagram v1

### Individual
* Discuss and come up wth schema/ER v1

***

## Week 5
### As a team
* Project setup (Travis, Heroku, Database)

### Individual
* Set up database connection and functions to retrieve data from database into backend controller 
    * Refer to commit [6e92253](https://github.com/nus-mtp/cs-modify/commit/6e922538017bb9d94c696f7843d877ad4f7c26fd)
* Created basic template to display list of modules retrieved from database     
    * Refer to commit [6e92253](https://github.com/nus-mtp/cs-modify/commit/6e922538017bb9d94c696f7843d877ad4f7c26fd)
* Implemented adding and deleting of new module
    * Refer to commit [6e92253](https://github.com/nus-mtp/cs-modify/commit/6e922538017bb9d94c696f7843d877ad4f7c26fd)
* Implemented backend functions and basic template for View Module page (viewing of a single module) 
    * Refer to commit [861afb0](https://github.com/nus-mtp/cs-modify/commit/861afb0b3f063b9cfbdd513ba1e59229d96fbf56)
* Implemented backend functions and basic template for Fixed Module Mounting page (mountings in current AY-Sems)
    * Refer to commit [aba64b1](https://github.com/nus-mtp/cs-modify/commit/aba64b1d95885a1a729ff3d061026e47905875c)
* Implemented backend functions and basic template for Tentative Module Mounting page (mountings in other AY-Sems)
    * Refer to commit [f1ac8e9](https://github.com/nus-mtp/cs-modify/commit/f1ac8e99ae5918cf46a932c24cedf49dcb18347c)
* Created unit tests for database operations
    * Refer to commit [6b6eccf](https://github.com/nus-mtp/cs-modify/commit/6b6eccf4e9f4b18cde8df17eb3483ee30b60bad3)

***

## Week 6
### As a team
* Plan list of features for sprint 2
* Did group code review

### Individual
Refer to [Pull Request #7](https://github.com/nus-mtp/cs-modify/pull/7):
* Implemented error-catching for duplicate module codes when adding new module
    * Refer to commit [dc28e97](https://github.com/nus-mtp/cs-modify/commit/dc28e97bf7ba2c1c856fcc690502a4156980cb67)
* Implemented backend functions to load mounting status for every module (mounted, unmounted, or not mounted)
    * For Fixed Module Mounting page (mounting in current AY-Sems)
        * Refer to commit [4831e6c](https://github.com/nus-mtp/cs-modify/commit/4831e6c6815b0aed7677aab76d3f78e896598a45), [baead24](https://github.com/nus-mtp/cs-modify/commit/baead2463e74c33b06c001e93a694229999851d7), [c12e65b](https://github.com/nus-mtp/cs-modify/commit/c12e65b371ca4fdbe49dd8572314258c851ba60d)
    * For Tentative Module Mounting page (mounting in other AY-Sems)
        * Refer to commit [f769f2f](https://github.com/nus-mtp/cs-modify/commit/f769f2f3dcd528e3bfed7a3c00a6f87e83ee446d), [cd71fef](https://github.com/nus-mtp/cs-modify/commit/cd71fef863193bff5bcf2bb0d0bbc58f0c0ca9dc)
    * For Module View pages (module overview and module view in an AY-Sem)
        * Refer to commit [ed5866f](https://github.com/nus-mtp/cs-modify/commit/ed5866facc678e9010fc17d5de53577bb9df4346d), [88cb792](https://github.com/nus-mtp/cs-modify/commit/88cb7921973634c76080c8c0ff22d4761a38ceab)
* Implemented backend functions and basic UI template for Edit Module pages
    * Edit General Info (name, description, MC)
        * Refer to commit [b28c544](https://github.com/nus-mtp/cs-modify/commit/b28c54486f526e180d0a7406313c102760aa8a06)
    * Edit Specific Info (mounting and quota for an AY-Sem)
        * Refer to commit [3c6e996](https://github.com/nus-mtp/cs-modify/commit/3c6e9961c133766e6c73da104c3a6345ad733aa1)

***

## Week 7
### As a team
* Plan list of features for sprint 3

### Individual
Refer to [Pull Request #14](https://github.com/nus-mtp/cs-modify/pull/14):
* Implemented backend functions and UI for Modified Modules page
    * Modules with modified quota
        * Refer to commit [541c753](https://github.com/nus-mtp/cs-modify/commit/541c7532e97add7147d20b7e54f1dda07a74f9ff), [ca46129](https://github.com/nus-mtp/cs-modify/commit/ca461292fc963b5d2c7862a756e5635543193c44)
    * Modules with modified mounting
        * Refer to commit [47a11a9](https://github.com/nus-mtp/cs-modify/commit/47a11a9ac0a32bdd2e827c29c60a1fdd6889bdd0)
    * Modules with modified details (name, description, MC)
        * Refer to commit [33227f1](https://github.com/nus-mtp/cs-modify/commit/33227f149faf3d3f53efeab5ae1923eb01df0a47)
    * Overview of modified modules (which modules have been modified, and what has been modified)
        * Refer to commit [0f08ea2](https://github.com/nus-mtp/cs-modify/commit/0f08ea2f000c0831e8ee4fc526df7122cb4b8f4e)
* Implemented backend functions for restoring modules that have been modified
    * Restore quota
        * Refer to commit [540ef24](https://github.com/nus-mtp/cs-modify/commit/540ef24485432d33b7ed93e1e7c81ddee14b1f21), 
    * Restore mounting
        * Refer to commit [c317314](https://github.com/nus-mtp/cs-modify/commit/c317314dd544d24f44d629702a23ff498194c17c)
    * Restore details (name, description, MC)
        * Refer to commit [5012d8b](https://github.com/nus-mtp/cs-modify/commit/5012d8bcb2283bb3c47ca42f8fff8650ad4cfe8c)
* Fixed bug ([Issue #11](https://github.com/nus-mtp/cs-modify/issues/11)) where new modules appear in Fixed Module Mounting
    * Refer to commit [ba479fc](https://github.com/nus-mtp/cs-modify/commit/ba479fce5cbae3e41a28917d95765fd39a930643)
* Change outcome messages to be displayed as pop-ups and handled by javascript (instead of sessions)
    * Refer to commit [d43b9d3](https://github.com/nus-mtp/cs-modify/commit/d43b9d3377c7c2330ee1a8d012d370608b337ae8)

***

## Week 8
### As a team
* Plan list of features for sprint 4

### Individual
Refer to [Pull Request #17](https://github.com/nus-mtp/cs-modify/pull/17):
* Implemented backend functions and UI for 'Modules Taken Prior To Others' page
    * List of pairs of modules where Module A is taken prior to Module B
        * Refer to commit [8f1b1e8](https://github.com/nus-mtp/cs-modify/commit/8f1b1e8bed377ab61b51d0e28a9443f13934daf6), [d21be08](https://github.com/nus-mtp/cs-modify/commit/d21be08f8b84b8c5031086d4ba7937113e7b0fa2)
    * Query the number of students that took Module A prior to Module B in a target AY-Sem
        * Refer to commit [3d545e4](https://github.com/nus-mtp/cs-modify/commit/3d545e45b7d5211c5cd558c521357cc17c94091c6), [f903767](https://github.com/nus-mtp/cs-modify/commit/f9037670770d8b3027b9b6329bce52c4a5cfc78f)
* Added module name display to Modifed Modules page and 'Modules Taken Prior To Others' page
    * Refer to commit [27d1391](https://github.com/nus-mtp/cs-modify/commit/27d13919a6b46295279e152c62c8a455aa0f6535), [af4bab0](https://github.com/nus-mtp/cs-modify/commit/af4bab0907b321c228ed618024f4098de3c49e75), [5ac05c0](https://github.com/nus-mtp/cs-modify/commit/5ac05c08266e985d3830594b869028c0b7489703)

Refer to [Pull Request #21](https://github.com/nus-mtp/cs-modify/pull/21):
* Fixed several backend issues to sync with UI changes in Modified Modules page

***

## Week 9
### As a team
* Plan list of features for sprint 5

### Individual
Refer to [Pull Request #31](https://github.com/nus-mtp/cs-modify/pull/31):
* Implemented various fixes and refinements for the view module and edit module pages
    * Fixed [Issue #18](https://github.com/nus-mtp/cs-modify/issues/18) by changing Edit Module pages to use GET method instead of POST
        * Refer to commit [cea169b](https://github.com/nus-mtp/cs-modify/commit/cea169b8ba5fb7de1b9e6326cc1ba2a0523fe765)
    * Fixed [Issue #20](https://github.com/nus-mtp/cs-modify/issues/20) and [Issue #40](https://github.com/nus-mtp/cs-modify/issues/40) by adding URL input validation for both View Module and Edit Module pages (can catch invalid module codes and AY-Sems)
        * Refer to commit [d3a8a4e](https://github.com/nus-mtp/cs-modify/commit/d3a8a4e8a562f0ba44c44c23c58066f176add414), [0274d77](https://github.com/nus-mtp/cs-modify/commit/0274d77a4c2dcc334923557dad1406c55dc175a9)
    * Other minor fixes and refinements (added new buttons, edited forms and headers)

Refer to [Pull Request #50](https://github.com/nus-mtp/cs-modify/pull/50):
* Implemented bar and pie charts to visualise student enrollment statistics 
    * For Student Enrollment page (overall student enrollment)
        * Refer to commit [e7a2671](https://github.com/nus-mtp/cs-modify/pull/50/commits/e7a267185494dfe474ed7f4b65b956603f3c3370), [a8cee41](https://github.com/nus-mtp/cs-modify/pull/50/commits/a8cee41c587e12c105e2dd696c3d43dae8fd1521)
    * For Module View in an AY-Sem page (student enrollment for a target module and AY-Sem)
        * Refer to commit [b0b60cf](https://github.com/nus-mtp/cs-modify/pull/50/commits/b0b60cfbef76f29b86bf98619f36603bc6646184), [e781c46](https://github.com/nus-mtp/cs-modify/pull/50/commits/e781c46e61f244526569deb55fdbbfe86ae6aec7)
* Implemented bar chart in Module Overview page to visualise the quota and demand for a module in each AY-Sem
    * Refer to commit [d6916c4](https://github.com/nus-mtp/cs-modify/pull/50/commits/d6916c4d2ed31abdef5a569db3539bcd22761b39)

Other changes:
* Fixed [Issue #43](https://github.com/nus-mtp/cs-modify/issues/43). Modified Module Details for a target module now shows all the original details and modified details
    * Refer to commit [4033b9d](https://github.com/nus-mtp/cs-modify/commit/4033b9d0c2a92352afc35c4d8be67fb5a0e5ce6c), [a9db116](https://github.com/nus-mtp/cs-modify/commit/a9db1162a46ba20ebe94436b78b8397e35c8d990)
* Fixed [Issue #47](https://github.com/nus-mtp/cs-modify/issues/47). 404 page is now rendered when the URL of Modified Modules page contains an invalid module code or modify type 
    * Refer to commit [55064a8](https://github.com/nus-mtp/cs-modify/commit/55064a894ab279db01eb18c851d88962aa3dd5a2)

***

## Week 10
### As a team
* Plan list of final features/to-dos for sprint 6

### Individual
Refer to [Pull Request #76](https://github.com/nus-mtp/cs-modify/pull/76):
* Fixed [Issue #66](https://github.com/nus-mtp/cs-modify/issues/66), [#69](https://github.com/nus-mtp/cs-modify/issues/69), [#71](https://github.com/nus-mtp/cs-modify/issues/71) for all pages with GET inputs. Any URL with invalid or missing inputs will return 404 page instead of crashing the app.
    * Refer to commit [e44ba42](https://github.com/nus-mtp/cs-modify/pull/76/commits/e44ba420de7bd124cadf6aa987e7a59e1251c32a), [a196d8b](https://github.com/nus-mtp/cs-modify/pull/76/commits/a196d8b741fcb1865bc41dce18f70dd9201e9595), [c320c93](https://github.com/nus-mtp/cs-modify/pull/76/commits/c320c937a2439384e42be476112e999c78d9eef5), [0d9a274](https://github.com/nus-mtp/cs-modify/pull/76/commits/0d9a2745aca1c7cdb7dc458ea2c2bd95603c7967), [f791a52](https://github.com/nus-mtp/cs-modify/pull/76/commits/f791a52d9846c5093165f1ac59252b3adef0ee3d)
* Implemented POST validation for some pages (edit, restore, internship and non-overlap)
    * Refer to commit [bad59be](https://github.com/nus-mtp/cs-modify/pull/76/commits/bad59be942ed733333e5e3926ee8255410a5e54c), [45d9c17](https://github.com/nus-mtp/cs-modify/pull/76/commits/45d9c171fb3abcde1fd5cf140ff383d6a008cb25), [e6075d8](https://github.com/nus-mtp/cs-modify/pull/76/commits/e6075d8ceb390be45aa181fd40989aedb38cf5a7)

***
