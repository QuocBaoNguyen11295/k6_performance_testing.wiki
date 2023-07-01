Welcome to the k6_performance_testing wiki!

### Structure of the script
`
> <Project name>
> > helper
> > > requests.js (Contain all common functions. It will help us to maintain the functionality if there are some changes in requests)
> > test_scripts (Contain all scenarios of performance testing)
> > > load_test.js (Call the functions which are defined in requests.js and define the VUs, duration for load test) 
> > > stress_test.js (Call the functions which are defined in requests.js and define the VUs, duration for stress test) 
> > > spike_test.js (Call the functions which are defined in requests.js and define the VUs, duration for spike test) 
> > > .. etc ..
`
### Setup in Github Actions
`
Secrets variables: see in Settings, there is an API Token taken from K6 Cloud
CI/CD for this one will export the html reporter after all the pipeline running completely
`