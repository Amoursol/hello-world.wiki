# What we are working on right now
Over the last several months, we have had a strong focus on 4 areas:

* Allowing users to share content more effectively 
* Performance of Dynamo execution
* Upgrading Dynamo's graphical framework
* Modernizing Dynamo's code base 

Our goal in this next few months is six-fold:

* Making graph building faster, more intuitive and less prone to errors
* Allow Dynamo to be an exciting and accessible platform to explore Machine Learning in
* Expose documentation inside Dynamo to lower the barrier to entry
* Deliver a modern 3d graphics experience to users
* Providing a secure and modern scripting experience in Python
* Delivering secure software through threat models and automated vulnerability scans

You can access all of our latest releases through Dynamo Sandbox (Our core technology environment targeted at the testing of new features, development and feedback) right now, or wait for your favourite host to integrate the newer versions of Dynamo in the near future!

In addition to this work on Dynamo’s core functionality we are actively supporting and developing Dynamo integrations across and beyond the Autodesk Collection and, while we continue making Dynamo’s computation capabilities a shared interface across multiple applications, we have also been establishing a firm foundation for Dynamo in the regular Revit release and feature development process.

- What we are doing generally
- Why we are doing it
- What we are doing specifically
- aspect by aspect

## Lending a Helping Hand
Dynamo Core alone has a huge swathe of nodes, let alone all our host integrations such as Revit or Civil 3d, that can be explored that can be quite confusion to understand

## Reinforcing the Foundations
Over the next few months we have some keeping the lights on work that sits on top of our desire to deliver user-focused features which means this particular Roadmap will be slightly less forward thinking and more foundational.

In this vein, there are two primary concerns for functionality retention and strengthening:

* Making sure we keep the Geometry Library working in our host environments
* Keeping the Background Geometry Preview working in Dynamo

We want to ensure that your Dynamo experience year on year is seamless. As Autodesk contains an ecosystem of products, and we are part of that ecosystem, we need to test ourselves against a set of required features that span multiple products, contain potential conflicts between components and incorporate upgrades to these features.

The first aspect of this is our geometry kernel which allows you to create geometry inside of Dynamo. We want to make sure that geometry continues to work seamlessly for the yearly release cycle of our product range: Revit, Civil 3d, FormIt etc. So, we are working hard at incorporating changes made by the kernel team into Dynamo and this will result in not only a seamless transition, but also includes improvements and bug fixes to boot! Behind the scenes we are also working on modernizing the LibG codebase (our geometry wrapper that allows Dynamo to talk to this geometry kernel) to make it easier to maintain and improve.

The second aspect of this is our Background Preview which is ran through the HelixToolkit. Our current iteration of Helix is a few years old now and requires a few older components, and while this is fine in and of itself, we are investigating upgrading Helix to make use of a whole slew of new improvements to Dynamo's graphical pipeline. In the not-to-distant future, expect to see better performance, less memory usage, smoother graphics through better anti-aliasing, and shader simplification.

## Performing at a High Level
In the last quarter we focused on scale, empowering you through TuneUp (Our node runtime extension – set to be released early 2020) and collecting and profiling community collected workflows and we continue to have a strong focus on the performance of Dynamo. Dynamo has a bunch of performance bottlenecks that we are looking at starting to address in this quarter and we are exploring fixes to the interaction performance improvements at the user interface level, specific geometry performance improvements and improvements to the Virtual Machine that affect all graphs.

With the report on collection and profiling of real-world workflows by metaspace last quarter, we are consuming this report this quarter, prioritizing and then investigating the top few workflows that effect most Dynamo users. We will then pick at least one of these workflows to improve, such as slowness when opening a graph, panning and zoom lag in the canvas or improving the creation speed of objects from Dynamo into a host - expect to see a noticeable improvement to how Dynamo feels and operates!

We are also looking at comparisons between our virtual machine and AST (Abstract-syntax tree) interpreters to benchmark the performance of two different approaches to executing modern DesignScript. From this benchmarking we will then improve our documentation on the virtual machine as this will better position us for future work that directly benefits our customer base.

## Using simpler language
We want to ensure you have a seamless experience in Dynamo, but sometimes things can go wrong. Currently, our error messages can be highly technical, jargon oriented or simply illegible to someone not from the field of computer science.

Given that these errors will continue to crop up when nodes are used inappropriate or interesting ways, we are re-writing the 30 most common error messages into easy to understand terms, while retaining the old error message below for searchability. This rewrite will also come with a clickable link that pops up the sidebar panel and contains information on what that error means, and how to best go about fixing it!

## Ongoing work
We are wrapping up work on the Workspace References viewer - name to be determined (So please sing out if you have a good one!). This viewer will allow a user to understand what packages their graph contains, install any missing packages directly from the extension and resolve any conflicting package states (i.e. where you have a version of the package that is different to the one used in the creation of the graph).

Work is also ongoing with TuneUp, with a first release slated for this quarter that will allow you to see how long each node takes to execute in your graph. Initially being released via the Package Manager, this view extension will eventually be wrapped up into Dynamo Core after enough time out in the wild to iron out any residual kinks. In order to enable this view extension, we have also cleaned up our public facing profiling API’s which will allow you, the community, to also build extensions using this feature!

Extension developers will also soon be able to use the TuneUp and DynamoSamples example Github repositories to understand how to write their own ViewExtension tests that create a more seamless experience for their extension users.

# Where Dynamo is headed next
## North Star
Our mission is to provide an inclusive, simple, coherent and capable visual programming environment for you – the people who make things. We are highly passionate about fostering a collaborative ecosystem for automation and computational design in which you can thrive. We want you to be able to learn from the broader community, to share your workflows within teams and across disciplines and to enable users of any level to find success.

## What's brewing on the horizon

We are looking to make Dynamo more performant. Not only are we continuing to look at improving the performance of Dynamo, we are also exploring ways to decouple sequential actions to unlock yet more speed gains as well as explore parallelization and out-of-process Dynamo; we want Dynamo to be fluid, intuitive, swift and resilient!

We are also exploring ways to make Dynamo simpler. We want Dynamo to be simpler to use, to lower the barrier to entry for new users and streamline the experience for existing ones. We are looking at cleaning up the user interactions within existing Dynamo, smoothing out the user interface and evolving the user experience through exploring what visual programming could be - not the paradigms of the past, or where the technology sits today, but what is possible within the overarching space of workflow automation and computational design. We know there are many users out there who don't want to have to code, who simply want to improve their own work processes so we want to enable them to do that through Dynamo.

We also want Dynamo to be smarter. This means looking into and leveraging the cutting edge technology of today as well as talking to the broader Autodesk ecosystem, such as anticipating what kinds of tools people need based in their historical patterns of use, or proactively filtering based on compatible functions - we want Dynamo to break into this brave new world and provide a smart platform for the workflow automations and computational designs of the future.

# Why we chose to focus on this work
This next set of work falls deep into the foundational camp which, simply put, means a bit of non-negotiable work; the last thing we want to do is diminish the experience of Dynamo as it is today! However, we're looking to add in some improvements during this process, release a couple of awesome new features and, as always, look to better your overall experience with Dynamo by fixing bugs and enhancing the stability and performance of Dynamo.

# The wrapper
This public roadmap is driving us towards a future where Dynamo provides a simple, coherent and capable platform for you to collaboratively design and build a better world. We want to empower you to encode knowledge, make better decisions and automate manual processes, and explore new ideas in the collaborative and inviting computational design ecosystem of Dynamo. We hope sharing this public roadmap with you gives some insight into what the team is working on and we welcome all of you to provide feedback on the Dynamo Forums.

The Dynamo Team