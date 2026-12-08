# Transcript: 202630_w09_recursion_more.mp4

- Source: `C:\Users\hiros\BCIT Study stuff for cursor\Algorithms\week09\202630_w09_recursion_more.mp4`
- Duration: 00:32:01
- Segments: 650, screenshots: 51
- Whisper model: `small` (auto-generated; may contain recognition errors)

## [00:00:00]

![screenshot at 00:00:00](frames/frame_0001.jpg)

`[00:00:00]` In this video, we're gonna spend some more time `[00:00:02]` with recursion, getting a little more complicated. `[00:00:05]` At a theory level, there's nothing new here at all. `[00:00:07]` It's just the same fundamentals as before. `[00:00:09]` Let me just zoom really fast through a review `[00:00:12]` of this theory.

## [00:00:14]

![screenshot at 00:00:14](frames/frame_0002.jpg)

`[00:00:16]` As I'm sure you recall, `[00:00:17]` every working recursive solution or implementation `[00:00:20]` must have at least one base case `[00:00:22]` and at least one recursive case. `[00:00:24]` A base case is a situation that we handle. `[00:00:26]` I'm just gonna read this out. `[00:00:27]` It's just boring for a second here. `[00:00:30]` A base case is a situation that we handle `[00:00:31]` without making a recursive call, right? `[00:00:34]` Usually that's really simple. `[00:00:36]` The concept there is basically `[00:00:37]` what version of the problem is so simple `[00:00:39]` that we can just do it, right? `[00:00:43]` And hopefully most of our problems `[00:00:45]` you can start with your base case, `[00:00:46]` although not necessarily always. `[00:00:49]` In some cases, we could have more than one base case. `[00:00:53]` The different base cases could be handled the same way. `[00:00:55]` It could be handled differently or whatever. `[00:00:58]` A recursive case is a situation `[00:00:59]` that we handle by making at least one recursive call.

## [00:00:59]

![screenshot at 00:00:59](frames/frame_0003.jpg)

`[00:01:03]` Every recursive call must make progress `[00:01:05]` towards a base case. `[00:01:06]` We could have more than one recursive case. `[00:01:09]` Each recursive case could require `[00:01:11]` more than one recursive call. `[00:01:14]` And notice that after the recursive calls, `[00:01:15]` we might need to do something to get our, `[00:01:18]` to get, like to turn what we got `[00:01:19]` from the recursive calls `[00:01:21]` into the thing we actually want. `[00:01:23]` Although sometimes maybe not. `[00:01:24]` Okay, that was review, right? `[00:01:27]` And here's another piece of review `[00:01:29]` to trace a recursive function. `[00:01:33]` You need to know about stack frames. `[00:01:35]` Do I have any, I don't know example prep for this. `[00:01:37]` Let me see, sure.

## [00:01:38]

![screenshot at 00:01:38](frames/frame_0004.jpg)

`[00:01:58]` Let's see if I got that right. `[00:02:01]` Right, so you need to be able to, thank you. `[00:02:02]` You need to be able to, `[00:02:06]` what name and it's not, what did I do? `[00:02:10]` Oh, that's funny. `[00:02:11]` That's what happens when I live code while recording. `[00:02:13]` Okay. `[00:02:14]` Also very funny, super funny. `[00:02:19]` You can pause and figure out `[00:02:20]` what dumb shit I did here.

## [00:02:23]

![screenshot at 00:02:23](frames/frame_0005.jpg)

`[00:02:24]` Okay, that's better. `[00:02:26]` Okay, so to be able to trace a recursive function, `[00:02:29]` you need to know about stack frames `[00:02:30]` and you need to know that each stack frame `[00:02:33]` gets its own variables. `[00:02:37]` The variables don't overwrite each other `[00:02:39]` and then you just trace through the code `[00:02:41]` the same way as you would have traced other code. `[00:02:44]` And every time a function call is made, `[00:02:45]` whether it's a recursive function call `[00:02:47]` or some other kind of function call like whatever, `[00:02:50]` you just go into a, `[00:02:52]` I have to make sure that I don't set up a break point there. `[00:02:55]` You can just go into a new stack frame. `[00:02:57]` You just got to figure out what the parameter is `[00:02:59]` and copy the parameter in `[00:03:00]` and then do whatever you got to do. `[00:03:02]` And when it returns, `[00:03:03]` let's just go for a bit until we return.

## [00:03:08]

![screenshot at 00:03:08](frames/frame_0006.jpg)

`[00:03:10]` Then you go to the previous stack frame `[00:03:14]` and the previous stack frame and the previous stack frame `[00:03:16]` and so on, right, return, return, return, return. `[00:03:18]` Okay, so that's, oh and you should be able to `[00:03:23]` reproduce this on a quiz or an exam `[00:03:26]` because this is an easy thing for me to ask you `[00:03:29]` an easy thing for you to learn to do correctly `[00:03:31]` and get your marks, all that nonsense. `[00:03:35]` Okay, so that's all review, right? `[00:03:39]` So let's do something new. `[00:03:40]` So the new thing is actually doing multiple recursive calls `[00:03:44]` in a single recursive case.

