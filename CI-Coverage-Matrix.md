TODO 
* fill out blanks
* link to PAT 

| Use Case | Platform | Rails dev environment | Rails test environment | Rails production environment | Resque or Delayed Job? | CI Coverage | Notes |
|-|-|-|-|-|-|-|-|
| PAT local server | OSX | | | | | Travis | for CI, RUBY_ENV defined as local-test and test - should this be RAILS_ENV? |
| PAT AWS | OSX | | | | | || |
| PAT local server | Ubuntu (necessary?) ||| | | Travis | RUBY_ENV test & local-test  - are these supposed to be RAILS_ENV? |
| PAT AWS | Ubuntu (necessary?) ||| | | |  |
| PAT local server | Windows | | | | ? test | Appveyor | |
| PAT local server | Windows | | | | ? test | Appveyor | |
| Docker | AWS | | docker-test (per docker-compose.yml env variable) | | CircleCI - (!!) this does not appear to test Resque / Docker integration | |
| Docker | HPC | | docker-test (per docker-compose.yml env variable) | | CircleCI - (!!) this does not appear to test Resque / Docker integration | |
 

