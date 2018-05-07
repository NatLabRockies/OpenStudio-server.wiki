

| Use Case | Platform | RAILS_ENV | Resque or Delayed Job? | CI Coverage |
|-|-|-|-|-|
| PAT local server | OSX | ? RUBY_ENV test & local-test | ? test together ? | Travis |
| PAT local server | Ubuntu (necessary?) | ? RUBY_ENV test & local-test  - are these supposed to be RAILS_ENV ? | Travis |
| PAT local server | Windows | ? test | Appveyor |
| Docker - subdivide this? | Agnostic | docker-test (per docker-compose.yml env variable) | CircleCI - (!!) this does not appear to test Resque / Docker integration | 