## [00:03:47]

![screenshot at 00:03:47](frames/frame_0007.jpg)

`[00:03:48]` That's this thing here I said we might need to `[00:03:52]` but we hadn't previously done more `[00:03:54]` than recursive call in a case. `[00:03:55]` Well, we're gonna change that. `[00:03:58]` And by the way, I apologize if I'm flashbanging you `[00:04:00]` with the transition from dark mode to light mode. `[00:04:02]` It makes sense to me. `[00:04:03]` I'm sorry. `[00:04:04]` Anyway, here comes light mode.

## [00:04:07]

![screenshot at 00:04:07](frames/frame_0008.jpg)

`[00:04:08]` So in the United States `[00:04:16]` and also in some particular contexts `[00:04:18]` in Canada and some other countries, `[00:04:19]` like if you're doing building construction `[00:04:21]` or measuring somebody's height, I don't know why. `[00:04:23]` People use tape measures that look like this `[00:04:24]` with inches and then half inches `[00:04:27]` and then quarter inches and eighth inches and so on. `[00:04:29]` This is unnecessarily complicated and silly. `[00:04:32]` And thank you to the French for inventing metric. `[00:04:35]` But for this question, imagine if I wanted to print lines `[00:04:38]` like this in my terminal. `[00:04:40]` What do I mean? `[00:04:41]` I mean, something like this.

## [00:04:42]

![screenshot at 00:04:42](frames/frame_0009.jpg)

`[00:04:46]` Whoops, got double. `[00:04:49]` No, okay, right? `[00:04:50]` So this is basically the same as the date measure `[00:04:53]` except that I've cut off `[00:04:56]` the first one of those things. `[00:04:59]` And, oh, I'm not showing you the right thing. `[00:05:01]` Sorry. `[00:05:03]` Okay, this is what you couldn't see. `[00:05:07]` Okay, so this is kind of like the tape measure `[00:05:10]` except I'm just gonna throw away the first and last one. `[00:05:16]` And we're gonna try to print this thing out, right? `[00:05:20]` So suppose you're told I want you to solve this `[00:05:24]` with recursion and I'm gonna give you the length

## [00:05:27]

![screenshot at 00:05:27](frames/frame_0010.jpg)

`[00:05:28]` of this longest line, which in this case is four `[00:05:30]` and you're gonna spit it all the rest of this, right? `[00:05:33]` So I guess in this example, `[00:05:35]` I'm gonna break my usual pattern `[00:05:37]` of usually starting with the base case. `[00:05:41]` I'm gonna start with the recursive, `[00:05:46]` I'm gonna start with the recursive case. `[00:05:47]` And so if this is the problem at n equals four, `[00:05:53]` I want you to notice `[00:05:56]` that this is the problem at n equals three. `[00:06:00]` And so is this. `[00:06:01]` And that's the whole game right there `[00:06:04]` for this silly little example. `[00:06:06]` Okay, so why is it angry with that?

## [00:06:12]

![screenshot at 00:06:12](frames/frame_0011.jpg)

`[00:06:12]` Maybe let's move that up here. `[00:06:14]` Gotta keep weaving my arms around the microphone stand. `[00:06:22]` Well, we'll come back to that. `[00:06:26]` So basically we just wanna go, whoops, what's it doing? `[00:06:29]` We just wanna go do the smaller one twice, right? `[00:06:43]` So that's a smaller one and a smaller one. `[00:06:47]` And so in between do this, well, that's just print that. `[00:06:56]` Hope I got that right.

## [00:06:57]

![screenshot at 00:06:57](frames/frame_0012.jpg)

`[00:06:58]` And then what do we do if n is zero? `[00:07:02]` Nothing, just return. `[00:07:05]` Okay, so this is a really goofy, simple example. `[00:07:07]` Let's see if I got it right. `[00:07:08]` I'm gonna run all my code in Python Tutors `[00:07:09]` so we can watch it trace. `[00:07:13]` So once again, prepare for the sudden bright screen. `[00:07:16]` I'm probably not gonna warn you again. `[00:07:17]` Here we go.

## [00:07:18]

![screenshot at 00:07:18](frames/frame_0013.jpg)

`[00:07:19]` So this is just the same code. `[00:07:21]` Let's see if I got it right. `[00:07:29]` Oh. `[00:07:30]` Doot, doot, doot, doot, doot. `[00:07:34]` Had to be some mistake, right?

## [00:07:37]

![screenshot at 00:07:37](frames/frame_0014.jpg)

