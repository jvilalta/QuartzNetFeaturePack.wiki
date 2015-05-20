Here are some more detailed instructions on how to build / test / run the QuartzNetFeaturePack. These all assume you using Visual Studio 2013. The community version is totally fine. Once things are a bit more stable I'll try to make the build process easier. 

1. Clone the repository.
2. We're using Aurelia as the front end framework to render the Quartz.Net Manager, so this part is a bit involved. Perhaps it's time to look at a different framework with less dependencies or to just bundle them all up into one and commit them along with the project. But, back to what we need to install: follow the instructions in  [Aurelia's Get Started page](http://aurelia.io/get-started.html) but ignore the parts about creating a skeleton. We just need to get all the dependencies installed. The summary of what needs to be done is:

    a) Install node 

    b) Install jspm

    c) Set up your github credentials in jspm so that you can download the packages.

    d) Install all the node packages that aurelia requires. To do this, first change directories to the web folder that is under the Quartz.FeaturePack.NancyWebApi project. Then run (from a node command prompt) npm install

    e) Install all the jspm packages that aurelia requires. From the same folder as in the previous step run (from a node command prompt) jspm install -y

3. Start Visual Studio as administrator

4. Set the Quartz.FeaturePack.CLI as the startup project 

5. Press F5 and browse to http://localhost:8888/

That should get things working but I'm really not happy with how much work it is to get this to work. I'll look at other frameworks or perhaps there's a way to package all of the aurelia dependencies nicely. If you can help, drop me a line: jay.vilalta@gmail.com