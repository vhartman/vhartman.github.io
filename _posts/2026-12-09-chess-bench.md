---
layout: post
title:  "ChessBench: Can your robot play (bullet) chess?"
date:   2026-12-08 12:00:00 +0200
permalink: /chess-bench/
categories: path-planning
---

<p class="preface">
Agents are getting smarter and smarter, and people are claiming that you should ditch specialized robotic algorithms, and just hook up your favorite LLM to cotrol your robot - and it works surprisingly well!

But every time I see one of those videos, there is a multiplier in the range of 2x to 20x shown somewhere small in the corner.
I hate sped up videos.

So I wanted to have a benchmark where speed actually matters in addition to accuracy, and reliability.
In industry, speed matters almost as much as reliability. 
But trying to get your robot to insert a part really quick in a hole is really boring.

So I am going to try to sell chess as a benchmark to you. How does time come in? Well, we play bullet chess.
</p>

In industry, cycle time matters.
You are not going to deploy your robot in industry if the videos you show me have a multiplier in some corner that is above 1.
The only multipliers I would like to see in robot videos are multipliers below 1 because your robot is way too fast for me too see what is going on otherwise.{% include sidenote.html text='I am moving goalposts, sue me.'%}

I am personally also guilty of producing robots that do slow things, and are only bearable to watch if you speed the video up.{% include sidenote.html text='I think - hope - that my work in the past is consistent with this wold view. I think, looking back, I was often trying to get things to work reliably but also fast.'%}
But I always found that a bit annoying, and I think people are overindexing on unlocking more capabilities, vs. the not-so-sexy job of getting things reliable and fast.

# The case for chess as robotic benchmark
Since I worked a bit with dexterous manipulation in my postdoc I wanted to make my robots play chess with me.
This never happened for a variety of reasons, sadly.
I also think the task of playing chess with robots in itself is kinda boring:
Chess consists of two main parts: (1) thinking where you want to move your pieces, and (2) moving your pieces.
The part of thinking where you want to move your pieces is solved - you are not going to win aginst a chess engine.
The second part, moving your pieces, is just a pick and place problem.
Robotic pick and place is solved if you accept the robot being slow as shit.

However if you actually seit down and try to get this to run, you realize that this is still a problem actually.
You need very high reliablity, since chess is not only a few moves, but many in series, and you should ideally not throw around your pieces.
The 80 percent reliability that your average robotics learning paper claims to be state of the art is sadly not going to cut it, since you are going to drop your pieces every 5th move.

Sorry to break the news to you: A 5 year old child is going to perform better than this.

If you end up throwing around your pieces (or your opponents pieces), chess rules state that you must restore the piece to its correct position on your own time.
That means that you get a direct penalty if your policy fucks up.

I think chess in general is a fun benchmark for robots mostly because of the reliability aspect that you need.
You can also extend this as much as you want:
- Play chess from pixel observations!
- Give your robot a dexterous hand if you believe that this is the way to go!
- Decrease the time your robot has to do the move

Additionallly to all these points, you get an ELO score, and you can run your favorite approach directly against others by playing them.
So it is a fun benchmark combining intelligence and agility.
It is also nice that you can - through ELO - compare wildly different approaches - run your agent on this, or run your classical stack here - the ELO will rank you.

# ChessBench
So chess bench is effectively this: You have a chess board, you have a robot with an end-effecotr of your choice, and you have a chess clock, and your goal is to win.

Ultimately, the end-goal should be to do this using vision-input only, and action as output, ie the same thing a human is doing.

Playing bullet chess is usually done online - its _very_ hectic if you play this over the board.

[video]

So how does ou setup look?
We have a chess board, and we have two robots and we have a button to press, that acts as the chess clock:

[image of the chess setup in mujoco]

Your task is then - given some input that represents the chess board, both its continuous part, and the discretization that acts as the chess position - to win in the given time.

#### The details

However, this is hard, and I think it makes sense to make ife easier.
So I am adding optinos to get soem privileged information.
I am also adding a simple chess engine, so that one could e.g. first focus on the control of the robot, and for example the grasping, instead of having to do everythign directly yourself.

So some things to chooose:
- ee
- time control
- grasping difficulty (shapes of the pieces)
- shape of the input - pixels, or some privileged state information
- robot?

What are you supposed to implememnt?

You get persistentc compute: you also get to think during your opponents turn of course.
For now, you can not move if it is not your turn in order to not impair your opponents robot.
This wil likely change later on.

You can also precompute a bunch of things.