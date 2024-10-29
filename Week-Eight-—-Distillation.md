# Distillation

_**Writing Assignment:**<br><br>_

_It is time to return to earth’s orbit. We have been exploring the hight dimensional character of your’s (and other’s) “inner space”, as captured by the embedding space of machine learning networks. Now let’s render this in a way that your humble primate body using your 2D laptop can understand. At the intersection of your inner space and outer space is computer interface._

_Distilling many dimensions to a few (and back) is a great challenge of computer interface and visualization tools. More generally the culling from the overall possibilities of thought to the important few is the main challenge of communication in general with words putting simple labels on the complex world. Going from many things to fewer things is the great offering of machine learning models. We will be considering rendering high dimensions in few dimensions for the next two weeks._

_Does 3D space help you think? Would more spatial metaphor in computer interface help you organize and inspire your thoughts? Does placing items in a a particular place help you remember and be able to recall it. Does the spatial affordances immerse help to you in an activity. Does spatial metaphor feel more real and thus become more convincing. Is there a part of your body that will only accept things as real if the are presented in a spatial form?_

***
**Writing Response:**<br><br>

I don't think I like 3D space, haven't found an interface that works for me. Maybe I just don't like options, with 3D spaces it gives you more options than you really need to get something done. Especially 3D web stuff like it's cool "ooooooh orbit control" I can fly around and find things but wouldn't it be easier to just go CMD+F? or scroll hard in a direction on your mouse wheel? But maybe I just enjoy the flatness of things. I do photography in some capacity, and everyone always talks about things like depth of field or capturing a space, but I tend to favour flatter compositions, blending the foreground with the background, almost collage-esque, for lack of a better word, the Wes Anderson aesthetic of composition. And don't get me wrong I do enjoy Wes Anderson films but at some point they almost feel too flat to me, I think this just depends on the medium and the amount of use within a given period. Did I just contradict myself? I don't quite know. Or maybe I just see the world in a more flat binary view to some extent and that influences my aesthetic choices. I was trained in swiss style — brutalist to some extent so maybe I just see boxes everywhere, I know that the world is 3D and I navigate the space as such but when I get behind any form of interface, be it cameras, screens, sunglasses, everything just compresses into 2D. There's just so much going on everywhere wouldn't it be nice to just compress everything every once in a while to make things easier to understand?

Foer was talking about remembering and feats of remembering and what I like in an interface has always been the ones where I could remember everything without thinking about it. In some sense there is essence of a memorization system with muscle memory. Between shortcuts and interface icons, there is a pseudo "3D" thing going on in some sense. For example, I used to use Adobe Indesign a lot and had my own customized layout of the interface, shortcuts at the back of my hand. But even though the shortcuts and interface had no direct link with each other, even when I used it on another person's computer that had a different interface, it just felt foreign to me, it would take multiple attempts to get the right keyboard shortcut even though it wasn't something I was looking for on the screen, even the difference between keyboard sizes and types would trip me up. But where memorization came back into play was I had some sense of association with a key or a specific spot or hand motion, just like a feeling and with that I could find my way back to the functions that I needed.

Never quite liked the minority report interface, maybe just the "screen" stuff, it always looked like there was too much going on, but I get the design choices because of the time and trends of the time it was designed. And it's gotten a lot more complex in film with like iron man and stuff where it's 3D you can go into it and it fits around you and stuff and that's cool but is that what we need in daily life? These feel so much like edge cases, maybe engineering or healthcare but not everyday use? But hand interfaces were quite interesting at some point, and they're getting more sophisticated in recent years, but don't you think that there's a lot to remember? I never tried these hand interfaces so  just speaking from assumptions but I guess Apple tried with their spatial computing interface and discrete motions, which makes it easier (in a sense) to do more with less but is that limiting that "3D space" that you have to work with? Don't have an answer on this until I get to try them. But don't get me started on the joystick controllers that other VR headsets have to work with I really hate those, I'd rather risk carpal tunnel working with a trackpad slouched on my couch. This video was from 14 years ago and what they showed was impressive but where has it led, do we see anyone really working with this kind of interface? Correct me if I'm wrong but I don't think so. It's just kind of excessive, and maybe less is more, or maybe we've just moved on to trying to use voice.



***
_**Making Assignment:**<br><br>_

_How can your computer interface expose more dimensions than swipe up ,down left right? Because you don’t yet have thousand of users, Generative AI is useful for creating enough different expressions to make this interesting, so try making a “God” button to generate words or pictures or both and then get an embedding for each. Never try to pass these off as real users to other people. Try using UMAP to depict the your multidimensional embedding space within the 2D or 3D limitations of your laptop. Consider looking at other visualization tools like the Toxiclibs physics library to make force directed graph._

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

Second attempt to train a model I ran 50 epochs as suggested in their code example and it gave the ideal results. This time it took 85 minutes to train the model. I also concurrently ran this on a google colab notebook and that took about 75 minutes to train the same thing, although I think I have not found the way to utilize the silicon GPU and ram of my MacBook yet so it's not exactly optimized, will have to look into this further. 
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
