Welcome to EMPHATIC!

All things related to the EMPHATIC software ([emphaticsoft](https://github.com/EMPHATICSoft/emphaticsoft)) can be found on this wiki.

One of the first things you will need to do is get [Computing Access](https://github.com/EMPHATICSoft/emphaticsoft/wiki/Computing-Access). 
You should also join the [EMPHATIC Slack](https://github.com/EMPHATICSoft/emphaticsoft/wiki/Slack).

For details about running on the grid see [EMPHATIC Production](https://github.com/EMPHATICSoft/emphaticsoft/wiki/Production).

Want to use an art Service?  If you need to use the ChannelMap, Geometry, MagneticField or RunHistory, then here's what you need to do in your code (an example):

`art::ServiceHandle<runhist::RunHistoryService> rhs;`
`auto rh = rhs->RunHist(); // get a pointer to the actual RunHistory object`
`// now do something useful`
`std::cout << "Using " << rh->GeoFile() << " for the Geometry GDML file for run " << rh->Run() << std::endl;`

