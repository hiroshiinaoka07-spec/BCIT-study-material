# Transcript: midterm_debriefing.mp4

- Source: `C:\Users\hiros\BCIT-study-material\Algorithms\no-week\midterm_debriefing.mp4`
- Duration: 00:48:44
- Segments: 476, screenshots: 66
- Whisper model: `large-v3` (auto-generated; may contain recognition errors)

## [00:00:00]

![screenshot at 00:00:00](frames/frame_0001.jpg)

`[00:00:00]` I'm going to try to do a little midterm review video here to help people understand what I was `[00:00:04]` expecting on various questions. We'll see how it goes. My setup is a mess. I hope my audio is okay, `[00:00:09]` etc. Okay, question one. So what's going on here? So you have to actually trace this code. There's `[00:00:18]` a question about tracing. That's the point of this question. There's a major skill that we `[00:00:25]` talked about repeatedly, and that I expect you to be able to do and will be tested on the final `[00:00:29]` again. And so basically, you have to notice that this while loop goes around and around and around, `[00:00:35]` you can feed this data here in, then you go, okay, if you need to, if you need help doing it `[00:00:43]` on pencil and paper, you can't just do it in your head, that's fine. You might make a kind of a

## [00:00:45]

![screenshot at 00:00:45](frames/frame_0002.jpg)

`[00:00:48]` table like this. You've got the data, you've got left, you've got right, you've got data left. `[00:00:58]` And you've got data, whoops. `[00:01:01]` Data. Okay, hang on. Beep. Data. Right. Right. And so this is not going to work with this tool. `[00:01:17]` I better go to, is that the text tool? Yes. Okay. So you're like, okay, before this runs here, `[00:01:22]` I've got 8, 2, 3, 4, 5, 6, 1, 7. What the hell is happening? Okay. In fact, I think we're just `[00:01:29]` going to try to do all of it in this text box. That will suck less. And left is equal to zero.

## [00:01:30]

![screenshot at 00:01:30](frames/frame_0003.jpg)

`[00:01:34]` And what's right? Right is the length of the data minus one. The length of the data is, `[00:01:37]` 8. So it's 7. So it's data at left. Data at left is 8. What's data at right? Data at right is 7. `[00:01:45]` Then I say, go into the while loop. Does the while loop run? Yes. Does the if happen? Well, `[00:01:52]` what's data left? Data left is 8. What's data right? Data right is 7. Is 7 greater than 8? `[00:01:58]` Yes, the if happens. And then we do the swap, right? And so the only possibility here is you `[00:02:02]` can't read that swap. But I feel like most people got this wrong. `[00:02:07]` Had some idea there was swapping happening. And then we are going to increment left and right. `[00:02:12]` And so after this swap, I guess, we can tell that,

## [00:02:15]

![screenshot at 00:02:15](frames/frame_0004.jpg)

`[00:02:17]` is this going to work? It is going to work. Oh, that's not what I want. Well, whatever. `[00:02:30]` That's not what I want. This is not very helpful. `[00:02:32]` So after the swap, it says this, right? And then we know that left gets plus 1, `[00:02:46]` plus equals 1. And right gets minus equals 1. And so if you just go through this step by step, `[00:02:51]` OK, what is data of left? So left is 1. So data of left is the 2 there. Can you see my pointer?

## [00:03:00]

![screenshot at 00:03:00](frames/frame_0005.jpg)

`[00:03:00]` I think you can. That's this 2 right here, right? `[00:03:05]` data of right? Uh, well, right is six. And so data six, zero, one, two, three, four, five, six, `[00:03:13]` the value at D of six is the one is two greater than one. Oh, sorry. Do we, do we go around the `[00:03:21]` while loop? Um, that actually happens before the calculate the data is, but do we go on the while `[00:03:27]` loop is left less than right? Yeah. One is less than six. So we were on the while loop does the `[00:03:31]` if trigger is two greater than one. Yes. And so we do the swap, right? And after the swap here's `[00:03:37]` before the swap, I'm just copying it out again so that I don't have to do that mess with copy `[00:03:41]` pasting after the swap, we swapped the two and the one, but on the next rounds, you're going to

## [00:03:45]

![screenshot at 00:03:45](frames/frame_0006.jpg)

`[00:03:49]` find that we do not swap the three and the six, and we do not swap the four and the five. And so `[00:03:53]` this ends up being your answer. And that's the first question. It's a tracing question. You need `[00:03:57]` a methodical plan for getting through tracing. I think that writing out, um, you know, writing `[00:04:05]` out all the, all the stuff you care about, like this is an option. I guess one other thing I'll `[00:04:08]` say is, um, uh, the question is what is printed, right? And, and, and so what gets printed, `[00:04:15]` whatever value is in data when this is done. So, so what you were being asked is when I get to this `[00:04:21]` line, what is in the variable called data? Like that's what, like what is printed? Like all this `[00:04:29]` shit is not printed. This is thinking, right? So when you're done, you know, you have to have a

## [00:04:30]

![screenshot at 00:04:30](frames/frame_0007.jpg)

`[00:04:33]` nice big, `[00:04:35]` answer, right? Or you have to be like, um, oh, I put a, where's my, I think, oh, you know, oh, `[00:04:40]` I put a, and I'm, I'm somewhat charitable about this, but if I really can't tell which part is `[00:04:49]` your answer, then you're getting marked on the worst of the things that I think could be your `[00:04:55]` answer. Like, like, like I'm not trying to be mean about it, but you're not allowed to just `[00:04:59]` write down all the answers that you can think of. And then just expect me to pick the best one, `[00:05:03]` right? Like if I'm like, you know, uh, `[00:05:07]` how many provinces are there in Canada? And you just like write down every number you can think `[00:05:11]` of. And then I'm like, well, no. And then you're like, well, 10 is on, is on the page, dude. I'm

