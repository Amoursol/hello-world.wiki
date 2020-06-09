# What we are working on right now
Over the last several months, we have had a strong focus on 4 areas:

* Allowing users to share content more effectively 
* Performance of Dynamo execution
* Upgrading Dynamo's graphical framework
* Modernizing Dynamo's code base 

Our goal in this next few months is four-fold:

* Contextual graph creation and in-product nodal documentation
* Providing a secure and modern scripting experience in Python
* Deliver a modern 3d graphics experience to users
* Delivering secure software

You can access all of our latest releases through Dynamo Sandbox (Our core technology environment targeted at the testing of new features, development and feedback) right now, or wait for your favourite host to integrate the newer versions of Dynamo in the near future!

In addition to this work on Dynamo’s core functionality we are actively supporting and developing Dynamo integrations across and beyond the Autodesk Collection and, while we continue making Dynamo’s computation capabilities a shared interface across multiple applications, we have also been establishing a firm foundation for Dynamo in the regular Revit release and feature development process. 


## When Knowledge is (not necessarily) Power
As we push to extend Dynamo into new hosts and new environments, the complexity of how nodes interact with each other increases - Dynamo Core has many hundreds of nodes as does DynamoRevit as does DynamoCivil3d and so on. How do they all interact? What node is appropriate to use when? How can you, as a user understand what will actually work, or end up without warnings? 

We hear your pain and want to make sure that Dynamo is as simple and easy to understand as possible. To lower, or even remove the mental gymnastics needed to keep track of these complexities we are working on a **Nodal Autocomplete MVP (Minimal viable product)** that will offer node suggestions to a user based on port chosen and curate the potential options to only those with viable types. It will make your graph creation experience less prone to errors by eliminating nodes that cannot possibly work, allow you to build graphs faster and in a more intuitive way by only showing you contextually relevant options and automatically wiring your chosen node into the graph! Expect to see a phased release of this feature as we seek to remove frustration from your daily Dynamo use that starts small, gets it out into your hands for testing and is subsequently iterated on and improved as we learn more about what you want to do with it.