`[00:07:38]` Thanks, thanks, okay, yeah, back to my code. `[00:07:41]` Okay, so it calls it at four `[00:07:45]` and then it has to recurse here. `[00:07:48]` And so it calls it at three `[00:07:50]` and then it has to recurse and it calls it at two `[00:07:52]` and then it has to recurse and it calls it at one `[00:07:53]` and then it calls it at zero. `[00:07:55]` That's this one. `[00:07:56]` And this one will, of course, trip on the base case `[00:08:00]` and return, right? `[00:08:03]` And so this one's gonna return. `[00:08:05]` Now we go back here `[00:08:06]` and now it's time to do the printing. `[00:08:07]` You can see the printing in this little window up here. `[00:08:10]` Doot, doot, doot. `[00:08:12]` And then we go next `[00:08:15]` and it goes back into a zero case and then done. `[00:08:20]` And if we just follow along here, `[00:08:22]` you're gonna see two, one, back to the one.

## [00:08:22]

![screenshot at 00:08:22](frames/frame_0015.jpg)

`[00:08:27]` I mean, it's just miraculous. `[00:08:30]` Beep, beep, beep, beep, beep, beep, beep, beep, beep. `[00:08:34]` So if you want to copy this in a Python tutor `[00:08:38]` and go through it more slowly, `[00:08:40]` that might be helpful if you feel confused by this. `[00:08:44]` Oh my goodness. `[00:08:45]` Look at that, 156 steps, so many steps. `[00:08:48]` And you can see that it has successfully gotten `[00:08:51]` through the, this part of the number four case `[00:08:56]` and now it has to go in and do the number three case again, `[00:09:01]` which is what all this was. `[00:09:03]` So it's just gonna, and I'm just gonna hit last here

## [00:09:07]

![screenshot at 00:09:07](frames/frame_0016.jpg)

`[00:09:09]` and boom, there you go. `[00:09:12]` Okay, so that is an example of making more `[00:09:18]` than one recursive call in, `[00:09:21]` this is all the recursive case here. `[00:09:23]` There's only one recursive case. `[00:09:24]` It's all of this, right? `[00:09:25]` And we're making more than one recursive call there. `[00:09:29]` It's pretty easy. `[00:09:30]` You just make more than one call, right? `[00:09:31]` But this is just a goofy example `[00:09:34]` and I don't know, right? `[00:09:36]` Is this actually useful for anything or what? `[00:09:42]` Let's try that. `[00:09:43]` I do have something useful. `[00:09:44]` You're gonna be surprised to hear.

## [00:09:46]

![screenshot at 00:09:46](frames/frame_0017.jpg)

`[00:09:47]` So, oh, sorry, one thought. `[00:09:50]` In this one, I've got two recursive calls. `[00:09:52]` Could I have some other number? `[00:09:53]` Yes, I could have three, right? `[00:09:55]` Or I could have four, I could have any number. `[00:09:57]` In fact, you know what? `[00:09:58]` We're gonna be a little silly here `[00:09:59]` and we're gonna have a variable number `[00:10:01]` of recursive calls in our next example. `[00:10:09]` So I'm gonna be a little vague here for a bit. `[00:10:11]` Let's move that cursor so you can read it. `[00:10:13]` Maybe I should do this. `[00:10:15]` That's probably better. `[00:10:19]` Okay, so I'm gonna figure out what I should do, right?

## [00:10:31]

![screenshot at 00:10:31](frames/frame_0018.jpg)

`[00:10:32]` And then I'm gonna go, you're gonna be surprised. `[00:10:42]` Okay, right? `[00:10:43]` Pretty boring, right? `[00:10:44]` And then, and so I am somehow deciding `[00:11:01]` on a bunch of work to do, `[00:11:03]` putting it in, I guess this must be a list, `[00:11:05]` you know, just based on my logic down here. `[00:11:08]` And then I'm just gonna loop over that list, `[00:11:12]` pull out one of the tasks and do that task, right?

## [00:11:16]

![screenshot at 00:11:16](frames/frame_0019.jpg)

`[00:11:16]` So, this is not necessarily a valid solution `[00:11:21]` because you can't tell from what I've written `[00:11:23]` whether this is actually making progress `[00:11:26]` towards a base case, right? `[00:11:27]` So you can't tell if this is valid or not. `[00:11:30]` Maybe this is just gonna info loop. `[00:11:32]` So let's try to fix this, `[00:11:34]` let it actually make some sense here. `[00:11:38]` What if we sort of suppose this is operating on a tree node? `[00:11:41]` So I'll just start copy, pasting code here at this point `[00:11:43]` instead of making you wait for me to write it out. `[00:11:47]` Okay, so what if this case here is actually a tree node? `[00:11:52]` And so the work that we want to do `[00:11:54]` is the children of that tree node. `[00:11:58]` And if there are no children, `[00:12:00]` that is to say if we're in a leaf,

