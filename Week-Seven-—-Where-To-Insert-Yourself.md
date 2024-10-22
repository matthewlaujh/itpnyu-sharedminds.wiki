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

Went a different way with making this week — slight deviation of the assignment. I decided to experiment with running and training models locally on my MacBook using huggingface's built-in functions to do it.

Running a model went pretty simple; it was just downloading the model and running a couple of lines of code in a Python notebook. Training a model was more complicated. The [original documentation](https://huggingface.co/docs/diffusers/tutorials/basic_training) was set up for PCs with GPUs so I had to dig through the documentation [on other functions written by hugging face just to find a line that says "--cpu" and "device = torch.device("mps") if torch.backends.mps.is_available() else torch.device("cpu")"](https://huggingface.co/docs/accelerate/en/usage_guides/mps) to get it to work.