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

I've got this love-hate relationship with social media right now. I still spend probably a whole hour or more (probably more) just consuming brain rot content and keeping up with my friends's lives but I also really hate it? I haven't posted on my main Instagram feed in probably 8 years but I still post stories like everyday — multiple stories in fact. Social medias have come and go but I still haven't used any of the newer ones, kind of just stuck to Instagram. I used to have Twitter and Snapchat so if we think about it I had the main core platforms from that era, but they kind of died atleast within my community. I guess I have Linkedin too if we're counting that, but it's just for work purposes, although recently it's been a good way to keep up with what's happening in the industry, like new AI technologies and stuff (when you cut through the fluff) but I consider it work and it's not really social media for leisure purposes. I didn't have Vine (that came and left), never downloaded Tiktok cause I probably will see the same thing on Instagram as well so what's the point (people argue that the "algorithm is better" and "there's better content" but does that matter? I don't really think so. Maybe I just hate the permanence of things, that's why I like to post stories but not posts. But it's not like I only view stories and not reels or posts, I still kind of enjoy them equally. Are stories — news? They're gone in 24 hours, just like how news "might" become irrelevant after some time. And people use them to post updates in their lives, that's kinda like news right? So does that make posts — other written material (books?)? I don't know where I'm going with this tangent, think this is probably something already studied by researchers trying to understand our addiction to social media.

But I'm still trying to understand why I like the non permanence for my own content but enjoy the permanence of other's content. Is this more rooted in how I am as a person? I don't like to share too much but I like to consume a lot? But I'm also not like a super private person, I think I'm quite open to sharing so is this also about curation and commitment, I used to have a very manicured feed where everything is curated and well edited and designed and thought through and at some point that became too much work and I stopped liking what I make/create/take photos of so I just stopped doing that altogether? I still take pictures, I still make things but they exist in my camera roll for me and sometimes they make it on my story. Maybe I'm just showing my best life and not my whole life, But I guess that's pretty much everyone right? Nothing wrong with that. But who would even have the time to show their whole lives, privacy aside, if everyone showed everything, when and where would we have the time to consume all of that content. Is showing everything showing nothing? Cause you'd probably just end up on a feed of someone sleeping or spacing out like I am right now while writing this blog. Not everything in life is interesting but could they be? I was reminded of this Japanese show that the truman show was based on and I watched clips of it (brain rotting on Instagram) and it was kinda sad but actually funny just watching the guy do nothing.

All that said there's actually one social media that I kinda liked the concept of, I know people who use it but I've never downloaded it and it's BeReal, kind of a meh name and the execution of it was kinda ok but it basically sends you a notification at a random time during the day and you have to take a picture with your front and back camera at that time and post it, so you can't curate that (although I've known people who tried to always make things look good within the one minute buffer you have) and you had to post that day to see what others posted. Which is I guess a pretty cool concept at the time of highly manicured Instagram feeds (it came out a couple of years ago), but the novelty of it wears off really quick and you're kind of over it that's why I never downloaded it. I thought about it and realised that I would probably be super annoyed by it in like 5 days or something.

And then there is basically every kind of social media out there right now, just the other day I think Justine was telling me about how she was somewhere and someone was pitching an AI algorithmic social media that reads your Spotify feed and then matches you with people or something like that and I'm just like why. Not that I want social medias to be monopolized by big tech but having just Instagram is kinda enough for me at this point I really don't see myself using anything else. So it's really hard to think of a social media to design. But maybe an interesting one could be something that you can blog on it or write points about a topic then it matches you with someone with an opposing view and you could hash it out with them to find some common ground or arrange a fight (to the death). Although this just sounds like a very bad idea considering internet trolls and cyberbullying, but it could also help people talk about issues?

***
**Making Assignment:**<br><br>

_Try out this new capability of you have of being able to compare two creations and get a measurement of how alike they are. If your application is multi-user, allow people to find people who are like them or not like them. Maybe add a search button to your application. Try using embeddings model and then give an interface to depict how “close” different creations are to each other. Alternatively you can try structuring your data in JSON and using queries in Firebase._

***

***
**Making Response:**<br><br>

[Link to live site](https://matthewlaujh.github.io/itpnyu-sharedminds/week6/index.html)

Rehashed an idea that I've explored before regarding thought spiral at least visually. Before ITP I worked on a [project that visualizes the thought spiral that happens in your head](https://matthewlaujh.com/Hey-What-s-Up-2022). Wanted to use embeddings in a different way here, I thought of using it to generate layout for text as a visualization of thought. I thought the look of the overlapping text I had in my thought spiral project would be nice to explore here to see how related are your thoughts to a central theme (I prototyped with my blog posts for this). So how it works would be you give it a theme and then your thoughts on them then it would use the cosine similarity embedding values to determine the y position of the text from the theme and also the raw vector embedding values to determine the line height of each line from each other to see how close they are from each other and also the opacity to see when they overlap with each other. Also it requires login and saving these thoughts to the database (might build this out into a final project).

Also I tried to make it so that the opacity affected each word specifically but it didn't let me piece the sentences back together, it always rendered them separately cause I made each one an array and nested array for the sentence, so might take a second stab at this to try to figure that out.

(P.S Sorry this made me realize I write my thoughts as long run-on sentences, realised that might make it harder for you to read my posts)