## [00:12:01]

![screenshot at 00:12:01](frames/frame_0020.jpg)

`[00:12:01]` we're just gonna do nothing. `[00:12:05]` But if there are children, we loop through them one at a time `[00:12:08]` and we call the function on that child. `[00:12:13]` And so now it's pretty clear `[00:12:14]` that the base case is you're at a leaf `[00:12:17]` and in the recursive case, `[00:12:19]` if we make a function call, `[00:12:20]` we're getting closer to the leaf. `[00:12:21]` We're going to a subtree, right? `[00:12:24]` And so obviously this is eventually gonna bottom out `[00:12:27]` at some leaf, which will return. `[00:12:29]` So we've got our base case and our recursive case `[00:12:31]` is going towards several different instances `[00:12:35]` of the base case, but they're all base cases. `[00:12:37]` It's always going towards base case. `[00:12:38]` So that's great, right? `[00:12:44]` Now we've been doing our tree stuff as methods.

## [00:12:46]

![screenshot at 00:12:46](frames/frame_0021.jpg)

`[00:12:48]` So let's convert it to a method. `[00:13:03]` Did I do that correctly? `[00:13:05]` Not sure. `[00:13:06]` Okay, so what's this gonna do, right? `[00:13:08]` In fact, we should have it do something `[00:13:11]` everywhere it goes so we can see what it's doing. `[00:13:16]` This is our dummy placeholder as usual. `[00:13:18]` I'm just gonna put that up there. `[00:13:21]` And then I'd like to have a tree to operate on. `[00:13:29]` So we're gonna add in some code here.

## [00:13:31]

![screenshot at 00:13:31](frames/frame_0022.jpg)

`[00:13:34]` And so this part is just, sorry, `[00:13:36]` this part is just what you're used to. `[00:13:37]` I don't remember if I've showed you this `[00:13:39]` silly trick before, but this lets me construct the tree `[00:13:42]` in a more all at once fashion. `[00:13:46]` So I'm gonna do this tree. `[00:13:50]` Hope you can guess where all the connections are. `[00:13:56]` And so basically it just makes a root that has the eight `[00:13:59]` and then the roots to children are this one `[00:14:01]` and this one and they've even drawn it horizontally `[00:14:03]` like a tree. `[00:14:04]` Of course, the brackets and the parentheses `[00:14:06]` have to all work out or it won't be a tree `[00:14:08]` or at least it won't be this tree. `[00:14:09]` But I hope it does work out. `[00:14:11]` I did check it, but you know, I've been wrong for.

## [00:14:16]

![screenshot at 00:14:16](frames/frame_0023.jpg)

`[00:14:17]` Okay, so let's take all this to Python tutor `[00:14:20]` and see what happens. `[00:14:22]` Flash bang.

## [00:14:23]

![screenshot at 00:14:23](frames/frame_0024.jpg)

`[00:14:27]` Did I do it correctly? `[00:14:28]` Let's just go like this and see what happens. `[00:14:30]` Oh my goodness. `[00:14:32]` Oh my goodness. `[00:14:33]` Oh, you know what I didn't do? `[00:14:35]` Man, this is a mess, huh? `[00:14:39]` What I didn't do is actually call the method. `[00:14:46]` Oh, that's all done some weird compression thing. `[00:14:48]` That's cute. `[00:14:49]` Ah, sorry. `[00:14:52]` Let's go root.myfunk, that's what we called it, right? `[00:15:03]` And so what did it print out? `[00:15:05]` Oh, it looks like it printed out every node once. `[00:15:08]` That must mean it's a traversal.

## [00:15:08]

![screenshot at 00:15:08](frames/frame_0025.jpg)

`[00:15:10]` You're gonna be shocked to learn. `[00:15:12]` Let's see, eight, three, one, six. `[00:15:19]` Have you already made the connection? `[00:15:22]` What is this thing? `[00:15:23]` And yeah, it's not a coincidence. `[00:15:26]` Back to his code. `[00:15:29]` How do I do that?

## [00:15:30]

![screenshot at 00:15:30](frames/frame_0026.jpg)

`[00:15:33]` This is DFS pre-order. `[00:15:45]` Yay. `[00:15:46]` So actually, let's just clean this up, right? `[00:15:51]` The main cleanup that I wanna do here is, `[00:15:53]` I want you to notice that the base case `[00:15:56]` is when there are no children. `[00:15:57]` But when there are no children, `[00:15:59]` if I just remove this code, `[00:16:02]` when there are no children, `[00:16:03]` this for loop does not go around, right? `[00:16:07]` Oh, and I can also not use the temporary variable there.

## [00:16:15]

![screenshot at 00:16:15](frames/frame_0027.jpg)