## [00:05:15]

![screenshot at 00:05:15](frames/frame_0008.jpg)

`[00:05:17]` like, no, I don't care. Right. So you need to be able to indicate which one is your answer. And `[00:05:22]` the answer to this is just the final value of data when the print happens. And that's because `[00:05:28]` of what it says here. Like you're, that's not something you're supposed to guess. That's the `[00:05:31]` question. And I'm, I'm belaboring this because over the various questions that I, `[00:05:37]` that I've created, including this one, there's some people who just didn't write down an answer `[00:05:43]` in a, in a useful way. And that makes it hard to give you full marks as in, I'm not going to. `[00:05:49]` Okay. Let's see about question two. I thought question one was a pretty easy question and `[00:05:55]` mostly people got it. I also thought this was a pretty easy question and mostly people got `[00:05:58]` most of it. Um, all the leaf nodes, let's see. So this is really just a, did you, oh,

## [00:06:00]

![screenshot at 00:06:00](frames/frame_0009.jpg)

`[00:06:04]` let's see if I can hang on. Hang on. Uh, can I sort of occurred to me, `[00:06:09]` maybe I could just go for a more size. That's what he said. Oh, I shouldn't do stuff like that `[00:06:15]` in a recording. Um, list all the leaf nodes. Okay. So the leaf nodes are these ones. I think `[00:06:24]` most people got that. What is the depth of node N? So that's the distance from the root in edges. `[00:06:30]` One, two, three, the depth of known N is three. Let's just erase all that crap. `[00:06:34]` And right in the three, what's going on? I don't entirely like, `[00:06:40]` what I don't like is not being used to the operating system. I'm used to, right. But I, `[00:06:44]` again, trouble. Okay. What is the height of the subtree rooted at B? So the subtree rooted at B

## [00:06:45]

![screenshot at 00:06:45](frames/frame_0010.jpg)

`[00:06:49]` is this, that's a bit of a niche thing, but it was in your video, I believe. Um, `[00:06:55]` and so the height of this tree is the longest trip to a leaf and counted in edges, right? `[00:07:01]` So one, two, three, four list all the ancestors of node L. So that's L it's `[00:07:13]` a little bit more of a niche thing, but it's a little bit more of a niche thing, right? `[00:07:15]` You just keep going up. If you answered in any order, I'm not concerned with the order. `[00:07:18]` If you answered a B F K whoops, what's going on? If you answered a B F K I gave you the `[00:07:27]` answer, the point. `[00:07:28]` And if you answered a B F K L I gave you the point because in the video I said that people

## [00:07:30]

![screenshot at 00:07:30](frames/frame_0011.jpg)

`[00:07:34]` will answer that differently depending on circumstances. So I will take either of those. `[00:07:39]` Um, how many nodes are in the subtree rooted at D? This is the subtree root at D. How many `[00:07:42]` nodes are in the subtree rooted at D? How many nodes are in the subtree rooted at D. `[00:07:43]` Is there a, is there a, is there a point where you can write the sub tree and then write the sub tree as well? `[00:07:44]` are in this subtree, five, right? One, two, three, four, five. List all the siblings of node K. `[00:07:57]` Here is K. It has only one sibling. That is J. That's the worst J I've drawn in a long time. `[00:08:07]` Okay. And that is question two. Here's question three. Okay. So this is, I guess the first thing

## [00:08:15]

![screenshot at 00:08:15](frames/frame_0012.jpg)

`[00:08:18]` is some people wrote a bunch of code that would never run on a linked list with, you know, stuff `[00:08:29]` like that. That's list code, not linked list code. So, you know, read the question. I feel like `[00:08:35]` the amount of people who lose marks just because they're not really reading is crazy. `[00:08:39]` Linked list. This is a linked list node. Adjacent nodes. `[00:08:45]` Linked list. This is a picture of a linked list. Nodes. `[00:08:51]` And I guess right here, it just says list. So, you know, this is the one thing that, `[00:08:56]` but right here it says, do not modify the linked list or convert it to a Python list. `[00:08:59]` So there were lots of hints here. So I, you know, I, I, I, I am sorry for the people who got it

## [00:09:00]

![screenshot at 00:09:00](frames/frame_0013.jpg)

`[00:09:06]` wrong, but only sorry in the sense of I'm sad that bad things happen. And so a lot of people `[00:09:14]` kind of got that. We have to do some kind of a loop through like a, an iteration, right? So this `[00:09:19]` is I guess, let me back up. `[00:09:22]` This is a code design question, right? This is a, can you design a solution to a problem? `[00:09:29]` And this is a fairly simple near transfer problem because it is very, very similar `[00:09:35]` to several lab questions, right? So if you understood all the lab questions, `[00:09:41]` you should be able to mostly write this at least getting most marks, if not full marks,

## [00:09:45]

![screenshot at 00:09:45](frames/frame_0014.jpg)

`[00:09:45]` right? And so what are we going to write here? We're going to write something about, um, `[00:09:51]` I'm just spitting this off the dome. `[00:09:52]` So I'm probably gonna do something stupid. I don't know, man, what do I want? Oh my God. `[00:10:00]` Okay. Well, let's just see what I get. See if it's okay. Um, okay. So we're going to write `[00:10:08]` something like, um, and you can use self or head. It's not going to matter. Like you can't even tell `[00:10:11]` the difference in the code. Um, so we're going to write something like, um, while, um, head, uh, `[00:10:23]` next is not none. And you don't have to write the, `[00:10:26]` is not none. `[00:10:26]` Uh, I guess we're going to need a kind of cool zero at the beginning. Um, I like to tell myself

## [00:10:30]

![screenshot at 00:10:30](frames/frame_0015.jpg)

