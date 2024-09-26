# Web-Based Event Display
webDisplay.fcl draws a 3D picture of the detector in your browser that you can rotate in real time.  This should be a good way to debug our algorithms and make impressive pictures of our data.

[[images/webDisplayFocusMode.png | New!  Focus mode]]

[[images/webDisplayBetaDemo.png | Web-based event display]]

## Usage
1. Log in to an emphaticgpvm with a **special ssh flag**: `ssh -L 3490:localhost:3490 emphaticgpvm03.fnal.gov`
2. Set up to develop emphaticsoft normally.  You'll forward port 3490 through the SL7 container since you're already on this branch.
3. Find a file you want to read.  It must have **SSD LineSegments** from the MakeSSDClusters module since that's all the event display shows.
4. Start the "web server" ART job: `art -c webDisplay.fcl <yourFile.root>`
5. Open a web browser **on your desktop**.  Type into the URL bar: `localhost:3490`
6. The browser make take a few seconds to load the first event.  Then you should see a black screen with teal lines and some blue and red shapes:
  - Teal lines are SSD LineSegments
  - Red shapes are the magnet and the target
  - Blue shapes are the outlines of SSD sensors
7. How to interact with the browser:
  - Left click and drag to change your viewing angle
  - Mouse over an object to show text information about it in the top left corner and highlight it
  - **New**: Double click any object to focus on it
    - Camera moves to near that object.  Better than a zoom!
    - Camera rotates around the point you clicked
  - To reset the camera, reload the web page
  - Notice the buttons on the right:
    - "Next Event" does what it says
    - **New**: "Goto" skips to any event in the file.  Use this to go to a previous event or view a particular event that the framework printing warnings about.
    - **New**: 3 preset camera angles.  I find "X-Z view" the most useful.  These could work as 2D views of the spectrometer.
    - **New**: "Reference Person": draw a person in a suit to-scale to demonstrate the small size of our experiment
[[images/webDisplay_dataWithReferencePerson.png | Viewing data with the reference person]]
  - Other camera controls:
    - Right click and drag to change your viewing position in the plane you're viewing from
    - Scroll to zoom in or out

[[images/webDisplayBeta_crazyParticles.png | Example of multiple MC particles]]

My event display workflow often looks like this:
- (Re)set camera to X-Z view to see an overview of the spectrometer.
- See an interesting interaction!  Double click on something near it to focus.
- Rotate the camera a bit to see e.g. where interaction skims the magnet.
- "Next Event" and start over

## Supported Platforms:
- Your laptop (front end):
  - TODO: Confirm Chrome on OS X
  - Chrome on Ubuntu 24
  - Firefox on Ubuntu 24

## Customization
This version of the web display comes with two minimal-code customization features:
- custom color codes and object names
- extra geometry volumes

### Custom Color Codes

[[images/webDisplayCustomColors.png | Web display with custom colors]]

You can color-code any MC track or LineSegment in the event display from your ART reconstruction code.  You can also attach a short text comment that displays when you mouse over that object.

Example: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/userHighlightInFileExample.fcl]

- Pick an ART module that will add a new data product and `Assns<PROD, evd::UserHighlight>`
  - If you're reconstructing `rb::LineSegment`s in `NewLineSegProducer_module.cc` for example, then you can highlight problematic `LineSegment`s directly in that module!
  - You can write your own module to add color-coding after the fact. Copy `EventDisplay/WebDisplay/UserHighlightExample_module.cc` to get started.
- Add some ART code to your module's constructor:
```
produces<std::vector<evd::UserHighlight>>();
produces<art::Assns<evd::UserHighlight, sim::Particle>>();
```
- In `produce(art::Event& e)`:
  - Add containers for the new objects:
```
auto highlightCol = std::make_unique<std::vector<evd::UserHighlight>>();
auto partToHighlight = std::make_unique<art::Assns<evd::UserHighlight, sim::Particle>>();
```
  - Add an `art::PtrMaker<PROD>` and an `art::PtrMaker<evd::UserHighlight>` as done here: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/UserHighlightExample_module.cc#L80C3-L81C92]
  - When you find an object you want to color-code:
    - Create an `evd::UserHiglight` with a hex code for a color of your choice and text you want to display
    - Add to an `Assns<PROD, evd:::UserHighlight>` like this: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/UserHighlightExample_module.cc#L93]
  - At the end of `produce()`, make sure to `put()` your new `std::vector<evd::UserHighlight>` and `art::Assns<PROD, evd::UserHighlight>` into the `art::Event`.
- If this isn't working, investigate `assnsMap.json` which is created here: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/WebDisplay_module.cc#L555C16-L555C29]

### Extra Geometry Volumes
You can ask the web display to show any `physvol` in the GDML file by just editing `webDisplay.fcl`.  This might be useful for debugging the phase 2 geometry with the event display by adding the horn.

[[images/webDisplayCustomGeometry.png | Web display with ARICH and calorimeter]]

Example: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/webDisplay_testExtraVolumes.fcl#L24]

- You need to fill in `extraGeometryNodes` in `webDisplay.fcl` under the `webDisplay` module's configuration
- Use the `physvol` names from the GDML file.  You'll know you're using the right name if it ends with `phys`.

### Other Cool Features
Check out these FHICL files that combine the web-based event display with ART features to make our lives easier.  They are all maintained in `EventDisplay/WebDisplay` and should be installed in `fcl` when you build emhaticsoft.
- `webDisplay_from_raw.fcl`: event display of raw data that reconstructs raw files on demand
- `webDisplay_from_raw_if_HasLineSegs.fcl` and `HasLineSegs_module.cc`: use an ART `EDFilter` to reconstruct the on demand and show it in the event display **only if it has LineSegments** to see.  Skips events with no LineSegments automatically!
- `webDisplay_from_raw_mc.fcl`: Same as `webDisplay_from_raw.fcl`, but it works on simulation files instead of data files
- `webDisplay_testExtraVolumes.fcl`: Demonstrates how to visualize where the ARICH and the calorimeter are using the "Extra Geometry Volumes" feature.  Might be useful for visualizing the NuMI horn for phase 2 one day.
- `userHighlightInFileExample.fcl` and `UserHighlight.cxx`: Demonstrates how to color-code `sim::Particles` in the web display with the particle selection logic in ART!  No changes to the web display needed!  Might be very powerful as an optional feature of some of our reconstruction modules.

## How to Add a Data Product
Instructions to add e.g. `rb::Track` or ARICH "hits" to the web-based event display.