`[00:16:17]` Okay, so if there are no children, `[00:16:22]` if this is a leaf node, `[00:16:23]` then this for loop goes around zero times, right? `[00:16:25]` And so this actually handles our base case `[00:16:27]` and our recursive case. `[00:16:28]` And so this is why I keep emphasizing `[00:16:31]` that case means situation `[00:16:33]` because if you are taught that base case `[00:16:36]` means part of the code, you're like, `[00:16:39]` this part of the code is the base case, right? `[00:16:41]` What I'm trying to say here `[00:16:42]` is this part of the code `[00:16:43]` for handling the base case. `[00:16:45]` But if you're taught that this is the base case, `[00:16:47]` then you're like, oh, this one has no base case. `[00:16:49]` This one definitely has a base case. `[00:16:52]` The base case is self is a leaf. `[00:16:55]` That's the situation, right? `[00:16:57]` And this code handles both types of situation.

## [00:17:00]

![screenshot at 00:17:00](frames/frame_0028.jpg)

`[00:17:02]` Okay, so there we go, right? `[00:17:05]` If you don't count the blank lines `[00:17:07]` and you don't count the comment, `[00:17:09]` but you do count doing something, right? `[00:17:18]` You do count do to ting. `[00:17:21]` I wonder if I'm gonna use this video `[00:17:22]` in some future semester where I stop saying `[00:17:24]` do to ting in class. `[00:17:25]` If I do, you watching it now, `[00:17:28]` you future student are just gonna be like, `[00:17:29]` what the heck is he talking about? `[00:17:34]` I should count this `[00:17:34]` because I usually do want to do to ting, right? `[00:17:37]` But anyway, it's three lines. `[00:17:39]` Wow, super fun. `[00:17:41]` And so this is early I alluded

## [00:17:45]

![screenshot at 00:17:45](frames/frame_0029.jpg)

`[00:17:45]` to how iterative DFS is nice `[00:17:48]` and easy, but recursive DFS is even nicer. `[00:17:52]` Boom. `[00:17:55]` Okay, one more little detail here. `[00:17:57]` Okay, let's say I'm gonna clean this up. `[00:17:59]` This is old and busted, old and busted, `[00:18:03]` all old and busted, I don't care about any of this stuff. `[00:18:06]` Goodbye. `[00:18:17]` But I will use that. `[00:18:19]` Okay, so this was DFS pre-order. `[00:18:22]` And the reason it's pre-order, `[00:18:24]` I've just sort of given away what I'm doing `[00:18:25]` by making a copy, the reason it's pre-order `[00:18:28]` is because I do the thing `[00:18:29]` before I process the children.

## [00:18:30]

![screenshot at 00:18:30](frames/frame_0030.jpg)

`[00:18:32]` And I process self before I process the children. `[00:18:36]` I do self pre the children. `[00:18:38]` So what if I did self post the children, right? `[00:18:48]` Then that would be DFS post-order. `[00:18:51]` And I better make sure I change the recursive call. `[00:18:54]` If I change this part and I don't change this part, `[00:18:56]` it's hilariously wrong `[00:18:57]` and I confuse everybody to ask me how I know. `[00:19:07]` Okay, and so let's take all of this to Python tutor.

## [00:19:13]

![screenshot at 00:19:13](frames/frame_0031.jpg)

`[00:19:16]` And we still got the pre-order code in here, `[00:19:17]` but we're only calling the post-order. `[00:19:28]` That was all just the make tree. `[00:19:31]` A ton of that is just make tree. `[00:19:32]` Yeah, it's still in make tree. `[00:19:33]` Let's skip ahead a bunch. `[00:19:34]` Okay, so now it's in post-order. `[00:19:36]` You can see the post-order is calling post-order. `[00:19:39]` Calling post-order. `[00:19:42]` Do, do, do, do, do. `[00:19:43]` Okay, so I'm just gonna hit last now. `[00:19:46]` And let's look at our tree here and see that it worked. `[00:19:50]` It went one, four, seven, six, three. `[00:19:54]` That looks good. `[00:19:55]` Now it's gotta go down over here `[00:19:56]` and do 13 before 14, 14 for 10 and 10 for eight, right?

## [00:19:58]

![screenshot at 00:19:58](frames/frame_0032.jpg)

`[00:20:00]` And so you have this property where three and 10 `[00:20:02]` are both happening for eight, right? `[00:20:04]` Here's three, here's 10. `[00:20:06]` They're both for eight. `[00:20:08]` One and six are both for three, right? `[00:20:10]` One and six are both for three. `[00:20:13]` I apologize if that's all too small, `[00:20:15]` but you can copy, paste the code yourself and run it `[00:20:17]` and see that it works. `[00:20:19]` So, that's the next cool thing that we did today `[00:20:22]` is that if you're doing your DFS with recursion,