`[00:10:35]` that I touch type flawlessly, but when I have a microphone stand between my face and my keyboard, `[00:10:40]` somehow I make more typos embarrassing. My mother would be so disappointed in me. `[00:10:46]` Um, while it is not none, right. And so we're going to maybe count, maybe not. Right. And so `[00:10:50]` after, well, just, I'll just put that aside for a second. And then we're going to go, um, head `[00:10:54]` equals head dot next. And then we're going to write something like, um, while head is not none. `[00:10:56]` And that, um, you know, moves the head marker along to the next one. And so what I've written `[00:11:01]` here, you know, these two lines here, this is just the basic traversal code that you used in like `[00:11:07]` almost every lab question. Right. And then we're just going to sort of say, you know, if, um, head `[00:11:13]` dot value plus head dot next dot value, something like that. Um, right. And so, you know, you have

## [00:11:15]

![screenshot at 00:11:15](frames/frame_0016.jpg)

`[00:11:27]` to, you have to understand that this sort of syntax is going to be going to be going to be going to be `[00:11:31]` syntax is how you, why can I not select like, really like this? Oh, I guess this is not the `[00:11:38]` year of the Linux desktop. Um, so what if I shift and right arrow? No, can't select inside one of `[00:11:46]` these text boxes. That's really helpful. Thank you. Um, so this kind of code over here, um, `[00:11:55]` I should probably change this. Oh no. What happened? Can I change this font size?

## [00:12:00]

![screenshot at 00:12:00](frames/frame_0017.jpg)

`[00:12:01]` that's helpful. Um, I really would like a monospace font. I don't know. This says it's `[00:12:08]` monospace. Okay. That looks a bit, a little bit more like code. We've popped up another, `[00:12:15]` like, why not? Right. Um, so this kind of code here, head dot next dot value, `[00:12:23]` you can't do that. If next is none, that would crash, but we know that next is not none. That's `[00:12:28]` what it says in the while loop. Right. Um, and so, yeah, just something like this, obviously I `[00:12:33]` haven't done a return yet. Um, something like this, um, external distraction distracts me and

## [00:12:45]

![screenshot at 00:12:45](frames/frame_0018.jpg)

`[00:12:46]` I forgot what I was saying, but I think I was done this question so that, you know, this is just the `[00:12:50]` kind of function you write. What else do I have to say? Let's see. I can't think of anything else. `[00:12:55]` I can't think of anything else to say. So I would encourage you if this seemed difficult to sort of `[00:13:00]` consider how you could have, um, `[00:13:05]` read the, `[00:13:06]` the linked list lab questions sort of with more detail and thought that would be the place to `[00:13:15]` learn this. Okay. Question four. I used to have a process for making quizzes and exams that had `[00:13:26]` more nerd cred, but lately I've been trying to do it just with Microsoft word in the cloud,

## [00:13:30]

![screenshot at 00:13:30](frames/frame_0019.jpg)

`[00:13:32]` which is dumb, but at least when I lose my laptop, it still works. So I guess it worked `[00:13:36]` out this semester. And now we have to look at, um, red squiggly is in the code because `[00:13:43]` obviously this isn't good English. Well, no shit, except color is good English. You imperialist `[00:13:48]` mumble, mumble, mumble. Anyway. So you should know how to do these, right? You're supposed `[00:13:56]` to know the process for this. Um, many people think that length is linear. I don't understand `[00:14:02]` what is going on with that. Uh, length is not linear. One, one. Um, this is going to go around `[00:14:09]` N times that costs one. This is going to go around N times. You need to know the `[00:14:13]` cost of append. That was one of the things you were told to memorize. That's linear.

## [00:14:15]

![screenshot at 00:14:15](frames/frame_0020.jpg)

`[00:14:18]` Append is one. Whoops. That doesn't look like a one, one. Um, this goes around N times. This `[00:14:25]` goes around N times. This goes around once. I mean, it goes around three times, but we know `[00:14:28]` that three and one are the same number for this purpose. Um, this if here, um, I guess I was also `[00:14:38]` mystified that, uh, and again, as I have said in class, I don't understand whether this is your `[00:14:43]` fault or somebody else's fault, but I don't know why people can't read this code. Um, uh, it's just `[00:14:54]` a list and a list and a list. And so you access the first list, then you access the next list in `[00:14:58]` the access next list. And I assume that by the time you're watching this video, everybody who

## [00:15:00]

![screenshot at 00:15:00](frames/frame_0021.jpg)

`[00:15:02]` can learn this has learned this because we've talked about it since then, but there was apparently `[00:15:07]` some confusion during the midterm. And I'm sad to hear that anyway, doing this. If you know, `[00:15:11]` you have to look all this stuff up, but, um, looking stuff up by, `[00:15:15]` index in a list is, uh, one, if you look all this stuff up and that's one, and you have to do the `[00:15:20]` less than, and that's one, there's a bunch of ones. I don't know, man. Uh, there's also one, `[00:15:26]` there's a whole lot of ones there. And so then we're going to kind of go, okay, all of this is `[00:15:30]` one and all of this is N and all of this is N and all of this that's out to here. No, sorry. I just `[00:15:38]` lied. This was a lie. Sorry. This is N squared, right? Cause it's N times N.

## [00:15:45]

![screenshot at 00:15:45](frames/frame_0022.jpg)

`[00:15:46]` But N squared times, I'm sort of like not drawing this in the best way. `[00:15:52]` N squared times one is still N squared. Then the next one out `[00:15:59]` is N cubed. And then the next one out is that's a cubed. Next one is N to the fourth. `[00:16:09]` Now you're also going to do this one, which is N. And then this one, `[00:16:15]` which is n squared and so now we've got a value for this and this and this and this and this `[00:16:22]` right that's one one and no sorry that's one one n squared n to the fourth that's supposed to be a

