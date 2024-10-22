# Where To Insert Yourself

_**Writing Assignment:**<br><br>_

_How can you best use yourself? What level should you insert yourself? Do you need to get very technical to understand the potential of computation. Will that distract you from identifying bigger handles and levers? Do you need to get done to the metal of a computer to truly understand the new possibilities of computation or are you better off using higher level languages, libraries, or just talking about it instead of making it. How will things like Github CoPilot or coding environments like Cursor affect your decisions. Can you identify of north star of what motivates your work._

***
**Writing Response:**<br><br>


***
_**Making Assignment:**<br><br>_

_The general idea for this week is to go further with the idea of navigating high dimensional space like embedding space or latent space._

_Try to find an interesting notebook and run it in Google Colab. In the progression of this class we would need notebooks is for interpolate between two embeddings to find and intermediate creation between two points which we can’t do yet in Replicate. But you might find other notebooks more interesting. Google around and what you find._

***

**Making Response:**<br><br>

[Link to live site](https://matthewlaujh.github.io/itpnyu-sharedminds/week6/index.html)

Rehashed an idea that I've explored before regarding thought spiral at least visually. Before ITP I worked on a [project that visualizes the thought spiral that happens in your head](https://matthewlaujh.com/Hey-What-s-Up-2022). Wanted to use embeddings in a different way here, I thought of using it to generate layout for text as a visualization of thought. I thought the look of the overlapping text I had in my thought spiral project would be nice to explore here to see how related are your thoughts to a central theme (I prototyped with my blog posts for this). So how it works would be you give it a theme and then your thoughts on them then it would use the cosine similarity embedding values to determine the y position of the text from the theme and also the raw vector embedding values to determine the line height of each line from each other to see how close they are from each other and also the opacity to see when they overlap with each other. Also it requires login and saving these thoughts to the database (might build this out into a final project).

Also I tried to make it so that the opacity affected each word specifically but it didn't let me piece the sentences back together, it always rendered them separately cause I made each one an array and nested array for the sentence, so might take a second stab at this to try to figure that out.

(P.S Sorry this made me realize I write my thoughts as long run-on sentences, realised that might make it harder for you to read my posts)