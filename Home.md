<p align="center">
  <img width="400" height="340" img src="https://dynamobim.org/wp-content/uploads/forum-assets/sol-amour/09/11/dynamoPublicRoadmap-square-standard.png">
</p>

Hello everyone - As we did last quarter, we are releasing our **Public Roadmap** to talk about the awesome new features and developments on Dynamo we're working on right now and into the near future! In this Roadmap you'll find out what we are working on for the next quarter, where Dynamo is headed and why we chose this path.  

 

But first, a quick caveat... 

 

`Terms and Conditions: This Roadmap will make statements regarding our planned development efforts. These statements are not intended to be a promise or guarantee of future delivery of fixes, focus or features but merely reflect our current plans, which are subject to change. The Dynamo team intends, but assumes no obligation to, update this forward-looking roadmap to reflect events that occur or circumstances that exist or change after the date on which they were made.  `

  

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

Over the next few months we have some ‘keeping the lights on’ work that sits on top of our desire to deliver user focused features, so this particular Roadmap will be slightly less forward thinking and more foundational.
In this vein, there are two primary concerns for functionality retention: 

_* Making sure we keep the Geometry Library working in our host environments _
_* Keeping the Background Geometry Preview working_

We want to ensure that your Dynamo experience year on year is seamless. As Autodesk contains an ecosystem of products, and we are part of that ecosystem, we need to test ourselves against a set of required features that span multiple products, contain potential conflicts between components and incorporate upgrades to these features.


The first aspect of this is our **Geometry Kernel** which allows you to create geometry inside Dynamo. We want to make sure that geometry continues to work seamlessly for the yearly release cycle of our product range: _Revit_, _Civil 3d_, _FormIt_ etc. We are working hard at incorporating changes made by the kernel team to Dynamo and this will result in not only a seamless transition, but also includes improvements and bug fixes to boot! Behind the scenes we are also working on **modernizing the LibG codebase** (our Geometry wrapper) to make it both easier to maintain and improve.
 
The second aspect of this is our **Background Preview** which is ran through the _HelixToolkit_. Our current iteration of _Helix_ is a few years old now and requires a few older components, and while this is fine in and of itself, we are investigating upgrading _Helix_ to make use of a whole slew of new improvements to Dynamo's graphical pipeline. Expect to see better performance, smoother graphics through better anti-aliasing, shader improvements and camera angle pre-sets.



 


# Where Dynamo is headed next 

### Direction 

Our mission is to provide an inclusive, simple, coherent and capable visual programming environment for you – the people who make things. We are highly passionate about fostering a collaborative ecosystem for automation and computational design in which you can thrive. We want you to be able to learn from the broader community, to share your workflows within teams and across disciplines and to enable users of any level to find success. 


 

# Why we chose to focus on this work 


  

# The wrapper 

This public roadmap is driving us towards a future where Dynamo provides a simple, coherent and capable platform for you to collaboratively design and build a better world. We want to empower you to encode knowledge, make better decisions and automate manual processes, and explore new ideas in the collaborative and inviting computational design ecosystem of Dynamo. We hope sharing this public roadmap with you gives some insight into what the team is working on and we welcome all of you to provide feedback on the [Dynamo Forums.](https://forum.dynamobim.com/t/dynamo-public-roadmap/40558)

  

The Dynamo Team 

## collapsible markdown?


<details><summary>CLICK ME</summary>
<p>

#### yes, hidden code blocks!


```python
print("hello world!")	print("hello world!")
```


</p>
</details>