## [00:16:30]

![screenshot at 00:16:30](frames/frame_0023.jpg)

`[00:16:32]` two and a one right and so these are all biggest one wins and so over here that's a four right `[00:16:44]` there over here we get n to the four and that's your answer and with better penmanship than me `[00:16:52]` i hope you can you know just kind of crank this out as fast as that this should just take a minute `[00:16:57]` or two um i mean you know i like reading the question takes a couple minutes like i you know `[00:17:04]` i understand that reading the question is not free i already know the question once you've finished `[00:17:08]` reading the question it's just like like under a minute and then you come back and read it again

## [00:17:15]

![screenshot at 00:17:15](frames/frame_0024.jpg)

`[00:17:15]` later to double check `[00:17:16]` your work um you must show your work to receive credit simply writing the big o without adequate `[00:17:20]` supporting work will earn zero marks um let's see what do people do um if you don't combine these `[00:17:25]` things in the right order so for example um some people decided to combine these two things `[00:17:30]` and then combine these two things and then you know other stuff like i i don't understand `[00:17:37]` um very specific versions of that could be close enough that i would still give full marks `[00:17:45]` but um `[00:17:46]` like if you're combined crosses like this kind of in out in structure um that cannot be right um `[00:17:55]` so there was a yeah uh there were some people who um i mean i i you know just didn't do all this

## [00:18:00]

![screenshot at 00:18:00](frames/frame_0025.jpg)

`[00:18:07]` stuff like you were told and i guess some people just wrote some algebra and if i thought the `[00:18:16]` algebra was really really clear then i might under some circumstances give marks but i really wish `[00:18:21]` um people would just you know watch the videos and do um what i've asked but `[00:18:33]` i i apologize for sounding salty that's not constructive okay okay so this is the memory `[00:18:42]` diagram question i'll just make it this big and then use this upper area here now this question

## [00:18:45]

![screenshot at 00:18:45](frames/frame_0026.jpg)

`[00:18:49]` is a lot of work to get right i'm probably going to screw it up here it's going to be hilarious `[00:18:55]` okay so `[00:18:55]` it's a lot of work to get right but it's a lot of basic steps that we did in some detail and a bunch `[00:19:02]` of people did stuff that's just like you did not pay attention to like weeks of quizzes like weeks `[00:19:09]` of lectures the whole video like it's just really uh emotionally challenging for me trying to figure `[00:19:19]` out like what do with people who are sad that they didn't get grades but just clearly aren't `[00:19:22]` you know covering in the material so if you wrote you know data `[00:19:26]` um `[00:19:26]` and then an arrow and then you put a list inside a list i don't have to read the rest of the

## [00:19:30]

![screenshot at 00:19:30](frames/frame_0027.jpg)

`[00:19:33]` question this is this ain't this ain't the play i mean i did keep reading but um you can't put a `[00:19:40]` list inside a list that's not a thing um what else can't you do uh so that is just a real easy thing `[00:19:47]` you can't do um you can't do you know if i've got i'm just writing something here this is not exactly `[00:19:56]` from the question you can't do this you can't point to part of a list you can't have two arrows `[00:20:08]` leave one spot you can't have an arrow leave a spot that also has a number in it like all `[00:20:13]` those things mean i can't give you points those are all just totally broken you can

## [00:20:15]

![screenshot at 00:20:15](frames/frame_0028.jpg)

`[00:20:18]` drop this stuff into python tutor and just run the damn thing and you'll get a correct answer `[00:20:25]` let's see if i can get a correct answer right now it'd be funny if i can't right so i might as well `[00:20:29]` have fun okay so i'm gonna put the two five here and i'm gonna put the nine here and i'm gonna put `[00:20:36]` the and then i'm gonna say okay that one goes to there that one goes to there and that one goes to `[00:20:49]` there that's in a list of three elements and that's data right and then left is a list with `[00:20:58]` i mean it's already a absolute nightmare list is sorry left is a list with

## [00:21:00]

![screenshot at 00:21:00](frames/frame_0029.jpg)

`[00:21:04]` the left has two elements the first one points to data two well data two is this bottom one down `[00:21:13]` here the next one points to data zero which is this one here and then right points to data one `[00:21:27]` which is that there okay okay so now we're going to do left 1 0 equals right 0 okay so i'm going `[00:21:38]` to find right 0. `[00:21:39]` right 0 is the 9. i put that into left 1 0. so left 1 is here so left 1 0 is here so that's my

## [00:21:45]

![screenshot at 00:21:45](frames/frame_0030.jpg)

`[00:21:50]` i'm going to replace that 2 there with a 9. i'm going to go read um whatever left 0 is okay left `[00:22:09]` 0 is this arrow here and i'm going to put that into data 1. so data 1 uh is `[00:22:21]` i'm going to erase its old value and make it a reference to this thing

## [00:22:30]

![screenshot at 00:22:30](frames/frame_0031.jpg)

`[00:22:36]` write dot append so as we know write dot append increases the size of the list `[00:22:47]` i guess i'm actually just going to move this part more because i need the space `[00:22:50]` you couldn't do that on the pen and paper exam haha `[00:22:54]` okay right there's the space i need then i'm going to look up what's in left zero two okay `[00:22:58]` so left zero is this thing so i follow that thing down here i'm in here now zero two well the two is `[00:23:04]` this thing here so i'm gonna better shrink that a bit to make it fit it's real funny doing the

## [00:23:15]

![screenshot at 00:23:15](frames/frame_0032.jpg)

