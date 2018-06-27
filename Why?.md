## The reason why
I originally wanted to make a pick-a-path style text adventure in angular, but with the natural look and feel of a real book, and the actual hands on process of rolling dice, flipping pages, writing notes, and chosing what page to turn to; unconstrained by game logic as such.

<p align="center">
  <img src="https://drive.google.com/uc?export=download&id=1_2Nwzi1rkQxp9MQh7MzOlUh_Ar7qgr8b" width="600px">
</p>

I looked into what I needed, "Yep", I thought, "This should be easy". All I needed to do was use some packages like Angular Material to make it look nice, find an example on the web for a page-flip feature, and go from there. I managed to find a nice tutorial in JS [here](https://www.creativebloq.com/html5/create-page-flip-effect-html5-canvas-8112798), then I thought, since I will probably have a backend service to provide the content, I will probably need to dynamically create a set of pages to be rendered onto the page-flip component. Man! did I fall down the rabbit hole.

I tried different combinations of directives, components, and services. Delved into the DOM, had issues with waiting for the DOM to load, figured that the Angular lifecycle would save my bacon, but it was apparent that I was missing something.