## [00:20:23]

![screenshot at 00:20:23](frames/frame_0033.jpg)

`[00:20:31]` then pre-order and post-order are just as simple as this. `[00:20:38]` That's fun. `[00:20:39]` And you don't have to do the reversed, `[00:20:41]` but if you wanted to do it reversed, `[00:20:43]` you of course could do that, right? `[00:20:44]` You could just do this here. `[00:20:48]` But I don't know why you would, but you could, right? `[00:20:51]` That would be okay. `[00:20:52]` Now it would still be post-order, but it would go right to left. `[00:20:55]` Okay, but that's just distraction. `[00:20:57]` Don't get distracted, okay? `[00:21:02]` Okay, so I wanna point out `[00:21:03]` this isn't necessarily the whole plan. `[00:21:05]` As you mentioned in the review at the beginning, `[00:21:08]` sometimes we need to use the return value

## [00:21:08]

![screenshot at 00:21:08](frames/frame_0034.jpg)

`[00:21:10]` where is it, yeah, here, right? `[00:21:12]` Sometimes we'll need to use the return value `[00:21:14]` of our recursive call to answer our own problem, right? `[00:21:19]` So I'm gonna show you an example of that. `[00:21:22]` At some point in the past, `[00:21:24]` we already used iterative DFS to calculate the size of a tree. `[00:21:29]` And what do you mean by the size of a tree? `[00:21:30]` I mean the number of nodes. `[00:21:31]` So that's, see, that's one, two, three, four, five, six, `[00:21:33]` seven, eight, nine, I hope. `[00:21:34]` Hope I counted that correctly. `[00:21:37]` Let's do that again here, right? `[00:21:40]` Doesn't matter which one you do. `[00:21:42]` I guess I'll just copy this one. `[00:21:44]` Actually, I'm not even gonna copy it. `[00:21:46]` Def size self, okay?

## [00:21:53]

![screenshot at 00:21:53](frames/frame_0035.jpg)

`[00:22:07]` So what we're saying here is like, what am I saying? `[00:22:11]` I'm saying that the size of the whole tree `[00:22:13]` is equal to the size of the subtree `[00:22:17]` plus the size of the subtree plus one for this one, right? `[00:22:21]` And what's the size of this subtree? `[00:22:22]` Well, it's the size of the left side `[00:22:25]` plus the size of the right side plus one. `[00:22:28]` I'm just defining size recursively `[00:22:32]` in terms of the children. `[00:22:33]` But of course you might have noticed `[00:22:34]` that my code doesn't do that yet, right? `[00:22:38]` It's kind of obviously incomplete.

## [00:22:38]

![screenshot at 00:22:38](frames/frame_0036.jpg)

`[00:22:40]` What are we returning here? `[00:22:41]` We're returning total every time `[00:22:43]` and total is always one. `[00:22:44]` So we say that the size of this is one, which is an error. `[00:22:49]` We're doing all the recursive calls to do all the work, `[00:22:52]` traverse the whole gosh darn tree, `[00:22:54]` but we're throwing away this value. `[00:22:57]` We're not getting any benefit, right? `[00:22:59]` So it's very easy to fix that. `[00:23:03]` We're just gonna take whatever we got back here `[00:23:05]` and add it in. `[00:23:06]` This is an example of needing to combine `[00:23:09]` the results of all the children. `[00:23:10]` And this one just happens to be addition `[00:23:12]` because that's what we're doing `[00:23:13]` is we're adding up integers, right? `[00:23:17]` So don't get the impression `[00:23:18]` it's always gonna be addition, `[00:23:20]` but you might need to do something `[00:23:22]` where you combine the results of all the child calls

## [00:23:23]

![screenshot at 00:23:23](frames/frame_0037.jpg)

`[00:23:26]` and maybe fold in something from the current note as well `[00:23:30]` to get the result.

## [00:23:45]

![screenshot at 00:23:45](frames/frame_0038.jpg)

## [00:23:50]

![screenshot at 00:23:50](frames/frame_0039.jpg)

`[00:23:51]` You know, I applied for this teacher free access thing `[00:23:53]` and they haven't got back to me. `[00:23:56]` Okay, right, says nine. `[00:23:57]` Yay. `[00:23:59]` And if you want to, you can, you know, `[00:24:00]` step through how this all works, right? `[00:24:02]` Great.

## [00:24:05]

![screenshot at 00:24:05](frames/frame_0040.jpg)

`[00:24:07]` Okay, we're making good progress. `[00:24:09]` We're not all the way there, but we're pretty close. `[00:24:11]` Okay. `[00:24:13]` So I don't want you to get the impression `[00:24:14]` this only applies to trees, `[00:24:15]` although, you know, trees are a really good place for it. `[00:24:20]` And we'll talk more about that later. `[00:24:23]` We can also apply to lists. `[00:24:25]` And I'm gonna give you some silly examples `[00:24:28]` because often on lists, the examples are silly, you know, `[00:24:32]` but I swear that this is prep for something. `[00:24:37]` So, you know, like, I'm not just wasting your time. `[00:24:43]` So I'm just gonna copy paste this out `[00:24:44]` because it's ugly.