`[00:23:15]` copies with copy paste that's just freaking hilarious um okay that's my right dot append `[00:23:23]` and then data two one is right one okay so right one is this thing we just you know `[00:23:30]` so a 27 is what i've got for that uh data two one zero one two i'm down in here now it's this thing `[00:23:39]` here so this thing gets overwritten with a copy of this which of course is was also from here but `[00:23:47]` that we've like we've forgotten that by now i'm i'm just you know okay and then you could clean `[00:23:58]` it up if you wanted to you could you know rewrite the whole thing um just to make it legible so

## [00:24:00]

![screenshot at 00:24:00](frames/frame_0033.jpg)

`[00:24:04]` here's a few things to notice we had a whole classroom lecture we talked about how many `[00:24:08]` lists are created so i would encourage you to read this and see how many lists are created `[00:24:12]` and see if any new lists are created here right so that's a list `[00:24:16]` that's a list that's a list that's a list and that's a list five lists are created so if you've `[00:24:22]` got a number of lists other than five your answer is wrong what is the right answer i don't know man `[00:24:28]` but if you have a number of lists other than five your answer is wrong and then um `[00:24:36]` the aforementioned stuff like if you've got um like a number somewhere that also has an arrow `[00:24:42]` that's bad if you've got two arrows coming from somewhere like notice when i change this arrow

## [00:24:45]

![screenshot at 00:24:45](frames/frame_0034.jpg)

`[00:24:48]` i didn't just like leave the old one in place and add a new one um `[00:24:55]` you know like that's not like yeah and as we have discussed several times the reason we learned to `[00:25:01]` do these is because they help us understand what code will do rather than just fumbling around `[00:25:07]` um this kind of example of course is completely ridiculous exam nonsense it's but it's this `[00:25:13]` exactly the same skill as when you're trying to figure out what's really going to happen in some `[00:25:20]` room um so i think that if i recall correctly about 40 of the class got you know 75 to 100 `[00:25:29]` on this question something in that general range so we're already into the hard end of the exam

## [00:25:30]

![screenshot at 00:25:30](frames/frame_0035.jpg)

`[00:25:33]` to my sort of dismay i thought this was a gimme like honestly i put a whole bunch of points into `[00:25:40]` learning to memorize because they're both useful and they're a thing you can just learn like if `[00:25:45]` you don't learn algorithms you don't learn coding you just learn this thing you take an hour or `[00:25:49]` whatever. Learn my BS. Just practice as much as you want by using Python Tutor. Oh, what I should `[00:25:54]` do while I'm being a bit of a cranky jerk here is I should just, okay, I'm just going to pause. `[00:26:02]` I'm going to go open it in Python Tutors, put the code in there, run it, and then show you what it `[00:26:05]` said. Okay. What do we got? I am relieved to claim that I put them all in the same position so that

## [00:26:15]

![screenshot at 00:26:15](frames/frame_0036.jpg)

`[00:26:15]` we could, yeah, like I dragged them around so they're in the same place. I am relieved to point `[00:26:25]` out that I got it right this time. I say this time because look, this question is all very simple `[00:26:31]` steps, but I will admit that when I went to grade this question, I always make myself re-answer the `[00:26:36]` question. I don't, you know, I don't pre-generate a marking key. And when I went to, I mean, I do `[00:26:43]` generate a marking key, but I throw it away and then recreate it, you know. When I went to grade `[00:26:47]` this question, I got it wrong like three times and I could tell I was getting it wrong, but I was `[00:26:51]` just like, oh God, what have I done? So that was a little bit embarrassing. I didn't get it right `[00:26:54]` till the fourth time for the first variant that I graded. And then I think I did a little bit of `[00:26:59]` the second variant, but so, you know, that's an admission that this question was harder than I

## [00:27:00]

![screenshot at 00:27:00](frames/frame_0037.jpg)

`[00:27:06]` intended it for it to be, not in terms of the complexity of the concept, which I stand by, `[00:27:13]` but there were just kind of like more steps, like more fuss than I... `[00:27:17]` I really realized, which I hope you can get through with, you know, time. But I know that `[00:27:25]` many people haven't practiced enough to be able to do it quickly, just all the material. And so `[00:27:31]` time is a bit of a precious resource for you. So that was a bit of a, in that respect, I feel `[00:27:38]` not super amazing about that question, but otherwise, you know, like the time it took to `[00:27:43]` get it right and I was standing, I don't know. I,

## [00:27:45]

![screenshot at 00:27:45](frames/frame_0038.jpg)

`[00:27:47]` I would really encourage you to be available to nail these every single time come final exam. `[00:27:53]` And, you know, you can just make stuff up and try to get it right. And then put it in a Python tutor `[00:27:59]` and see you did. And by the way, I mean, this is just a screenshot, but you see this move and hide `[00:28:03]` objects thing down here. When you click that once you can start dragging them around. And so if you `[00:28:07]` put them in a different place from in your, in your hand diagram, which of course you will, then `[00:28:12]` you can like drag around a bit to help it suck a little bit less when you're trying to figure out `[00:28:16]` if your answer was right. `[00:28:17]` Okay. This is again, a memory diagram question, but instead of being about lists, this is about

## [00:28:30]

![screenshot at 00:28:30](frames/frame_0039.jpg)

`[00:28:36]` linked lists and, uh, nothing in here really says that, um, you're expected to be able to notice it. `[00:28:43]` Of course, there was a question a few steps ago that mentioned that linked lists look like this `[00:28:47]` in case you needed a hint. So each one of these is an object. And we learned in, I don't know, `[00:28:54]` week four, maybe that we're going to want to draw our objects, `[00:28:58]` like this. Now I'm just going to write V and N because I'm trying to draw with a mouse and it `[00:29:02]` sucks and I want to make it legible. So we're going to have, um, in fact, I'm not even going `[00:29:09]` to write the V and the N anymore. Ha ha ha. Do as I say, not as I do. Ha ha. Okay. So G F K B M.

## [00:29:15]

