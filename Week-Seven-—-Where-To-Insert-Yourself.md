# Where To Insert Yourself

_**Writing Assignment:**<br><br>_

_How can you best use yourself? What level should you insert yourself? Do you need to get very technical to understand the potential of computation. Will that distract you from identifying bigger handles and levers? Do you need to get done to the metal of a computer to truly understand the new possibilities of computation or are you better off using higher level languages, libraries, or just talking about it instead of making it. How will things like Github CoPilot or coding environments like Cursor affect your decisions. Can you identify of north star of what motivates your work._

***
**Writing Response:**<br><br>

For me, I come from a Design background, I took three years of an associate's degree in Design Communication, worked as a designer, started to get jaded with the design industry and when Covid hit, I went back to undergrad for design. In the 2 years of undergrad, it changed everything about the way I approached design, my school was first starting to implement Creative Technology and Computation In Design into the curriculum and it instantly drew me in. I thought I was gonna spend two more years doing brand design and making books but I ended up [learning p5 and arduino, pretty much the foundation classes here in ITP and I made various small projects around that](https://matthewlaujh.com/). From there I started designing installations, [my undergrad dissertation was an installation piece around affective computing-ish concepts](https://matthewlaujh.com/Hello-I-m-Here-Exhibition-2022) and [making art around understanding machine learning](https://matthewlaujh.com/Deconstructed-Colours-2023) and [using machine learning](https://matthewlaujh.com/Hey-What-s-Up-2022).

After undergrad I started working in creative technology and worked for places like R/GA and Accenture. My time at R/GA was a huge part of why I came to ITP — even all the way out there in the Singapore office, there was still a legacy of ex-ITPs working there or having worked there that I met and their time here inspired me to apply. The shared philosophies between R/GA an ITP were such huge inspirations of mine, I was reading Red's words and trying to have it shape my work even before I came here. My time there also influenced a lot about the way I approach creative technology. I think the level that I should insert myself depends on the complexity of a project.  In that fast pace agency setting, there really isn't time to dig deep into technical details although I wanted to. I had to learn new tools, fast, constantly and get things working. If I had free time then I would indulge and dig a little deeper. But when I moved to a consultancy I had more time with projects and that shifted to digging deeper and understanding how things worked and how much more I could push it. So to answer the question, it depends...there's no one way to think about that although the most important thing is understanding possibilities be it through watching tech demos or looking at projects and being able to dissect projects to see how they worked and understanding that so that I could apply it in my own work and lastly picking up skills fast.

With environments like copilot and cursor, the ability to pick up skills fast have never been faster. Because of them I'm writing code faster than I ever did, solving problems and squashing bugs quickly so that I can focus on making what I need to make instead of getting hung up over some detail. Used to need two screens to have documentation open on one and write code on the other, now I write code on my couch on my laptop. It's a different environment both digitally and physically. It's no longer how much time do I need to make this work, it's what am I making next? I know there are arguments that using these don't help you learn, but I find that it does, and it's not like it does all the work for you, half the time I'm still writing code and using autocomplete functions or the LLMs would mess up and through my own understanding I'm able to debug things. It's augmenting not replacing, I still have to learn how things work, I have to understand it but now at maybe half the time.



***
_**Making Assignment:**<br><br>_

_The general idea for this week is to go further with the idea of navigating high dimensional space like embedding space or latent space._

_Try to find an interesting notebook and run it in Google Colab. In the progression of this class we would need notebooks is for interpolate between two embeddings to find and intermediate creation between two points which we can’t do yet in Replicate. But you might find other notebooks more interesting. Google around and what you find._

***

**Making Response:**<br><br>

Went a different way with making this week — slight deviation of the assignment. I decided to experiment with running and training models locally on my MacBook using huggingface's built-in functions to do it.

Running a model went pretty simple; it was just downloading the model and running a couple of lines of code in a Python notebook. Training a model was more complicated. The [original documentation](https://huggingface.co/docs/diffusers/tutorials/basic_training) was set up for PCs with GPUs so I had to dig through the documentation [on other functions written by hugging face just to find a line that says "--cpu" and "device = torch.device("mps") if torch.backends.mps.is_available() else torch.device("cpu")"](https://huggingface.co/docs/accelerate/en/usage_guides/mps) to get it to work.

Loading Stable Diffusion Locally
![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/loading_model.png)

Running Stable Diffusion Locally
![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/using_model.png)

First attempt to train a model following huggingface's tutorial I only did 5 epoch so the results were kinda bad but I wanted a quick result, this took 18 minutes to run.
![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/training_model.png)

Second attempt to train a model I ran 50 epochs as suggested in their code example and it gave the ideal results. This time it took 85 minutes to train the model. I also concurrently ran this on a google colab notebook and that took about 75 minutes to train the same thing, although I think I have not found the way to utilize the silicon GPU and tensor cores of my MacBook yet so it's not exactly optimized, will have to look into this further. 
![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/training_model-2.png)

![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/training_model-3.png)

Feeling a little more confident I found the script to create datasets and tried creating a model with photos from a trip to Japan a couple years back.

![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/dataset.png)

Results were iffy but I think if I did more epochs training it would be better but I don't have time to run it now, maybe I'll run it overnight. Smaller dataset took 50 minutes this time.

![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/training_model-5.png)

![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/training_model-4.png)

Also this is the first time I've seen my computer struggle and fans started to turn on
![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/ff5fefef8c638d936d255d460006ba664c7f1956/week7/documentation/activitymonitor.png)

![](https://github.com/matthewlaujh/itpnyu-sharedminds/blob/115b67d4ebd9349e6e7c58b137401f71ac195367/week7/documentation/activitymonitor-2.png)
