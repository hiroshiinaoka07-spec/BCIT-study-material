# Transcript: 202630_w05_ooreview.mp4

- Source: `C:\Users\hiros\BCIT-study-material\Algorithms\week05\202630_w05_ooreview.mp4`
- Duration: 00:16:52
- Segments: 225, screenshots: 24
- Whisper model: `large-v3` (auto-generated; may contain recognition errors)

## [00:00:00]

![screenshot at 00:00:00](frames/frame_0001.jpg)

`[00:00:00]` In this video, we're going to review basic object orientation in Python, `[00:00:04]` which hopefully is pure review for you. We're not going to do anything too fancy here. `[00:00:09]` I hope you like the object oriented googly eyes. `[00:00:12]` Also in this video, we'll look at how to make memory diagrams of object oriented things of `[00:00:17]` instances. Uh, that is hopefully not where I expect that's not review. I don't know about `[00:00:23]` hopefully if it is review, that's fine. Uh, sorry. Um, what my suggestion is that you watch this `[00:00:28]` video at least twice, once focusing on making sure you're comfortable with all the O O code you see. `[00:00:35]` And if you're not comfortable with all that, that's, uh, as with all of the review of prior `[00:00:41]` programming courses, that's a problem. That's your responsibility to make sure you get that taken

## [00:00:45]

![screenshot at 00:00:45](frames/frame_0002.jpg)

`[00:00:45]` care of. And then I would watch it through again, focusing instead on the diagram side. Um, but `[00:00:51]` you know, do it. I like with that said, let's get started. I'm actually going to depend on Python `[00:00:59]` tutor to do most of my work for you. Uh, I'm going to go ahead and do that. I'm going to go ahead `[00:01:00]` and do that. I'm going to go ahead and do that. I'm going to go ahead and do that. I'm going to `[00:01:00]` go ahead and do that. I'm going to go ahead and do that. I'm going to go ahead and do that. And I `[00:01:01]` encourage you to, um, use Python tutor to check your work. So I can make a class in Python quite `[00:01:07]` easily. Um, that's all there is to that, but of course this is kind of useless, but I mean, `[00:01:17]` useless or not, I can, uh, instantiate it, make individual objects that are instances of this `[00:01:21]` class. I can try to talk and type at the same time, but mostly that does not work out. Oh, `[00:01:27]` it's working so far, but it failed pretty badly in previous takes. So I can make some

## [00:01:30]

![screenshot at 00:01:30](frames/frame_0003.jpg)

`[00:01:33]` instances of that class, even though they're not really good for anything right now. And then `[00:01:36]` if I run that code, you see what we get here, right? So you can see that Python tutor is happy `[00:01:41]` to, um, Whoa. Uh, I did not know I could do that. We're all learning something here together. Um, `[00:01:53]` Python tutor is visualizing those instances and that's what we would expect. Python tutor is also `[00:01:58]` got this thing for this class object up here. We don't care about this. I can't figure out how to `[00:02:03]` turn this off in Python tutor. I can't figure out how to turn this off in Python tutor. I can't `[00:02:05]` figure out how to turn this off in Python tutor. I mean, it is a real thing. It's not like Python `[00:02:06]` tutor is just imagining this, but we don't care. We do care about all the rest of it. `[00:02:14]` Okay. In pretty much any class, I'm going to want a init method, which could just pass,

## [00:02:15]

![screenshot at 00:02:15](frames/frame_0004.jpg)

`[00:02:25]` but to prove that we are doing something here, we will just pastry. Uh, this is just to prove the `[00:02:37]` init's actually running. It's uh, thank you. This is just to prove the init's actually running. It

## [00:02:37]

![screenshot at 00:02:37](frames/frame_0005.jpg)

`[00:02:41]` doesn't actually do anything useful. And you can see that every time I make a pastry, I'm printing `[00:02:44]` the thing in the init. Now, normally the reason you have an init is so that you can set some `[00:02:52]` instance properties. Um, and a name is a nice traditional thing for a demo, you know, uh, not `[00:03:00]` necessarily for real classes, but for demo classes. So I'm going to have a parameter called `[00:03:04]` name and I'm going to set that and then let me see. Um, okay. Oh, and so let's run this code.

## [00:03:22]

![screenshot at 00:03:22](frames/frame_0006.jpg)

