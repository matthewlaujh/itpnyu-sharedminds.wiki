# Search

_**Writing Assignment:**<br><br>_
_What went wrong? Look through some of Jonathan Haidt’s writings at how social media might be harming us._

_Okay now you are in charge of deciding what a person should look at next. Should you show them things that are similar to what they have liked in the past or different? Should you steer people towards peaceful things or towards challenging things?_

_Do the many correlations of machine learning give you a new tool for more nuanced connections between people? Can you depict more connection than a linear feed?_

_What should you put adjacent to what? How will depict 100O dimensions on using your two dimensional phone or laptop?_

_Describe in words or pictures your design for a social media feature or product that makes people kinder and happier (or whatever goals you think are important)._

_Oh by the way you have to make money too._

***
**Writing Response:**<br><br>

***
**Making Response:**<br><br>

[Link to live site](https://matthewlaujh.github.io/itpnyu-sharedminds/week6/index.html)

Rehashed an idea that I've explored before regarding thought spiral at least visually. Before ITP I worked on a [project that visualizes the thought spiral that happens in your head](https://matthewlaujh.com/Hey-What-s-Up-2022). Wanted to use embeddings in a different way here, I thought of using it to generate layout for text as a visualization of thought. I thought the look of the overlapping text I had in my thought spiral project would be nice to explore here to see how related are your thoughts to a central theme (I prototyped with my blog posts for this). So how it works would be you give it a theme and then your thoughts on them then it would use the cosine similarity embedding values to determine the y position of the text from the theme and also the raw vector embedding values to determine the line height of each line from each other to see how close they are from each other and also the opacity to see when they overlap with each other. Also it requires login and saving these thoughts to the database (might build this out into a final project).