![screenshot at 00:29:15](frames/frame_0040.jpg)

`[00:29:23]` You know, some people just like put a line like this. Like, I don't understand why you do that. `[00:29:28]` Like for one thing it's asymmetric. You can't, that's, you know, you, you make it, that makes `[00:29:32]` it look like it's metric, but another thing, like you're going to need more detail to do the `[00:29:36]` question. Like if this was a different kind of a question, I can understand why you would just `[00:29:40]` write arrows like this, but you can't finish the question. If you do that, it's going to, `[00:29:44]` it's going to mess you up. So you actually have to do this kind of thing. Otherwise `[00:29:50]` it's going to go bad for you. Okay. So we have this head thing here. Um, yeah. `[00:29:58]` H here. There is no variable called head dot next. That's not a thing. You don't need to write,

## [00:30:00]

![screenshot at 00:30:00](frames/frame_0041.jpg)

`[00:30:04]` you know, H dot N here and H dot N dot N. Um, I'm not going to penalize you for it. `[00:30:10]` Maybe you didn't think it was a variable. You were just keeping track for yourself. I think `[00:30:14]` that's a waste of time, but if it helps you sure. Fine. But, um, okay. Previous equals none `[00:30:21]` current equals head. So whatever's inside head, you know, don't do, don't do `[00:30:30]` this. That's not how memory diagrams work. You can't point to variables, right? We copy whatever's `[00:30:35]` in head into current. Okay. And then we're just gonna have to go around this loop many times. `[00:30:40]` Oh, and there's, by the way, there's a none there, or we can just put it inside.

## [00:30:45]

![screenshot at 00:30:45](frames/frame_0042.jpg)

`[00:30:46]` I'm going to know that'll confuse somebody. I'm just going to write the end. I was going to write `[00:30:50]` a different character, but it was just confusing. Okay. So we add a new variable following. `[00:30:55]` We find out what current dot next is. So current dot next is this. `[00:31:00]` So we're gonna go, okay. Following is this. Yeah. And then we're gonna set current dot next `[00:31:12]` to previous. So previous here is none. So now we have to do that thing you have to do in a memory `[00:31:16]` diagram where you have to, and somehow people screwed this part up less in this one, in the `[00:31:22]` previous one, they seem to, I don't mean the question overall. I mean like this part here, `[00:31:26]` where you remember to, and you could write your N in here, by the way, that would be fine. I don't,

## [00:31:30]

![screenshot at 00:31:30](frames/frame_0043.jpg)

`[00:31:31]` I don't care. Um, `[00:31:34]` write the none inside, put the none outside. This is none. Yeah. Okay. So we just did this `[00:31:42]` on the first go round previous equals current. Okay. Current points to here. So we need previous `[00:31:47]` to point to what current points to current equals following. Okay. I'm actually just gonna `[00:31:56]` delete current here just because it's in our way and put it over here. `[00:32:07]` Oh, that's the wrong tool. `[00:32:09]` Notice that we've broken the link here, by the way, but guess what? Figure that out. And so then

## [00:32:15]

![screenshot at 00:32:15](frames/frame_0044.jpg)

`[00:32:18]` we check while current is not none, uh, more than one person seems to have gone around this loop `[00:32:23]` once. Um, uh, maybe they didn't do exactly this thing, but they did something sort of like this. `[00:32:32]` And then they stopped here and that's, um, wrong. Uh, the while loop, you know, the current is not `[00:32:40]` none. It's current is this right now. And this is not none follow equals current. `[00:32:46]` Next. Okay. Oh, I'm just gonna redraw these a bit. Hang on. I just thought of a way to make this `[00:32:54]` clearer. Um, why is it every time I click that that happens. Okay. So following equals current

## [00:33:00]

![screenshot at 00:33:00](frames/frame_0045.jpg)

`[00:33:11]` dot next. Well, current dot next is this right. It goes here and then there, remember this little, `[00:33:18]` like a little next there, right? So following equals current dot next current dot next equals `[00:33:29]` previous. Okay. Current dot next. `[00:33:31]` this memory cell right here so that's going to point to previous well previous points to here `[00:33:37]` so this arrow here now needs to point around to here um that was this one

## [00:33:45]

![screenshot at 00:33:45](frames/frame_0046.jpg)

`[00:33:52]` previous equals current current equals following it's fun being able to like move the variable in `[00:34:07]` its arrow at least i'm getting some benefit from the way i'm doing it right like it's all these `[00:34:11]` ways that it's awkward doing it in paint but at least i get this as a benefit enjoy what you can `[00:34:17]` okay current equals following so i'm i've done this thing and now i go around the loop again `[00:34:22]` while current is not none is current none no current is pointing to uh to this node here `[00:34:28]` with a val element and a next element right and so following equals current.next okay well

## [00:34:30]

![screenshot at 00:34:30](frames/frame_0047.jpg)

`[00:34:36]` current.next is the fourth node so i'm gonna `[00:34:39]` um `[00:34:39]` um `[00:34:41]` current.next equals previous and so this just happens over and over again `[00:34:47]` until you're all like super bored right this is almost impossible to read but you know `[00:34:55]` i don't know if that's better it's jumping over the line okay `[00:35:01]` um current next equals previous and then we just do this shuffle thing again previous equals current `[00:35:11]` current equals following right so you can see that every time i do this i'm going to have to do this

## [00:35:15]

![screenshot at 00:35:15](frames/frame_0048.jpg)

`[00:35:17]` every time we're just like moving these along but in a particular order that lets us `[00:35:25]` fix this thing to go back so i'm just going to skip ahead this thing is going to point back `[00:35:31]` and this thing is going to point back and then these are going to all go like `[00:35:40]` this and now current is none and now we stop and then we do one more thing `[00:35:48]` oh god what did i do oh i did that oh that was kind of helpful `[00:35:51]` oh god what did i do oh that was kind of helpful `[00:35:51]` well tough um now the head `[00:35:57]` points to okay and what we've done is we've reversed a linked list so a few different