`[00:03:26]` Did I do that correctly? Yeah, I think so. `[00:03:27]` Okay. `[00:03:28]` Okay. `[00:03:28]` Okay. `[00:03:29]` Okay. `[00:03:29]` So you can see that right now. And so this is where we are sort of learning our first thing `[00:03:32]` about the diagram. You'll see that by the way, that the class object is getting more stuff in it `[00:03:37]` and we still don't care. But what we do care about is that we have three variables as we would expect `[00:03:42]` and they each reference an instance, right? And notice that each instance is kind of a, uh, a box `[00:03:52]` with a sub box inside it with the name of the property and the value of the property, right? `[00:03:58]` And we'll see more of that as we go along. `[00:03:59]` Um, but this is, this is the main diagram side of this video. Like we just, we just did the whole diagram side. `[00:04:06]` That's not exactly true, but it's kind of close. So that's pretty easy.

## [00:04:07]

![screenshot at 00:04:07](frames/frame_0007.jpg)

`[00:04:11]` Okay. So let's make another method. And so this is another thing you need to know how to do right, is make methods. `[00:04:17]` You need to know how to make a class and you need to know how to make an init method. You know how to know how to make any other method. `[00:04:22]` Um, okay. So that didn't get called, but I can. `[00:04:36]` and go down here and go d.eat, d.eat. `[00:04:40]` And maybe I'll slip in a c.eat in there. `[00:04:47]` Chomp, chomp, chomp. `[00:04:48]` Right, so every time I eat something, I say chomp.

## [00:04:52]

![screenshot at 00:04:52](frames/frame_0008.jpg)

`[00:04:52]` But that hasn't really made our memory diagram `[00:04:56]` any more interesting except that it showed some output. `[00:04:58]` So let's make it more interesting. `[00:05:02]` We're gonna go back here `[00:05:04]` and we're going to modify something in the eat, `[00:05:07]` but actually to be able to modify something, `[00:05:08]` it's generally best to create it in the internet. `[00:05:10]` You don't technically have to, `[00:05:11]` but you should always do this generally. `[00:05:14]` Maybe not always, always, but. `[00:05:18]` So let's just say eat count zero, `[00:05:21]` and then we're gonna say eat count plus equals one, right? `[00:05:28]` And then let's, well, one little thing at a time. `[00:05:34]` So what happens when, yes, okay.

## [00:05:37]

![screenshot at 00:05:37](frames/frame_0009.jpg)

`[00:05:38]` We'll look at that in the future. `[00:05:39]` You can identify for yourself the mistake I made `[00:05:42]` and then I will bring it up again later. `[00:05:43]` Okay, and now you can see that `[00:05:47]` because I have a new property, `[00:05:51]` all of my object visualizations here are larger. `[00:05:55]` The order of names is not important. `[00:05:56]` I don't know if it's just doing alphabetical or what, `[00:05:59]` but the order does not matter. `[00:06:01]` But what matters is that we are seeing that on this instance `[00:06:05]` with this name, we have this eat count value, right? `[00:06:07]` The eat count is at one for cannoli. `[00:06:10]` It's at two for Danish and it's at zero for eclair, right? `[00:06:14]` And this is important. `[00:06:15]` So we can see that we've got these little bundles `[00:06:19]` of properties and that's what an instance is, `[00:06:20]` is it's a little bundle of properties.

## [00:06:22]

![screenshot at 00:06:22](frames/frame_0010.jpg)

`[00:06:24]` And actually I'm mostly just jumping to the end here, `[00:06:26]` but let's actually go forward through it. `[00:06:31]` Where do I wanna be? `[00:06:33]` Yeah, I wanna skip all that creation, sorry. `[00:06:35]` Do, do, do, do, do. `[00:06:37]` Okay, so we just created our three instances `[00:06:40]` and you can see that each of their eat counts is one, right? `[00:06:42]` And then when I execute line 15 and it does d.eat, `[00:06:50]` you can see that the eat count goes up by one, right? `[00:06:53]` And then when I do c.eat, `[00:06:57]` the cannoli eat count goes up by one `[00:06:59]` and then I do d.eat again `[00:07:00]` and the Danish's eat count goes up by one again. `[00:07:03]` Okay, that's all probably pretty straightforward, I hope so.

## [00:07:07]

![screenshot at 00:07:07](frames/frame_0011.jpg)

`[00:07:09]` And just to make sure that we know that this is, `[00:07:13]` you know, affecting behavior, let's see if I can, `[00:07:31]` let's see if I got that right. `[00:07:33]` I had to practice my F strings before I started this video `[00:07:37]` because I haven't written a lot of code `[00:07:39]` since they introduced F strings, `[00:07:40]` even though that was like 10 years ago, `[00:07:42]` a lot of Python code, I mean. `[00:07:44]` Okay, so clearly we're able to read those values `[00:07:48]` into this print statement,

