# Background

When Agile development practices were introduced, almost 25 years ago, developers began to take responsibility for many activities that used to belong solely to others, from project managers, to QA departments, to network operations. Many modern tools look like they are aware of these changes, but the reality of using them is that coordination of data is still mostly a human activity. 

These tools get more sophisticated over time, but in many ways they do not exceed the subtle power of simpler tools, like [Trac](https://trac.edgewall.org/). When I was forced to use Trac on a project, my first impression was that it was too simple to be useful. But for the most part, it did the job of connecting the data. 

In the meantime, many features that CI/CD tools have implemented over the years in a 'good enough' (arguable) fashion now exist as mature, standalone libraries. If someone were writing a new project management tool from scratch, then the second thing they might want to think about is what they aren't going to implement, instead of what they are. What can we avoid, so that we can put more energy into the things of value?

# Choices

## Green Builds are Interesting for Moments, Red Builds for Hours

Most tools, and frankly most developers are so focused on the Happy Path with build automation that they ignore the ways in which they don't scale, often at their peril. 

Often the very first task a developer needs to perform on a new job is to figure out how to build the code, and when most of that information is buried in the build tool, that becomes challenging for self-directed learning. I believe that tools like CircleCI and Travis exist in part to answer this concern. Contrast this to Bamboo, which not only tries to implement your whole build pipeline for you, out of band from your code (which often changes or is changed by how the code builds), but doubles down by introducing layers of information hiding so that not only can't you see most builds in the system, but you don't know what functionality Bamboo has because all of those buttons are hidden away. Information Hiding is not what developer tools should be doing. That's an institutionalized form of gatekeeping, and it makes Bamboo by far the worst CI/CD tool on the marked.

### Monitor Builds, Don't Run Them

We want code that we deploy to run with as few differences between a local or pre-prod system and the production one. Why then do so many of us not demand the same from our build systems? Why should it build differently if it is meant to run the same?

If I'm not a very senior developer, the moment I'm facing a red build, all of my plans for the day are potentially out the window. This is very stressful. Not having all of the tribal knowledge for the project in my head, I'm now contending with a black box. This is a sure recipe for Learned Helplessness, which is one of the biggest enemies of scaling human systems. 

When I can run things locally, I at least can step through the code and try to figure out what is going on, and if it's still too confusing, I can at least look for code smells and what is different between my build and the last green one. It is better if everything right up until the moment of publishing artifacts can be run locally, by as many people as who want to. 

### Logs Are the Worst Form of Stringly Typed Data



 