## [00:24:50]

![screenshot at 00:24:50](frames/frame_0041.jpg)

`[00:24:51]` Okay, I know, I know, let's just turn your brain off. `[00:24:52]` Let's try it. `[00:24:53]` Okay, so what I'm gonna do is `[00:24:54]` I'm gonna calculate the length of a list `[00:24:57]` and you can try to figure out `[00:24:59]` for yourself what DNC stands for. `[00:25:02]` I'm gonna try to calculate the length of a list this way. `[00:25:04]` So if the list length is one or zero, just return that. `[00:25:09]` Otherwise, find the index of halfway `[00:25:14]` and then take the left side of the list and recurse on it `[00:25:18]` and take the right side of the list and recurse on it, right? `[00:25:22]` And so recurse on both those sides and add up those lengths. `[00:25:28]` And so this works and it's done, right?

## [00:25:35]

![screenshot at 00:25:35](frames/frame_0042.jpg)

`[00:25:39]` I don't know, let's give it a different name `[00:25:51]` so that you're not thinking that it matters `[00:25:55]` that this is off to go to Python tutor. `[00:26:05]` Okay, and so it calls it on the whole list `[00:26:10]` and then it calculates the midpoint `[00:26:14]` and then it's actually, `[00:26:16]` I could have done this in a separate step in the code `[00:26:18]` then you'd see it build the list. `[00:26:19]` This is your, you know, your weekly reminder

## [00:26:20]

![screenshot at 00:26:20](frames/frame_0043.jpg)

`[00:26:21]` that slicing has to build a new list `[00:26:24]` and then it calls on this one `[00:26:27]` and that one's gonna cut it up `[00:26:30]` and then it goes, oh, you're one. `[00:26:31]` And then it handles the other side. `[00:26:32]` Oh, yours length one as well. `[00:26:35]` And then we get the return value of two. `[00:26:36]` So we added the one on the one, right? `[00:26:38]` And then this guy to the other side that didn't do yet. `[00:26:39]` And then it's gonna cut this up as well. `[00:26:41]` And it's gonna say that's one. `[00:26:43]` That's gonna, right? `[00:26:45]` Gotta cut this up. `[00:26:46]` You're one, you're one, those add up to two. `[00:26:49]` Now the two and one of the two or three, `[00:26:50]` the two and three or five, blah, blah, blah, blah, blah, `[00:26:55]` okay, cool, 10. `[00:26:58]` Goofy little example. `[00:26:59]` Oh, I'm sorry, I just wasted your time for a minute there. `[00:27:02]` I've been so good. `[00:27:03]` Let's try it again. `[00:27:03]` Sorry, I don't wanna re-record this video

## [00:27:04]

![screenshot at 00:27:04](frames/frame_0044.jpg)

`[00:27:07]` and I don't know how to edit videos. `[00:27:09]` Here it is, cutting and cutting and returning one. `[00:27:14]` And then it's gotta do the three. `[00:27:17]` I apologize for making you listen to me `[00:27:21]` while I was just showing you a code that you already seen. `[00:27:23]` That's really gross. `[00:27:24]` Okay, so where is the bit where, see there? `[00:27:31]` It's figured out that there's a lot of things `[00:27:34]` there, it's figured out that this, `[00:27:36]` that the left side was one and the right side is two, `[00:27:39]` so it's about to answer that this thing has length three. `[00:27:43]` Boom, and there it is, `[00:27:45]` it figured out the right side is length three. `[00:27:46]` Earlier it figured out the left side is length two, `[00:27:48]` the right side is length three,

## [00:27:49]

![screenshot at 00:27:49](frames/frame_0045.jpg)

`[00:27:49]` so this whole thing must be length five. `[00:27:51]` Boom, and it returns that, right? `[00:27:53]` But now it's got the other side. `[00:27:54]` Okay, here's the other side, `[00:27:55]` and it's said again, you gotta split it into two, `[00:27:58]` split those into one and one and that's two `[00:28:00]` and now the three and one and two `[00:28:03]` and that's one and that's one and this one. `[00:28:05]` Right, and we go to the end, and there's the 10. `[00:28:08]` Okay, back to the code, `[00:28:12]` one real fast additional example.

## [00:28:14]

![screenshot at 00:28:14](frames/frame_0046.jpg)