## [00:07:52]

![screenshot at 00:07:52](frames/frame_0012.jpg)

`[00:07:52]` but I mean, you can see that they're here in memory, `[00:07:53]` so that's no big surprise. `[00:07:56]` Okay, and so far all of my properties have been single values `[00:08:05]` either an integer for this one or a string for this one. `[00:08:09]` And I just want to show you that `[00:08:10]` we don't have to stick to that stuff. `[00:08:15]` And so we're gonna do this thing here. `[00:08:17]` We're gonna add, can't talk in code `[00:08:27]` at the same time very well. `[00:08:28]` We're gonna add another method that modifies a list property `[00:08:35]` which hopefully you know is no big deal.

## [00:08:37]

![screenshot at 00:08:37](frames/frame_0013.jpg)

`[00:08:37]` Hopefully you already know that from your object orientation. `[00:08:42]` And so that does that. `[00:08:43]` And then if I just don't do anything else, of course, `[00:08:46]` it's not gonna execute this, `[00:08:47]` you know, like I didn't make that line run, `[00:08:53]` but we're gonna go back here and we're gonna say, `[00:08:55]` let's see, we're gonna, `[00:09:11]` and so hopefully, you know, D is created here, right? `[00:09:17]` D is created here. `[00:09:18]` And so then it's got this empty list `[00:09:19]` and then hopefully it is,

## [00:09:22]

![screenshot at 00:09:22](frames/frame_0014.jpg)

`[00:09:22]` that empty list is modified repeatedly. `[00:09:26]` And maybe I'll put one of these, `[00:09:29]` it doesn't make any sense to eat it `[00:09:30]` and then bite it three times and then eat it again, `[00:09:32]` but I don't care. `[00:09:33]` This is a demo. `[00:09:34]` So, you know, we just have to play along. `[00:09:38]` And so we're expecting to see is the first call to eat `[00:09:42]` happens and then it modifies a few times. `[00:09:44]` And then the next call to eat happens, right? `[00:09:51]` Maybe by about here. `[00:09:52]` Now let me just back up a bit. `[00:09:58]` Okay, so the first eat hasn't happened yet. `[00:10:00]` And now we eat and that's fine. `[00:10:02]` And it says the message up at the top. `[00:10:06]` And you can see that these things still have no bites.

## [00:10:07]

![screenshot at 00:10:07](frames/frame_0015.jpg)

`[00:10:09]` So it keeps being a bit of a `[00:10:30]` and you can see that as I run through my bite, bite, bite, `[00:10:35]` that this data structure down here `[00:10:37]` is getting new values in it. `[00:10:41]` Right, and then we run to the end and, you know, `[00:10:43]` by the end of the thing, blah, blah, blah, `[00:10:45]` all the stuff that happened before is happening, right. `[00:10:46]` So it's actually, you know, a really good way to, you know, `[00:10:47]` And in fact, I'm just gonna modify this

## [00:10:52]

![screenshot at 00:10:52](frames/frame_0016.jpg)

`[00:10:56]` so that it looks more interesting. `[00:10:57]` This is just me being a little silly. `[00:10:59]` If len of self.bytes is greater than zero. `[00:11:27]` Okay, so I just did a little silliness there. `[00:11:29]` What does that silliness do? `[00:11:30]` Well, wait, what just happened?

## [00:11:37]

![screenshot at 00:11:37](frames/frame_0017.jpg)

`[00:11:37]` Oh, there's a, good job, Jeremy.

## [00:11:52]

![screenshot at 00:11:52](frames/frame_0018.jpg)

`[00:11:55]` Okay, so we go, I gotta scroll to here. `[00:11:59]` We go through a bunch of nexting, `[00:12:01]` boop, boop, boop, boop, boop, boop, boop, boop, boop, boop. `[00:12:03]` Just gonna keep going till print something at the top. `[00:12:05]` There we go, print something at the top, says that. `[00:12:08]` And now we're modifying this list here. `[00:12:12]` We put chomp in, we put, `[00:12:14]` maybe I need to shrink this a little. `[00:12:16]` There we go, shrink a little more. `[00:12:21]` So we put our three chewing noises in there. `[00:12:24]` And then the next time we run eat, does it work? `[00:12:29]` It did not work. `[00:12:33]` Why did it not? `[00:12:35]` Oh, because we're eating the cannoli. `[00:12:36]` The cannoli does not make any noise yet

