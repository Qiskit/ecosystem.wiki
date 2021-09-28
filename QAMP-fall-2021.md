TODOs for QAMP fall 2021:
* ps for tests dev and main
* ps for styles check
* ps for coverage
* crud for database
  * add repo
  * move repo to other tier
  * get all repos
  * add version of terra to repo
* ci:
  * submission workflow:
    * submit
    * ci triggers tests (test, style, coverage)
    * if everything is good
      * add to db
      * create PR with changes
    * if something goes wrong
      * comment in submission tests logs and reson
  * comment workflow
    * check for specific comment command /recheck
    * ci triggers tests (test, style, coverage)
    * if everything is good
      * add to db
      * update PR with changes
    * if something goes wrong
      * comment in submission tests logs and reson
  * weekly checks:
    * get all repos
    * for each repo
      * ci triggers tests (test, style, coverage)
      * if good and we have new version of terra 
         * create PR with updated version in DB
      * if something went wrong
         * create an issue with name of project and logs of failure
         * remove from member to candidate tier