### Data Format
- **First**, decide what your data product should look like.  Choose one of the simple shapes at [https://threejs.org/manual/#en/primitives].  Perhaps a `THREE.Line` for a `rb::Track` or a `THREE.Box` for an ARICH "hit".
- Decide the minimum unit of information you need to draw one of these objects.  Write it as a JSON object with that information.  I like to put the object format in the comments of the WebDisplay code like this: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/webDisplay_v2.html#L250]
- Add support for highlighting your data product
  - Add the .h file for your data product to [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/classes.h]
  - Add a new `art:Assns<evd::UserHighlight, PROD, void>` and `art::Wrapper<art::Assns<evd::UserHighlight, PROD, void>>` line to [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/classes_def.xml]

### c++ side (back end)
Example: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/WebDisplay_module.cc#L528]

- Add code to `EventDisplay/WebDisplay/WebDisplay_module.cc` in the `analyze(const art::Event& e)` function.
- Call `evdApp.add()` with:
  - A file name that will contain an array of your Javascript objects.  This must match a `fetch()` call in the Javascript code below.
  - Always pass `web::Request::Method::GET` for the HTTP method that will provide your data product information
  - A `WebHelper<PROD>()` where you fill in `PROD` with the name of the data product you want to draw e.g. `rb::Track`.
> `WebHelper<>` is here to make most of our lives easier most of the time.  It gets your data product from the ART event, fills in information for color-coding, and formats your JSON message for you.  You are free to do much more complicated things though by not using `WebHelper<>` at all and using `web::App`'s interface directly.  See the geometry uploader for an example and the header at `EventDisplay/WebDisplay/web/App.h`.
  - Fill in the `WebHelper<PROD>()` with a _lambda function_ that takes a `std::vector<PROD>` and returns a `nlohmann::json`.  `nlohmann::json` works like a map of mixed object types.  I strongly encourage us to stick to sending only `nlohmann::json::array`s of JSON objects to keep the web display relatively simple.
- Recompile emphaticsoft and fix any bugs the compiler finds.  That's it for the c++ side!

### Javascript side (front end)
Example: https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/webDisplay_v2.html#L255

The Javascript "front end" is a bit uglier because I'm not very good at Javascript yet.  Fortunately for us physicists, Javascript still looks a bit like c++!  You should "only" have to add a function to `class EventLoader` and then call it with the keyword `await`.  The `await` part is a complicated story.  I recommend you just copy what I did for another data product.

- Add a function to `class EventLoader`.  It should be labelled as `async` and return a Javascript `Promise`.  I recommend you take exactly 1 parameter: an array that will contain `THREE.Object3D` objects that will eventually be added to the scene.
- In your new function, GET the JSON file you created on the c++ side and use it to add stuff to that list.  The easiest way I've found to do that so far is:
```
fetch("someFileName.json").then(function (response) {
  return response.json().then(function (listOfPRODs) {
    for(const prod of listOfPRODs) {
      //TODO: Create THREE.js objects here and put them in that array you passed as the sole argument to your new function
    }
  }
});
```
> Make sure to give your THREE.js objects a `THREE.Material`.  Otherwise, they'll be invisible and you'll be confused like me!
> The `name` parameter of your objects is the text that gets displayed when you mouse over an object
- Please be sure to set `userData.ProductID` and `userData.key` so that the custom color-coding system works.  Their values should be `prod.Ptr.id` and `prod.Ptr.key` in your JSON file.  These values get inserted automatically by `WebHelper<>` on the c++ side.
- Call your new function in `EventLoader.requestNewEvent()` like this: [https://github.com/EMPHATICSoft/emphaticsoft/blob/d023591cf1adc4870ceb020e3da34fe718f9dad9/EventDisplay/WebDisplay/webDisplay_v2.html#L343]
  - `await` makes sure your new `THREE.Object3D`s are ready before adding them to the `THREE.Scene`.  Just trust me on this one...
  - Pass `nextEventObjects` as the array that your `THREE.Object3D`s will be added to in your new function.  Everything in this array will be checked against the `assnsMap.json` and `add()`ed to the scene later for you.
- That's it!  Now if you're like me, you'll have some Javascript debugging to do.  [https://threejs.org/manual/en/prerequisites.html] and the Mozilla Developer Network were very helpful when I was learning this stuff!

## Debugging
The challenge with using a web-based event display is that we now have to debug two different programs in two different languages talking to each other when things go wrong!  I'm going to leave the c++ debugging to you and focus on tools to debug the Javascript side.

Javascript is an interpretted language like python.  So it might keep running even if something goes wrong.  It does print messages if something goes wrong to the "console".  But you need special tools to see that console!

- In Chrome, open the menu at the top right of your web browser window.  It looks like three vertical dots as of September 2024 on Ubuntu 24.  Look for "More Tools" -> "Developer Tools".  I have to scroll down the menu by moving my mouse to the bottom of the window and waiting to see this on some screens.
- If you click on that button, your web browser will split into two windows.  The one on the right is new.  I'm going to call it the developer window.
[[ images/chromeDeveloperTools.png | Chrome Developer Tools ]]
- The developer window has two tabs that I find useful at the top:
  - "Console": where error messages and the Javascript version of `std::cout` go
  - "Network": Summarizes file transfers from c++ to your browser.  I have to click a sideways arrow to see this on some screens.
- When I think the web display is stuck, the first place I look is always the Javascript console.  Are there any red messages?  These are like compiler errors or exceptions in c++.  They need to be fixed and will probably stop the program!  Though I have seen the next event load correctly after an error message before.
- If a console error talks about a failed "fetch", a bad JSON parse, or is stuck without red messages, then check the Network tab.
  - There should be a list of files at the bottom of this tab.  You have to **reload the page** to populate it sometimes.
  - Each file can be clicked on to see its loading status and content.  If it's a JSON file, Chrome may even try to pretty-print it for you.
  - If a file just hangs forever in the "pending" state without loading, there might be a problem in `EventDisplay/WebDisplay/web/App.h` on the c++ side.  One of the things `web::App<>` does is tell Chrome exactly how many characters your JSON files contain when it sends them.  And most browsers will wait for that many characters... forever.  Unfortunately, `web::App<>` was written by me, so it probably still contains bugs.
[[ images/chromeNetworkTab.png | Chrome Network Debugging ]]

## Design Issues
Things that e.g. the spokesperson might have to worry about if Fermilab decides we can't serve web applications over ssh one day

- The web-based event display sends HTTP (not HTTPS) over a port forwarded by ssh.  I'm relying on ssh to encrypt our traffic.  So you effectively have to log in with kerberos to run our event display.
- It communicates over a certain port I picked that's not the main HTTP port.  We can change that port from the .fcl files we use.  We might need to have each user pick a unique port if our experiment gets big enough.  Probably not hard to do as an environment variable or a `.bash_profile` script.
- `WebDisplay_module.cc` acts as a badly-written "web server".  Really, the web server stuff is isolated in the `EventDisplay/WebDisplay/web` directory now.  If we're worried the wider world will see our event display on an external web page someday, we should either use a "web framework" or rewrite `WebDisplay_module.cc` to act as a "CGI script" to a real web server like Apache on NGINX.  I think we'd just have to response to requests on STDIN and reply on STDOUT which seems doable even from within ART.  The thing I'm not sure of is whether we'd have to start a new ART job and e.g. reload the geometry service for every event.
- The "front end" and "back end" are completely separate code now.  The front end lives entirely in `webDisplay_v2.html`.  This gives us the freedom to rewrite the backend as a CGI script or to read CAF files instead of (in addition to?) ART files.  Or write a Gallery alternative backend that runs on people's local desktops in a container.

## Version 3?
I think the web display is pretty full-featured and likely to be fairly future-proof at this point.  But I can think of some more features that might make debugging easier with a bit of work from an experienced developer.  Some of them seem like fairly easy upgrades to make.  I want to prioritize not making the user interface much more complex than the version I released in September 2024 though.

- Looking for **volunteers** to add `Track`, `TrackSegment`, and ARICH "hits" to the web display.  I want volunteers to learn how to do this so that we have multiple people on the experiment who can work on the event display in a pinch!
- Figure out how to show events as they come in from the DAQ while we're running.  Critical if we're ever going to use this in the control room!  Challenging because web pages are written so that the browser makes requests rather than receiving them.  I suspect that the easiest way is to have `webDisplay_v2.html` also monitor the DAQ for some message.
- Add raw digit information
  - Display a 2D histogram of the SSDs when clicked on ("focused")
  - Same for ARICH
- Show provenance information for focused objects
  - FHICL ParameterSet that created e.g. a sim::Particle.  All we need is a function when an object is focused to look up its `userData.ProductID` and a handler in `WebDisplay::analyze()` that calls the right ART function with that ProductID.
  - A network graph that shows the `Assns<>` between any objects.  This would let us do things like backtrack a `rb::Track` through `rb::TrackSegment` and `rb::LineSegment` all the way to `sim::Particle` if we were diligent with making `Assns<>`.  All we need is ProductID and `art::Ptr<>::key` which are already in the event display.  We'd probably need a c++ function with all of the `Assns<>` we want to loop over hard-coded.  This graph could highlight objects in 3D as they're moused over on the graph.  But this is a low priority because EMPHATIC doesn't seem to use `Assns<>` right now, maybe to make our output files more compact.
- Detector status information for focused objects
  - Add a beam pipe that shows beam settings when focused
  - Say something about the magnetic field when magnet is focused
  - Show a picture of the target from the elog when the target is focused
  - Show elog entry when the "Reference Person" is focused?
- Show when detectors are off or have no (digitized?) data for a given event: texture with a checkerboard pattern.  We could also signal thing like data products with "?" for size and missing data products for example.  Might make debugging easier for me.
- Make it easier to add new dataproducts to the front end.  Perhaps an `EventLoader.add()` function that takes a callback that operates on one JSON object at a time?  This would remove the need for reconstruction developers to deal with `fetch()` and `await`.
- Network graph of MC particles?  We'd need to choose a Javascript network graphing library which is harder than I'd hoped.  We'd also need to add something like parent GEANT ID to the JSON schema for `sim::Particle`.  Not too hard once we have the graphing library?  Seems more useful for a tracking calorimeter like NOvA or MINERvA than a spectrometer like EMPHATIC at the moment.
- `reconfigure()`?  I think we _could_ get the old ART `reconfigure()` function back:
  - Write a new base class that _all_ EMPHATIC modules will derive from: `class Reconfigurable`.  Rewrite or use `sed` to make all of our modules derive from it.  It has one required virtual member function: `reconfigure(const fhicl::ParameterSet& p)` that changes internal parameters.  Rewrite modules' constructors to just call `reconfigure()` so that `reconfigure()` supports all features our current modules do.
  - I'm pretty sure the web-based event display can already rerun reconstruction live.  Just "Goto" the event you're already viewing.  Now imagine calling `reconfigure()` for `SSDClusterMaker` and then reloading the event in a .fcl file that runs `SSDClusterMaker` right before `WebDisplay`.
  - Add to `EvtDisplayNavigator` a function that gets the `art::Worker`s at job start.  Try to `dynamic_cast<emph::Reconfigurable>(worker)`.  If it works, save that `worker` pointer for later.  If it doesn't, that particular module just doesn't show up in the `reconfigure()` menu.
  - Make a `reconfigure()` menu.  Either in the web display itself or in a separate program that could be shown on another screen.  I think something like an HTML `TextArea` is all we'd need to edit the FHICL::ParameterSet from the front end.  We'd need to spend a few hours designing and debugging a protocol for this interaction.  When the user "commits" a new ParameterSet configuration, `EvtDisplayNagivator` calls `reconfigure()` on the affected modules then tells the framework to loop back to the event it just processed.
- User-defined cubes without changing `WebDisplay_module.cc`.  I see this as the ultimate future-proofing step against new detector systems in some far-future EMPHATIC run or another experiment that borrowed our event display code.
  - ART at least at one time supported "Tool" plugins that aren't a module.  This is a way to get new c++ code into an existing module.
  - Write a "Tool" format for WebDisplay that returns an array of cube positions, colors, and names.
  - I could imagine using this to debug some calorimeter upgrade long after the original developer of the web-based event display is gone and we've lost institutional knowledge about how to update the Javascript side.  A good future-proofing tool!
  - We don't even have to be limited to cubes.  Perhaps call it the "UserDigitTool" and let it use any geometry shape from our GDML file!  **Make sure cubes are an easy-to-use default** though.  The geometry shape use case would involve calling some extra function or a more complicated overload of a basic function.
  - The Javascript side will know how to read "UserDigits" in a simple format.  The "UserDigitTool" will do the formatting for you given say a std::string, an int for color, and a TVector3.  The front end and back end will both support any number of "UserDigitTool" instances with different names.

[[images/webDisplayImprovedMagnetGeometry.png | GDML magnet geometry from the web display]]