## [00:36:00]

![screenshot at 00:36:00](frames/frame_0049.jpg)

`[00:36:10]` people asked me in class about how to reverse a linked list and i kind of went uh whatever `[00:36:13]` this is like just a distraction um you're not really gonna pay attention to my answer blah blah `[00:36:20]` blah but then i thought you know what why don't i show them the code to reverse linked list and `[00:36:24]` they can prove that they can read the code so that's what this question was this question was `[00:36:28]` this is a question about both tracing like in question one and a memory diagram question `[00:36:35]` and the tracing is the hard part i would argue um but i mean i think more both for me the tracing is `[00:36:44]` the hard part like it's just a bunch of work uh and then also i think people who did not get the

## [00:36:45]

![screenshot at 00:36:45](frames/frame_0050.jpg)

`[00:36:50]` points for this more of them screwed up the tracing then screwed up the memory diagram but `[00:36:56]` some people just screwed up the memory diagram `[00:36:58]` and that's question six yeah that got a little drunk there for a sec okay question seven is a `[00:37:11]` tree traversal algorithm so you need to write a tree traversal otherwise you're not going to get `[00:37:16]` to the place you need to get to i will say that although some people failed to write a working `[00:37:21]` tree traversal uh you know and you should you should make sure you can do that uh i will say `[00:37:29]` that i'm not sure that too many people

## [00:37:30]

![screenshot at 00:37:30](frames/frame_0051.jpg)

`[00:37:36]` like did something like i don't know how to say this in previous semesters `[00:37:41]` some people wrote some really goofy stuff i'm just like did you know `[00:37:48]` and there wasn't too much that here um that was nice `[00:38:01]` okay so let's just real write out a treat for us real quick and then figure out how it helps us `[00:38:11]` deaf

## [00:38:15]

![screenshot at 00:38:15](frames/frame_0052.jpg)

`[00:38:29]` this isn't really an important part of the question but like i didn't want people confused `[00:38:33]` by it so i just gave an explicit instruction of what to do there it's kind of not like if `[00:38:38]` you actually wanted to work in real life this would matter but whatever um okay so let's see `[00:38:46]` um i need some more space here into the rook push that won't help um child's

## [00:39:00]

![screenshot at 00:39:00](frames/frame_0053.jpg)

`[00:39:32]` okay so there's our tree traversal right and then if we finish the tree traversal and we haven't `[00:39:37]` succeeded `[00:39:39]` um we return none that's the thing about uh if it's impossible to find it

## [00:39:45]

![screenshot at 00:39:45](frames/frame_0054.jpg)

`[00:39:49]` okay so how do we do the actual thing well if the child that you're looking at `[00:39:58]` is the target node and there's no val needed here like like i i didn't penalize people very heavily `[00:40:03]` if at all for being like if child is value or value is target notice but like um i don't know `[00:40:11]` reread the question and hopefully you'll see that it's just as simple as this okay so if the child `[00:40:15]` is the target node then that means that you are the parent of that child and that's what we want `[00:40:27]` and it's just this this is it right so this is like the um like the linked list traversal

## [00:40:30]

![screenshot at 00:40:30](frames/frame_0055.jpg)

`[00:40:36]` there's basically two pieces of this like there's just can you write a traversal correctly `[00:40:40]` um and there's can you do something with it in this case this silly find a parent task um `[00:40:51]` yeah `[00:40:53]` this was a second question about near transfer algorithmic design right like this is very very `[00:40:59]` simple algorithm design but it's like you know you didn't get this in class it's like a sort of `[00:41:04]` a new thing for you this exact exact algorithm but it's like very very very very very similar `[00:41:10]` to algorithms that you got on the lab um i'm supposed to teach you how to design new

## [00:41:15]

![screenshot at 00:41:15](frames/frame_0056.jpg)

`[00:41:18]` algorithms which is absolutely nonsense so we have to pretend this is a new algorithm `[00:41:21]` when we're designing it like i don't know it's a bit you can you can close your mouth if you're not `[00:41:25]` close your eyes and call it good enough huh this video is going really fast and suddenly `[00:41:31]` it's been 41 minutes i am ready to stop doing this um let's do one more okay i'm not really `[00:41:40]` gonna do this one but i'm gonna sort of half do it okay this is an alternate way of implementing `[00:41:53]` binary search that does not mean i just renamed variables it does assume the haystack is listed `[00:41:59]` sorted order it works correctly there's some lines missing fill in all the blanks blah blah blah one

## [00:42:00]

![screenshot at 00:42:00](frames/frame_0057.jpg)

`[00:42:04]` of these blanks does nothing it just says foo equals foo somebody trolled me by writing fu there `[00:42:08]` i thought that was actually actually kind of made me sad actually anyway um let me see so the the `[00:42:17]` thing that's going on here is that um you normally have some region you're looking at where hi is a `[00:42:27]` index of you know of this spot and that's not high that's low hi is an index of this spot and low is `[00:42:37]` this spot. And that's a reasonable way of saying, you know, what is my region of concern? But in `[00:42:42]` this, it turns out what we're going to do is we're going to have, um, you know, start be the same as

## [00:42:45]

![screenshot at 00:42:45](frames/frame_0058.jpg)

`[00:42:50]` low, but then we're going to sort of have this distance be size, right? And so basically high `[00:43:04]` equals start plus. Wow. Okay. I can do better than that. That's too much. That's too much. `[00:43:25]` Oh, Ooh, I can. Oh, that's better than MS paint. I can undo and get my selection of the area back.

## [00:43:30]

