# A/B Testing
I've been on teams which have used [Monetate](http://www.monetate.com/) and [Optimizely](https://www.optimizely.com/) - personally I prefer the later.

# Automated User Acceptance Testing
This is going to vary widely based on your technical environment - but most tools I've used were just using (Selenium)[http://www.seleniumhq.org] under the hood. Testing workflows against a fully populated database is important to find bottlenecks - and load testing using a tool like (Netling)[https://github.com/hallatore/Netling] can go a long way to letting you know where the interface will break down from a performance perspective.

# Design Systems
There are a ton of ways to document the various things that can go in to the design process.  I highly recommend [Atomic Design](http://atomicdesign.bradfrost.com/) by Brad Frost for an overview of what tools you should be looking at. Even if you use a framework (Bootstrap, Foundation, etc) consider using something like [Pattern Lab](http://patternlab.io/) to document the portions of the framework your system uses and provide a representation of the components in your system in a Visual Regression Test-able way.

# User Testing
I am a huge fan of Jeff Gothelf's suggestion from [LeanUX](http://www.jeffgothelf.com/lean-ux-book/): schedule user testing sessions on the same day every week and study whatever you have done - even if it means repeating a test sometimes. At a minimum - have all your engineers read Erika Hall's [Just Enough Research](https://abookapart.com/products/just-enough-research)

# Visual Regression Testing
CSS Tricks.com has a couple [guest](https://css-tricks.com/visual-regression-testing-with-phantomcss/) [posts](https://css-tricks.com/automating-css-regression-testing/) that do a great job of explaining the concept.  Personally I'm a fan of [PhantomCSS](https://github.com/Huddle/PhantomCSS) because it's easy to set up. I highly recommend using it in tandem with something like [PatternLab](http://patternlab.io/) and testing against a prepared environment so that dynamic content doesn't throw false positives.