<p align="center">
  <img width="400" height="340" img src="https://dynamobim.org/wp-content/uploads/forum-assets/sol-amour/09/11/dynamoPublicRoadmap-square-standard.png">
</p>

Hello everyone - As we did last quarter, we are releasing our **Public Roadmap** to talk about the awesome new features and developments on Dynamo we're working on right now and into the near future! In this Roadmap you'll find out what we are working on for the next quarter, where Dynamo is headed and why we chose this path.  

 

But first, a quick caveat... 

 

```Terms and Conditions: This Roadmap will make statements regarding our planned development efforts. These statements are not intended to be a promise or guarantee of future delivery of fixes, focus or features but merely reflect our current plans, which are subject to change. The Dynamo team intends, but assumes no obligation to, update this forward-looking roadmap to reflect events that occur or circumstances that exist or change after the date on which they were made.  ```

  

Which simply means we will do our best to adhere to this roadmap but make no promises to do so. 

 


# Setting the tone 




### What is Dynamo Core and where can I get it? 

Dynamo Core is a collection of bundled components that consist of:

* The graphical interface
* The compute engine
* The scripting language DesignScript
* The out-of-the-box nodes that are not specific to another program like Revit


Dynamo Core is made available to host integrators to incorporate into their own products and _will become available on the release of these host products or their updates_. You can also access Dynamo’s Core technology through Dynamo Sandbox, a simplified development environment for package developers and other people working with Dynamo code who want to stay up to date with the latest and greatest stuff coming out.   

 

Current list of host integrators:

* Revit
* Civil 3D
* FormIt
* Alias
* Advance Steel
* ... and more to come!

  


# What we are working on right now 

Over the last several months, we have had a strong focus on 4 areas: 

* Sharing packages more effectively
* Stability of the system
* Performance of Dynamo execution
* Providing faster feedback and more documentation for the Dynamo community


Our goal in this next few months is three-fold: 


* Keeping the lights on by making sure Dynamo can talk to our Host applications 
* Delivering on our TuneUp and Workspace Manager extensions
* Dive deep into performance of the overall system to better target fixes for users


In addition to this work on Dynamo’s core functionality, we are actively supporting and developing Dynamo integrations across and beyond the Autodesk Collections with Civil 3D, FormIt, Advance Steel, and Alias releases (with more in the works!). While we continue making Dynamo’s computation capabilities a shared interface across multiple applications, we have also been establishing a firm foundation for Dynamo in the regular Revit release and feature development process.  

  

## Keeping the Lights On

Over the next few months we have some _‘keeping the lights on’_ work that sits on top of our desire to deliver user focused features, so this particular Roadmap will be slightly less forward thinking and more foundational.

In this vein, there are two primary concerns for functionality retention: 

* Making sure we keep the Geometry Library working in our host environments
* Keeping the Background Geometry Preview working

We want to ensure that your Dynamo experience year on year is seamless. As Autodesk contains an ecosystem of products, and we are part of that ecosystem, we need to test ourselves against a set of required features that span multiple products, contain potential conflicts between components and incorporate upgrades to these features.



The first aspect of this is our **Geometry Kernel** which allows you to create geometry inside Dynamo. We want to make sure that geometry continues to work seamlessly for the yearly release cycle of our product range: _Revit_, _Civil 3d_, _FormIt_ etc. We are working hard at incorporating changes made by the kernel team to Dynamo and this will result in not only a seamless transition, but also includes improvements and bug fixes to boot! Behind the scenes we are also working on **modernizing the LibG codebase** (our Geometry wrapper) to make it both easier to maintain and improve.
 
The second aspect of this is our **Background Preview** which is ran through the _HelixToolkit_. Our current iteration of _Helix_ is a few years old now and requires a few older components, and while this is fine in and of itself, we are investigating upgrading _Helix_ to make use of a whole slew of new improvements to Dynamo's graphical pipeline. Expect to see better performance, smoother graphics through better anti-aliasing, shader improvements and camera angle pre-sets.


## Performing at a High Level

In the last quarter we focused on scale, empowering you through **TuneUp** and collecting and _profiling community collected workflows_. As with our last roadmap, we currently have a strong focus on the performance of Dynamo. Dynamo has a bunch of performance bottlenecks that we are looking at addressing into this quarter as well that will explore both tangible performance increases and a decoupling of events to parallelize Dynamo’s ability to compute.  