![screenshot at 00:43:30](frames/frame_0059.jpg)

`[00:43:32]` Okay. That was nice. Okay. So this is basically the trick is that every time you want high, `[00:43:37]` it's actually in start plus size, right? So, um, if you compare a normal binary search to this, `[00:43:45]` you'll notice that you, you can't just do size over two to get `[00:43:48]` the midpoint. Um, but you can do size over two to get like this, um, this distance here, `[00:44:00]` right? That's size over two. And so then mid becomes this halfway between, like, `[00:44:05]` we don't actually have a high, right? Mid becomes this halfway between that's the same as, um, `[00:44:10]` like mid works the same. This line is exactly the same as a regular binary search. And so that `[00:44:14]` means that mid means the same thing. And then you can kind of work backwards from that a little bit

## [00:44:15]

![screenshot at 00:44:15](frames/frame_0060.jpg)

`[00:44:17]` here. Um, and then if you want to go, `[00:44:22]` left, you leave start alone. That's the one that's the same and size equals half. And if `[00:44:41]` you want to go to the right, start equals start. Oh, sorry. Start equals mid is a, `[00:44:48]` is a good way to write that, but you can just write start equals half if you want, but, um, `[00:44:51]` mid and size equals technically it's size minus half,

## [00:45:00]

![screenshot at 00:45:00](frames/frame_0061.jpg)

`[00:45:05]` but I gave everybody, uh, anybody who wrote just half in there got the point. Um, even though that `[00:45:10]` could be off by one, like it might not be technically correct, but like that's getting `[00:45:13]` into pretty fussy territory. So whatever that looks like an equal sign that I read it `[00:45:18]` size minus half mid size minus half start half be pretty funny. If I got these backwards, `[00:45:44]` like if I, if I, if the one that I said was half was actually size minus half,

## [00:45:45]

![screenshot at 00:45:45](frames/frame_0062.jpg)

`[00:45:48]` I guess that wouldn't be that funny. `[00:45:51]` Okay. So if you just, I, several people just were like, `[00:45:55]` cross that out and wrote high. And then it's like, just wrote high here and stuff. `[00:46:00]` It's like, that's not like you need to actually read what's weird. This was a, this was, I mean, `[00:46:07]` we're getting to question eight here. It's supposed to be getting hard. Um, `[00:46:12]` this question was like, can you, do you understand what by research needs to get done? Like, like, `[00:46:20]` how does it work? `[00:46:21]` Yeah. `[00:46:22]` Yeah. `[00:46:22]` I mean, I've been dealing with it already. And so I were reading it for a couple decades `[00:46:27]` and I've written it for, I'm probably starting to expect a new generation to do that. So I

## [00:46:30]

![screenshot at 00:46:30](frames/frame_0063.jpg)

`[00:46:41]` don't know. I'm not sure. But, I'm not sure if I get, I'm not sure if I'm writing it `[00:46:45]` just for fun. I'm probably just not that much better at it. But I'm sure if I'm writing `[00:46:49]` it to look, I just really want to learn that. `[00:46:50]` Well, if you're, if you're looking at the words you're saying in terms of whether it's `[00:46:54]` about the word or that, or the Monday afternoon game, I'm not sure if you've done that. But `[00:46:56]` I'm not sure. I'm not sure if I'm going to, I'm not going to use it all the time. I'm `[00:46:57]` Anyway, there's just one thing here. `[00:46:59]` And we talked about this in class today. `[00:47:03]` Hopefully I remember to talk about it `[00:47:04]` with the other sets this week. `[00:47:06]` I probably will. `[00:47:07]` That right there is too slow. `[00:47:10]` Oh, one thing I'll say is that like, `[00:47:12]` a lot of people just didn't do this. `[00:47:13]` And I know it's not in bold, but like,

## [00:47:15]

![screenshot at 00:47:15](frames/frame_0064.jpg)

`[00:47:15]` ah, you know, anything about this would have been helpful. `[00:47:20]` The thing that you're supposed to write here `[00:47:22]` is that count is the right thing. `[00:47:24]` Count is log N. `[00:47:25]` So the problem is not the, `[00:47:28]` how many times does this go around? `[00:47:29]` Now that's a little tricky to figure out, you know, `[00:47:33]` but that was what I was hoping people would do. `[00:47:36]` And then why is it slow? `[00:47:37]` Well, it's slow because the slices are slow. `[00:47:41]` And we're talking this week about the correct way `[00:47:47]` to do the worst case big O time complexity. `[00:47:49]` But I basically took anything that was reasonable. `[00:47:53]` Like, oh, I get it. `[00:47:55]` I didn't really teach you how to do this. `[00:47:57]` Therefore, you thought this answer.

## [00:48:00]

![screenshot at 00:48:00](frames/frame_0065.jpg)

`[00:48:00]` Okay, sure. `[00:48:01]` Makes sense. `[00:48:02]` So N is the right answer. `[00:48:07]` N log N, I totally take that. `[00:48:09]` That's what I, honestly, `[00:48:10]` I think you probably should have written N log N, `[00:48:11]` even though it's wrong. `[00:48:15]` I don't remember if I took N squared. `[00:48:17]` But if you wrote log N, no, that's wrong. `[00:48:22]` And question 10 is about trees and linked lists `[00:48:25]` at the same time. `[00:48:26]` And if you know, you know, if you don't, you know, `[00:48:27]` okay, I hope this was worth an hour of my life. `[00:48:30]` Plus all the time it took me to set up OBS `[00:48:32]` just for one video. `[00:48:33]` Hope at least one of you is still listening and got benefit. `[00:48:40]` Good luck on the final. `[00:48:42]` I hope this helps. `[00:48:43]` I'm going to bed.

## [00:48:45]

![screenshot at 00:48:45](frames/frame_0066.jpg)
