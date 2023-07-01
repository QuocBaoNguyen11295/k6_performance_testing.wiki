Welcome to the k6_performance_testing wiki!

### Structure of the script
<img width="232" alt="image" src="https://github.com/QuocBaoNguyen11295/k6_performance_testing/assets/98540081/69096ef8-a215-4eaf-b659-e8059d919e3d">

`
* helper: Contain all common functions for requests
* test_scripts: Contain the scenarios of performance testing, one scenario is one type of performance testing
`
### Setup in Github Actions

* Secrets variables: see in Settings, there is an API Token taken from K6 Cloud
* CI/CD for this one will export the html reporter after all the pipeline running completely
`