## [00:12:37]

![screenshot at 00:12:37](frames/frame_0019.jpg)

`[00:12:37]` Cause we didn't put any bites on the cannoli. `[00:12:39]` But finally, when we eat the Danish a second time, `[00:12:42]` there we go. `[00:12:43]` There's a bunch of chomp gulp chew date. `[00:12:45]` Anyway, I'm just being a little bit silly here. `[00:12:47]` But the focus that we want to get to here, right? `[00:12:51]` Is that we can make a class. `[00:12:55]` We can make an init method. `[00:12:56]` We can put properties that might be various types `[00:13:00]` into our instance. `[00:13:01]` We can modify those types. `[00:13:05]` read those, sorry, modify those properties, whatever their type might be. We can read those `[00:13:11]` properties. Just checking my notes. Oh yeah. And the one other thing is don't make the mistake I `[00:13:21]` made twice already, right? So if I write, you know, that, I mean like prefix here is a local variable

## [00:13:22]

![screenshot at 00:13:22](frames/frame_0020.jpg)

`[00:13:31]` and these self things are instance variables, right? And you're supposed to, or instance `[00:13:35]` properties, I think is what they're really called if I recall correctly. And you're supposed to know `[00:13:39]` the difference there. And I screwed it up twice. I wrote bytes instead of self bytes. And I don't `[00:13:45]` remember what the other one was. Maybe it was eat count instead of selfie count or something like `[00:13:48]` that. And you know, that's a mistake and you got to notice it when you make that mistake. And I `[00:13:53]` mean, you can just be better than me and not make that mistake, or you could do what I did, which `[00:13:56]` is make the mistake, notice and fix it. So you got to be on top of all that stuff. Okay. Let's see `[00:14:01]` my notes say create classes, create methods, use instance properties, instantiate methods, `[00:14:05]` call methods, keep track of multiple instances. And we did all that stuff, right? We've got

## [00:14:07]

![screenshot at 00:14:07](frames/frame_0021.jpg)

`[00:14:08]` multiple instances there. Uh, I didn't call that out super explicitly, right? I just kind of did `[00:14:14]` it, but obviously these are all instances of the same class, but they each keep track of their own `[00:14:21]` memory, their own properties and reviewing the diagram part here. Notice that it's basically `[00:14:31]` all the same rules. Can I move this over here? Will that work? Why did it work? Why am I allowed `[00:14:35]` to move this thing? `[00:14:36]` That's very, very, I don't understand. Um, so we have this little box and I'll show you how I draw `[00:14:43]` that, um, uh, with pen and paper. It's almost the same, just a slight difference. So here's what

## [00:14:52]

![screenshot at 00:14:52](frames/frame_0022.jpg)

`[00:15:02]` they did. And what I would do would be basically the same, right? Just a little tiny bit simpler. `[00:15:08]` So I'd have my whoops, we don't have an anymore. We'd have my C and my C would point to, and I `[00:15:13]` would do a sort of a, I would write a pastry. `[00:15:16]` And then I would say, you know, bytes. No, I wouldn't really do the colon, right? So I've got my three strings here.

## [00:15:37]

![screenshot at 00:15:37](frames/frame_0023.jpg)

`[00:15:38]` I'm just kind of scribbling for the strings and because they're strings, they can just go inside that list. `[00:15:43]` They don't have to be somewhere else. And then what else have I got? I've got eat count, pretend my `[00:15:49]` writing's good here, right? And maybe I'd put a colon there to demonstrate that. And then I'd just go into the `[00:15:55]` it straight that, you know, or maybe the colon here is a good idea. I'm not sure. Right. And `[00:15:58]` name. So scribbling notwithstanding, I hope you can see that what I've done here is basically `[00:16:10]` what they've done. Um, I just didn't make it a super tidy grid, right? Like they did this `[00:16:19]` very careful grid and I'm just a little bit sloppier, but it's basically the same thing.

## [00:16:22]

![screenshot at 00:16:22](frames/frame_0024.jpg)

`[00:16:23]` Right. And I am not going to bother with doing this. That is not a thing we need to worry about. `[00:16:30]` If we were doing some really complicated meta programming and we were worried about the scope `[00:16:36]` of classes and stuff like that's, that's not happening. That's not happening. So we don't `[00:16:41]` care. We can pretend that thing is just magic. Okay. I hope that is helpful. Um, that is your `[00:16:47]` review on object orientation and memory diagrams for object orientation.