We are also doing foundational work to express the [Dynamo Dictionary](https://dictionary.dynamobim.com/2/#/) inside Dynamo which will allow you to see each node in context with a sample file to build a greater understanding of how that node fits into the Dynamo ecosystem. Expect to see in context, in depth help around any Core node of your choosing!  


## Unleashing the (pythonic) beast!
We want you to have the most powerful, modern and secure scripting experience inside of Dynamo. As such, we've listened to long-standing requests to **update Dynamo's expression of Python from version 2 to versions 3**! About time right? Turns out it's a little tricker than simply integrating, but we've now scoped and are deeply immersed in a long project to upgrade from IronPython2 to CPython3. 

Historically Dynamo has used the .NET compatible IronPython interpreter (Little engine that allows you execute Python code inside of the Dynamo and Revit) but that [open-sourced project by IronLanguages](https://github.com/IronLanguages/ironpython3) is not yet ready for use, nor is there a release date. So, we've are now moving to use the standard native Python interpreter, called CPython, that will continue to receive new features, maintenance and security patches as well as allow access to popular modern libraries such as NumPy, ScipPy, Pandas and many more! 

As part of this work, we will be providing a **Python Migration Assistant** to help you transition your Python 2 code to Python 3 that will show you, visually, the difference between the old and the new. You as the author will get to choose to accept this migration or re-write your own code at will! In addition to the assistant itself, we will be providing **pop-up error messages upon graph open** and **extensive documentation** highlighting the shift so that you, your peers and your colleagues will understand the change - regardless of technical ability. If you consume Dynamo graphs and don't author, or live and breathe Python, you'll be able to either get help or help yourself move into this brave new world! 


## Stream-lining (pointing, arcing...) the Graphical Experience
In order to deliver a more modern and streamlined 3d graphical experience, we have spent the better part of the past quarter upgrading our graphical framework [Helix Toolkit](https://github.com/helix-toolkit/helix-toolkit). This upgrade will allow Dynamo to continue playing nicely with our host integrations and provide an improved, more performant and smoother overall experience. 

Our first integration of the updated [Helix Toolkit](https://github.com/helix-toolkit/helix-toolkit) will seek to match the existing functionality in a parity play where the overall Dynamo experience is functionally similar to what we have today; we do not want to break your existing Dynamo experience! What we have done in this parity play is modernize our integration and improve many under-the-hood features such as shaders, lighting and dependency management. Expect this to surface itself in a slightly different visual experience, a faster and more performant workflow and a clean-up of the binaries (Extra things we ship to let Helix work). While we have not quantitatively measured performance yet our internal subjective testing feels faster and smoother! 

Subsequent to this parity play, upgrading [Helix Toolkit](https://github.com/helix-toolkit/helix-toolkit) unlocks the ability for us to add new graphical features; possibilities are allowing users to set sun and shaders, camera angles, scaling of helper objects and so on. We will provide more clarity on this in the future.

## Securing the (soon not-to-be so) Vulnerable
As we live in an every increasingly complex world, so too does Dynamo and in this world security threats are unfortunately a thing. In order to help you rest peacefully at night, we are putting some pretty hefty back-end work into **upgrading our security threat models and software defence protocols** for Dynamo. This will work towards industry best practise and parallel other security work being done by Autodesk in order to put Dynamo. You as the user will not see anything per se, but will benefit from an improved build process containing many automated and protocol driven security improvements. 


## Ongoing work
We are continuing to deliver work that will **use simpler language** and **improve the overall performance** of Dynamo. This is in conjunction with **continual improvement to stability** by increasing our MBTF (Mean-time between failure... a fancy way of saying Dynamo works for longer before crashing) with a strong focus on fixing crashes and critical bugs. 

Later in the year we will also explore follow-up work on the **Workspace References viewer**, which helps you install missing packages but could do so much more, and [TuneUp](https://dynamobim.org/tuneup-extension-explore-your-node-and-graph-execution-times/) that allows you to check the overall execution time of your graph as well as explore per-node timings. Both of these extensions are slated for deeper and broader functionality. 

As always we seek to improve the overall Dynamo experience by taking account of the [Dynamo Wishlist](https://github.com/DynamoDS/DynamoWishlist) for easy-wins and larger scope plays and pay close attention to the [Github Issues](https://github.com/DynamoDS/Dynamo/issues).


# Where Dynamo is headed next
## North Star
Our mission is to provide an inclusive, simple, coherent and capable visual programming environment for you – the people who make things. We are highly passionate about fostering a collaborative ecosystem for automation and computational design in which you can thrive. We want you to be able to learn from the broader community, to share your workflows within teams and across disciplines and to enable users of any level to find success.

## What's brewing on the horizon
We are looking at **lowering the barrier to entry** and **increasing the potential for success** in Dynamo; specifically, how can we take what Dynamo is and hone the rough edges, remove some of the frustrations and inconsistencies, surface the appropriate information at the appropriate time and get Dynamo to a place where it behaves more like you expect. 

This follows on from our work around making Dynamo **simpler**, which is ongoing, and **smarter** with some specifically awesome stuff cooking under the hood right now! More information to come in the not-to-distant future on this one. 

# Why we chose to focus on this work
This next set of work falls into the _modernization camp_ where we strive to improve the overall experience of Dynamo's outdated components that brings more performance, better graphics and new opportunities into the Dynamo space! We're also looking at a few new _awesome features_ to build upon what Dynamo can be and, as always, look to better your overall experience with Dynamo by fixing bugs and enhancing the stability and performance of Dynamo.

# The wrapper
This public roadmap is driving us towards a future where Dynamo provides a simple, coherent and capable platform for you to collaboratively design and build a better world. We want to empower you to encode knowledge, make better decisions and automate manual processes, and explore new ideas in the collaborative and inviting computational design ecosystem of Dynamo. We hope sharing this public roadmap with you gives some insight into what the team is working on and we welcome all of you to provide feedback on the Dynamo Forums.

The Dynamo Team