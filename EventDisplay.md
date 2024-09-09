# Web-based Event Display
webDisplay.fcl draws a 3D picture of the detector in your browser that you can rotate in real time.  This should be a good way to debug our algorithms and make impressive pictures of our data.

[[images/webDisplayBetaDemo.png | Web Display]]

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
  - Right click and drag to change your viewing position in the plane you're viewing from
  - Scroll to zoom in or out
  - Reload the page to go to the next event

## Supported Platforms
- Your laptop (client side):
  - Chrome on OS X
  - Chrome on Ubuntu
  - Firefox on Ubuntu
  - Firefox on Windows through WSL

## Details
Might be useful in case you need to debug something

- The event display just draws LineSegments and MC trajectories right now.  No tracks, hits, or Cherenkov information (yet!).  The magnet and target positions are from the Geometry service.  The magnet geometry is the only geometry component loaded directly from the GDML file right now.  Ask if you want more volumes like this.  I'm trying to limit detailed geometry to keep the focus on the physics.
- The WebDisplay is acting as a trivial "web server" that sends and receives HTTP over a port.  It now figures out when to go to the next event by counting requests.  I get 1 request per magnet segment + 1 request to go to the new event.  You'll get a bunch of numbers on your screen if it gets out of sync somehow.  Please tell me if that happens so I can fix it!
- You have to get port 3490 from the ART job to your web browser on your device.  In these instructions, it is forwarded by ssh which should even encrypt traffic over the port and requires you to authenticate using kerberos to use it effectively.  Not so friendly to non-collaborators, but hopefully overly safe since I'm a web neophyte.
- The 3D display is run client-side (on your computer, not the GPVM) using a Javascript library called three.js.  I got the idea to use this library from CMS's outreach event display.
- The GPVM "web server" is just a code generator that fills in some Javascript based on the LineSegments in the display and the Geometry service.
- We require a POSIX OS (i.e. not Windows) for 2 reasons that I know of: the sockets API, and the stat() API.  stat() is easy to replace with ROOT shenanigans that I don't like from TSystem.  ROOT and Boost may have more robust socket implementations.  The only reason I didn't use a portable socket implementation was to save myself work on the demonstration.

## Plan for next version
Development is just about finished!  I need volunteers to try to break it.  
- You can now skip to any event in the file in any order.  This might cause problems with things like reading directly from the DAQ though.  If we use other ART InputSources later, we need to think about adapting this event display to handle them gracefully.
- Client-side code is a complete Javascript+HTML+CSS file
  - We could serve this through a real web server like Apache with a bit of work to rewrite the back end (= ART job).  This gives us the flexibility to do outreach with 100s of students, dodge web policy problems, or scale with growth of our collaboration.
  - Hopefully also makes it easier to maintain.  Writing valid Javascript in c++ string literals is hard!
  - The web server in the ART job got a bit more complicated in order to handle loading multiple files
- All geometry volumes now have accurate shapes.  They come from our GDML file.
  - The SSDs, the magnet, and the target still get their positions from the Geometry service.  This is how we should propagate **alignment constants** into the event display.
  - This makes future upgrades easier.  I want to add any GDML volume to the event display with a FHICL file.  We're just missing the FHICL interface (easy) and a way to get positions out of the GDML file.  I'll add an Issue when this goes live...