With the report on collection and profiling of real-world workflows by _metaspace_ last quarter, we are consuming this report, prioritizing and investigating 3 workflows that effect most Dynamo users to then **improve at least one of these workflows**. Expect to see a noticeable improvement to how Dynamo feels and operates!

We are also looking at comparisons between our virtual machine and AST (Abstract-syntax tree) interpreters to benchmark the performance of DesignScript and also improve our **internal documentation on the virtual machine** to better position ourselves for future work that directly benefits our customer base.

## Using simpler language

We want to ensure you have a seamless experience in Dynamo, but sometimes things go wrong. Currently, our error messages can be highly technical, jargon oriented or simply illegible to someone not from the field of computer science.

Given that these errors will continue to crop up when nodes are used inappropriate or interesting ways, we are **re-writing the 30 most common error messages into layperson terms**, while retaining the old error message below for searchability. This rewrite will also come with a **clickable link that pops up the sidebar panel** with information on what that error means and how to best go about fixing it! 

## Ongoing work

Work is ongoing with TuneUp, with an MVP (Minimal viable product) slated for release this quarter that will allow you to see how long nodes take to execute in your graph. Initially being released via the _Package Manager_, this extension will eventually be wrapped up into Core Dynamo after enough time out in the wild to iron out any residual kinks. In order to enable this view extension, we have cleaned up our public facing API’s tethered to the profiling tool which will allow you, the community, to also build extensions using this feature!

We are also wrapping up work on the **package dependency viewer** - name TBD. This viewer will allow a user to understand what packages their graph contains, install any missing packages directly from the extension and resolve any conflicting package states (i.e. where you have a version of the package that is different to the one used in the creation of the graph). 

Extension developers will also be able to use **TuneUp** and the _DynamoSamples_ to understand how to write their own ViewExtension tests to create a more seamless experience for their extension users.



# Where Dynamo is headed next 

### North Star 

Our mission is to provide an inclusive, simple, coherent and capable visual programming environment for you – the people who make things. We are highly passionate about fostering a collaborative ecosystem for automation and computational design in which you can thrive. We want you to be able to learn from the broader community, to share your workflows within teams and across disciplines and to enable users of any level to find success. 

### What's brewing on the horizon

We are looking to make Dynamo **more powerful**. Not only are we continuing to look at improving the performance of Dynamo, we are also exploring ways to decouple sequential actions to unlock yet more speed gains as well as explore paralellization and out-of-process Dynamo. We want Dynamo to be fluid, intuitive and performant. 

We are also exploring ways to make Dynamo **simpler**. We want Dynamo to be simpler to use, to lower the barrier to entry for new users and streamline the experience for existing ones. We are looking at cleaning up the interactions within existing Dynamo, smooth out the user interface and evolving the user experience through exploring what _visual programming_ could be ... not the paradigms of the past, of today, and where technology sits, but what is possible within the overarching space of _workflow automation_ and _computational design_. We know there are many users out there who don't want to have to code, who simply want to make more efficient their own work processes and we want to enable them to do that through Dynamo.

We also want Dynamo to be **smarter**. This means looking into, and leveraging technology such as _AI_ and _Machine Learning_, and talking to the broader Autodesk automation ecosystem, such as _Forge_ and _Design Automation for X_ - Could Dynamo learn from you as you build a graph and suggest how to finish it? Or how to better optimize your graph? We want Dynamo to break into this brave new world and provide a smart platform for the workflow automations and computational designs of the future. 

 

# Why we chose to focus on this work 

This next set of work falls deep into the _keep the lights on_ camp, which simply put means non-negotiable work. The last thing we want to do is diminish the experience of Dynamo as it is today! However, we're looking to add in some improvements during this process, release a couple of awesome new features and as always look to better your overall experience with Dynamo by fixing bugs, and enhancing the stability and performance of Dynamo.
  

# The wrapper 

This public roadmap is driving us towards a future where Dynamo provides a simple, coherent and capable platform for you to collaboratively design and build a better world. We want to empower you to encode knowledge, make better decisions and automate manual processes, and explore new ideas in the collaborative and inviting computational design ecosystem of Dynamo. We hope sharing this public roadmap with you gives some insight into what the team is working on and we welcome all of you to provide feedback on the [Dynamo Forums.](https://forum.dynamobim.com/t/dynamo-public-roadmap/40558)

  

The Dynamo Team 

## collapsible markdown?


<details><summary>Roadmap: September 2019</summary>
<p>

#### yes, hidden code blocks!


```python
print("hello world!")	print("hello world!")
```


</p>
</details>
