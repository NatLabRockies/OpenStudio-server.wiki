TODO 
* fill out matrix
* additional details:
  * how compiled into PAT (including ENV config)
* CI "integration" vs "unit" tests 
* Add OpenStudio Analysis Spreadsheet use case

  
| Use Case | Platform | related Rails environment(s) | CI Coverage | Notes |
|-|-|-|-|-|
| PAT local server | OSX | | Travis | for CI, RUBY_ENV defined as local-test and test - should this be RAILS_ENV? |
| PAT AWS | OSX | | | |
| PAT local server | Ubuntu (necessary?) | | Travis | RUBY_ENV test & local-test  - are these supposed to be RAILS_ENV? |
| PAT AWS | Ubuntu (necessary?) ||| | | |  |
| PAT local server | Windows | | Appveyor | |
| PAT local server | Windows | | Appveyor | |
| Docker | AWS | docker-test (per docker-compose.yml env variable) | CircleCI - (!!) this does not appear to test Resque / Docker integration | |
| Docker | HPC | |  | | 
 

