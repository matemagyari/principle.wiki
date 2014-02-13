Be aware, Just a draft! 

JPrinciple is not meant to be a fancy visual tool (there are already a bunch of very good ones, my personal favourite is STAN), but rather one that can actually coerce the developer to abide the rules. Breaking the build if she fails is quite a straightforward way to do it.
So after the introduction let's see what can Principle check.
detecting violations against
* Layering 
* Acyclic Dependency Principle
* Stable Abstractions Principle
* Stable Dependencies Principle
* boundaries of Vertical slices
* measuring Average Component Dependency

In the followings I briefly visit these points.

**Acyclic Dependency Principle**

Cyclic dependencies are very bad things. I won't go into details, others can explain it much better, for example [here](http://stan4j.com/advanced/acyclic-dependencies-principle.html) or [here](http://www.objectmentor.com/resources/articles/granularity.pdf). JDepend can detect them, but I think it's fairly limited. It can only detect direct dependency cycles (not transitive ones), and can't detect cycles between larger blocks. Let me try to explain. Let's assume the following dependency chain

org.sampleapp.app.client.GameListProvider ---> org.sampleapp.domain.game.GameRepository ---> org.sampleapp.domain.core.Event ---> org.sampleapp.app.impl.SomeAssembler

There is no obvious dependency cycle between the packages in question here

org.sampleapp.app.client
org.sampleapp.domain.game
org.sampleapp.domain.core
org.sampleapp.app.impl

, but on a coarser-grained level there actually is between org.sampleapp.app <----> org.sampleapp.domain. A UML-like figure would be nice to visualize it, but I don't know how to use one inside the wiki(yeah, shame on me). If you draw a package-diagram on a paper, you'll see what I mean.

**Layering**

Most codebases use some level of layering. For example in DDD there are 3 basic layers, the Infrastructure, the Application and the Domain. It's like an onion, where the core is the Domain, wrapped around by the Application layer, then the Infrastructure layer. The dependencies can only point inside, so Infrastructure can depend on Application and Domain, the Application on Domain, and Domain on none of the others. Principle can force this, detecting violations. In case of violations are found, you'll see something like this in the console:

-------------------------------
org.someapp.infrastructure -->
org.someapp.application-->
org.someapp.domain-->
-------------------------------

Package org.someapp.infrastructure depends on org.someapp.application, which depends on org.someapp.domain, which depends on org.someapp.infrastructure , closing the circle.

Stable Abstractions Principle

Read about this [here](http://www.objectmentor.com/resources/articles/stability.pdf). The error report lists all the packages whose distance (the number in angular brackets) is greater than the predefined threshold, like

org.amazon.customer[0.6666667]
org.amazon.core[0.75]

Stable Dependencies Principle

Read about this on the [same link](http://www.objectmentor.com/resources/articles/stability.pdf) as the SAP-one. The error report lists all the dependencies, where a package depends on an other package of higher instability (the number in angular brackets), like

org.amazon.customer[0.6666667] --> org.amazon.core[0.75] 

**Average Component Dependency**

This is a numeric value telling you that picking up an arbitrary package, how many packages in average it depends on. And symmetrically how many packages depend on it. In other words, if you do a change in a package, how many of the other packages will be affected in average. Obviously we want to keep it as low as possible, so changes would affect only small part of the code instead of rippling through the whole codebase. For more details read this. Principle can measure absolute ACD and relative ACD (rACD), which is the percentage-based version of ACD. E.g. 15% means an average package depends on the 15% of all packages in the codebase.

**Vertical Slices**

Vertical slices are similar to layering, but instead of being a horizontal partitioning, it is, as it name says, vertical. Let's assume, a bit unrealistically, that Amazon is one monolithic application. In this case it has to have a Customer Module, a Payment Module, an Order Module, and several others. There probably is a Core Module, too, containing shared parts of the other ones.


CUSTOMER	
ORDER	
PAYMENT

CORE

All these sub-modules are present in all the layers of course, but should be quite independent of each other, meaning that dependencies between them should be few and far between, if any. In Principle you can define your vertical slices in a YAML file, explicitly defining what packages belong to a given sub-module and what dependencies are allowed between the  sub-modules.