`[00:28:15]` I need to take my own, whoa, that works? `[00:28:17]` Okay, I'm learning something. `[00:28:19]` Anyway, here's another dumb example. `[00:28:25]` I just took the same code again, `[00:28:28]` but now I'm, if the list length is empty, `[00:28:33]` I return zero, if the list length is one, `[00:28:35]` I return the single value, `[00:28:36]` and this is adding up all the values in the list. `[00:28:39]` Again, these are both absolutely ridiculous, `[00:28:41]` but they do work, right? `[00:28:43]` And so you wouldn't ever wanna write code like this `[00:28:46]` unless you were specifically told to prove that you can, `[00:28:49]` but you can trace them, you can see the process, `[00:28:54]` and we will do something a little bit like this `[00:28:56]` that's actually useful in the future.

## [00:28:59]

![screenshot at 00:28:59](frames/frame_0047.jpg)

`[00:29:01]` So the one thing that you're supposed to notice `[00:29:03]` in this size thing, and in these things, right, `[00:29:07]` is that when we get our answers back from the subproblems, `[00:29:12]` we have to do something to get the answer `[00:29:15]` to our current thing. `[00:29:16]` That's what all three of those have in common. `[00:29:17]` And then something I want you to notice `[00:29:19]` just about these ones, in the tree case, `[00:29:23]` our subproblems were handed to us, right? `[00:29:25]` What's our subproblem? `[00:29:26]` Our subproblem is a child. `[00:29:27]` We didn't have to make a decision about that, `[00:29:29]` it was just the obvious natural thing, `[00:29:30]` and that's really nice. `[00:29:32]` But in this case, our subproblems, `[00:29:35]` we had to decide on what our subproblems were. `[00:29:38]` And the way we did it was really dumb, `[00:29:39]` but that's okay, it works, is my point, it works. `[00:29:42]` Okay, so let's just wrap up.

## [00:29:44]

![screenshot at 00:29:44](frames/frame_0048.jpg)

`[00:29:52]` I've already written out a summary here, `[00:29:53]` I hope we can agree that it's true, `[00:29:54]` let's see if we agree. `[00:29:57]` So making multiple recursive calls `[00:29:58]` isn't any more theoretical complicated, `[00:30:00]` we didn't have to learn a new theory, `[00:30:03]` although it may or may not be more complicated in practice, `[00:30:05]` we did have to learn some new, `[00:30:08]` you know, we just had to cope, `[00:30:09]` had to cope with more. `[00:30:12]` We looked at a silly but simple example `[00:30:14]` in maybe too much detail, what did I mean by that? `[00:30:16]` Oh, I mean, I've erased it now. `[00:30:23]` Oh, the ruler, right, the silly ruler. `[00:30:28]` We learned to do DFS with recursion,

## [00:30:29]

![screenshot at 00:30:29](frames/frame_0049.jpg)

`[00:30:30]` which is really, really easy and really elegant. `[00:30:33]` And don't get me wrong, if DFS was the only thing `[00:30:36]` it was for, I do think recursion DFS is nicer `[00:30:40]` than iterative DFS, but like, `[00:30:44]` we have now gotten into a problem `[00:30:45]` where the solution is nicer with recursion, `[00:30:47]` but not nicer enough `[00:30:50]` that it would be worth learning recursion for. `[00:30:52]` Right, like if you already knew recursion, great, `[00:30:55]` but you wouldn't learn it for this, `[00:30:55]` but don't worry, don't worry, `[00:30:57]` something worth it is coming up. `[00:30:59]` Well, I guess technically post order `[00:31:02]` is one of the answers, right? `[00:31:04]` Post order is easy this way `[00:31:06]` and it's not easy the other way `[00:31:09]` unless you're willing to do the whole post order `[00:31:12]` and save the results `[00:31:13]` and then go back through them backwards,

## [00:31:14]

![screenshot at 00:31:14](frames/frame_0050.jpg)

`[00:31:14]` which a student correctly pointed out to me `[00:31:16]` and I hadn't thought about it and good point. `[00:31:20]` But even though that is possible, `[00:31:23]` it's not a good way of doing things `[00:31:24]` because you have to like pre-calculate everything `[00:31:26]` and remember everything. `[00:31:27]` So this is a better way of doing it. `[00:31:31]` And then the final lesson that we kind of went on about `[00:31:32]` is that you can use the return value `[00:31:34]` for some things if we have to `[00:31:36]` and we sometimes do have to, right? `[00:31:38]` And that we saw in trees `[00:31:41]` with the counting all the nodes, `[00:31:43]` although you'll hopefully be able to imagine `[00:31:46]` that I might quiz you on some other example, right? `[00:31:49]` And it applies to lists, `[00:31:50]` even if my example sucked. `[00:31:53]` And hopefully that's everything you need to know `[00:31:56]` because I'm out of notes. `[00:31:59]` See you in class.

## [00:31:59]

![screenshot at 00:31:59](frames/frame_0051.jpg)
