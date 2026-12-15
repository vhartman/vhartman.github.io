---
layout: post
title:  "RobotChessBench: Can your robot play (bullet) chess?"
date:   2026-12-08 12:00:00 +0200
permalink: /robot-chess-bench/
# categories: path-planning
---

<p class="preface">
Agents are getting smarter and smarter, and people are claiming that you should ditch specialized robotic algorithms, and just hook up your favorite LLM to control your robot - and it works surprisingly well!

But every time I see one of those videos, there is a multiplier in the range of 2x to 20x shown somewhere small in the corner.
<!-- I hate sped up videos. -->

<!-- So I wanted to have a benchmark where speed actually matters in addition to accuracy, and reliability. -->
In industry, speed matters almost as much as reliability. 
But trying to get your robot to insert a part really quick in a hole is really boring.

So I am going to try to sell chess as a benchmark to you.
<!-- How does time come in? Well, we play bullet chess. -->
</p>

In industry, cycle time matters.
You are not going to deploy your robot in a factory if the videos you show me have a multiplier in some corner that is above 1.
The only multipliers I would like to see in robot videos are multipliers below 1 because your robot is way too fast for me too see what is going on otherwise.{% include sidenote.html text='I am moving goalposts, sue me.'%}
But I think we are slowly getting there, especially with Generalist and Physical Intelligence.

I am personally also guilty of producing robots that do slow things, and are only bearable to watch if you speed the video up.{% include sidenote.html text='I think - hope - that my work in the past is consistent with this wold view. I think, looking back, I was often trying to get things to work reliably but also fast.'%}
But I always found that a bit annoying, and I think people are overindexing on unlocking more capabilities, vs. the not-so-sexy job of getting things reliable and fast.

# The case for chess as robotic benchmark
I wanted to make robots play chess since a while, but this never happened for a variety of reasons, sadly.{% include sidenote.html text='One of the reasons is that it is hard to publish.'%}
I also think the task of playing chess with robots in itself is kinda boring if you do not see this is a task to optimize hard:
Chess consists of two main parts: (1) thinking where you want to move your pieces, and (2) moving your pieces - and they are both solved.

The part of thinking where you want to move your pieces is solved - sorry to tell you, but you are not going to win aginst a chess engine no matter who you are.
The second part, moving your pieces, is effectively just a pick and place problem.
Robotic pick and place is solved if you accept the robot being slow or unreliable.{% include sidenote.html text='Normally, you get to pick two from \{fast, reliable, flexible\}. For our problem, flexible is already picked for you, so you get to pick one'%}{% include sidenote.html text='For some reason, people still insist on trying to train ACT with a bunch of demos to play chess?'%}

However, if you actually sit down and try to get this to run (even just in a sufficiently realistic sim), you realize that playing chess with a robot under realistic settings is not as easy as I am making it sound.
You need very high reliablity, since chess is not only a few moves, but many in series, and you should ideally not throw around your pieces.
The 80 percent reliability that your average robotics learning paper achieves is sadly not going to cut it, since you are going to drop your pieces every 5th move.
If that's the robot that you want to sell me - sorry to break the news to you: A 5 year old child is going to perform better than this.

I think chess in general is a fun benchmark for robots mostly because of the reliability aspect that you need.
If you end up throwing around your pieces (or your opponents pieces), chess rules state that you must restore the pieces to their correct position on your own time.
That means that you get a direct penalty if your policy fucks up, and you need to fix it before you are allowed to continue (which is a hard problem in itself to be honset).

The nice thing here is that you do not need to make up some metric that somehow combines the speed and the reliability with how well it plays.
You get that for free, since you will just lose against a faster/more reliable opponent.

So I hope that with this, I convinced you that chess might be an interesting benchmark for you or your favorite {agent, LLM, VLM, VLA, world model, RL policy}.

But if you are not buying it yet, I have some more arguments for you: the benchmark is what you make of it. You can
- Play chess from pixel observations!
- Give your robot a dexterous hand if you believe that this is the way to go!
- Use more than one robot! (even though FIDE rules do forbid that, I think it mkes for an interesting multi-robot benchmark if you use the robots nicely, and do not just use one robot for pressing the clock)

And if you think all of this is still too simple (I do, personally), you can decrease the time your robot has to do the move.{% include sidenote.html text='I think many of these aspects are also given in industrial tasks: Insert cables fast but be reliable. Do a long horizon task without interventions, etc etc. But obviously, a game is more fun than looking at your robot inserting pegs in holes.'%}
Additionallly to all these points, you get an ELO score, and you can run your favorite approach directly against others (that might be using completey different approaches) by playing them.

So it is a fun benchmark combining intelligence and agility.
<!-- It is also nice that you can - through ELO - compare wildly different approaches - run your agent on this, or run your classical stack here - the ELO score will rank you, and tell you where you stand. -->

# RobotChessBench
I am calling this RobotchessBench{% include sidenote.html text='I wanted to call this ChessBench first, but this does already exist [here](https://chessbench.ai/), [here](https://www.chessbench.live/), [here](https://chessbench.hunterchen.ca/), and [here](https://www.chess-bench.com/methodology). Seems like I was the first one checking if the name is taking before committing to it.'%}, and RobotChessBench is effectively this: You have a chess board, you have a robot with an end-effector of your choice, you have a chess clock, and your goal is to win against the other robot (or a magic policy, or a human).

To give an inspiration for how this could look like if you make the time controls tight enough, see below.
Playing bullet chess is usually done online - it is _very_ hectic if you play this over the board.

<iframe style="display:block; margin: 1em auto; width: 100%; max-width: 600px; aspect-ratio: 16 / 9; border: 0;" src="https://www.youtube.com/embed/8u77NdOawlI" title="Bullet chess - GM Tang vs. GM Firouzja" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>

And for us it looks like this:

[gif/video of the chess setup in mujoco]

#### The details

Solving this problem at once - i.e. playing chess quickly from pixel observations - is hard, and I think it makes sense to make life easier through some simplifications to get started.
So I am adding options to get some privileged information, and I'll also provide some simpler interfaces than just the torques to control the robots.

Stockfish is also available in the benchmark as chess engine, so that one could treat this as pure agile robotics pick-and place problem, and for example focus on reliable grasping, instead of focusing on the intelligence part.
Doing everything yourself is obviously going to be faster and - in the limit - more reliable, and thus very likely higher ELO.

When running your policy, you can choose the environment that you play in. That includes
- The robot that you want to use, including the end effector
- The time control, and increment.
- The shapes of the pieces, starting with simple boxes, and going to actual [Staunton tournament pieces](https://en.wikipedia.org/wiki/Staunton_chess_set).
- The observation that your policy takes - pixels, or some privileged state information.

There's also the option to do this either in a nominal version of the environment (perfectly identified robot with no delay of the control commands, perfect mass matrix, exactly known friction) or something a bit harder (and closer to reaity, with all of the above being unknown and/or noisy).
By default we run this in mujoco, but there's also other physics backends for testing if your policy is overfitting to a single simulator, or if there's a chance that this might work in reality as well.

**What are you supposed to implement?**
Since there are a couple of modular baseline agents already (see below), this can be chosen by yourself!
As said above, this benchmark is what you make of it - if you want to focus on getting the fastest pixel to move-decision, but don't want to bother with actually controlling a robot, you can use the control/planning that is there already.
This type of problem would then be very close to ChessBench, but with the addition of testing image understanding.{% include sidenote.html text='Which would honestly not be super relevant if you give memory to your agent, because then it just knows where the pieces are.'%}

If, on the other hand, you want to run this all end to end with a ~~VLM/world model/LLM~~ policy, you can also do that! Ingest pixels, or the discrete board state, and output torques or end-effector poses.

#### Some baselines

I am implementing some very simple baselines:
- An agent that tries to never knock something over, and just moves some pieces quickly in order to avoid timing out.
- ..

And then, I also tried to hillclimb a little bit to get something that is challenging to beat already:
- ...

In addition to these, I also added stockfish-agents at different elo levels with 0-delay mgic moves to anchor the ELO estimates. 
They get the ground truth board state, and the only needed time is their compute time to figure out the move.
The pieces then magically teleport to the desired pose.

**Game gallery**
Here's a couple replays of games that happened.
I chose them not completely at random but rather to showcase some behaviors of agents, and some failures that still happen.
Particularly, some failures and recoeries, but also some nice behaviors like recovery and some of the optimizations like moving captured pieces to the border of the board, and [...]

[gallery]

**Elo evolution**
So how do all of these agents compare, and how did that change over the development time?
I had them play tournaments in 3 different time controls to see how they perform aganst each other, and to get an estimate how good they are.

first, there is the evolution of the elo of the best agent over time.

[plot ...]

And the we have the tables of the elo at the publishing time:

[one o the time controls being very slow - basically classical chess]

[insert elo tables at time of publishing]

# Initial learnings
As in all optimization problems, the difficulties and challenges that need to be solved in getting a better agent changed over time, and changed with the removal of previous bottlenecks. 
In the following, I am going to skip over the fact that having a better chess engine to determin how we want to move clearly helps at being better at chess.
The initial version of a chess engine that I had was a agent written simple python implementation at ~1500 ELO that was also fairly slow.
The second version was then compiling that to a faster C implementation, enabling deeper search, and giving a ~2500 ELO engine, that was then hampered by the physical execution of moves massively.

Initially, the main problem seemed to be speed in general - just optimizing away super simple and slow movements that took a lot of time each turn.

Then, at some point, it became compute: computing movement was slow, and state estimation from pixels was slow.
Once this was optimized away, the issue became the strength of the chess engine, and to make them stop blundering everythign everywhere.

After that, the next thing I looked t was recovery behaviours: At this point, the main ELO differences were still caused by the agents timing out, and the main timeout issues were knocking over pieces, and not being able to reliable put them back upright.

Then, most of the easy things were done, and I moved to micor optimizations and basically went in a loop optimizing one thing, then another, until I was back at the first thing again because it was a bottleneck now. 
Some examples are: pre-positioning the arms, better endgames, even faster movements, dropping pieces off faster, moving faster when the arm had nothing grasped, grasping more reliable, optimizing piece recovery again, enabling more efficient movements through positioing the end effector correctly.

evenetually, i got rid f the complete open lopp execution to deal with the noisier environments, and added more and more observations like f/t sensing, and gripper forces to time grasping better.

Now, all of this is fairly classical robotics, and my personal belief is that thosoe agents are quite good now, and you will have a hard time beating them with generalist models.
I think mor specific traied policies for e.g., recovery behaviors have a very good chance to be better than the heuristics I did make up though.

But I think this is the point!
Your agent/VLA/world model is not competing against a dumb baseline in many cases, in many settings you are competing against a working classical solution, and even though I spent some time optimizing this classical stack here, it was very simple, and so 'generality' of your agent is not the best selling point, if you can just vibe your way to a very good working clasic specialist robot policy.

#### Limitations
There is the obvious limitation that there are no psychological games against your opponent goign on here.
In classical chess agains thumans, you can try to bring your opponent out of his preparation by playing possibly suboptimal but unexpected moves.
That being said, this does not really work for chess engins that do not have feelings.

The policies are not really aware of time.
I thik a proper game theoretic approach can still win here over the agents that are there now.
You can play for tme - the agents will never do that.

# Conclusion
Pls use the benchmark, and ty to convince me that your favorite LLM is good at it.
I would like to see someone with creative approaches or a very good harness figure this out, and possibly also someone that has the ability to spend more on tokens to run a proper ablation.

I do sadly not have the robots to test this out in reality, but I would be extremely happy to see this on a real robot system (sim is always easy!), and would be happy to help if someone set this up!

some fun facts:
- having a body costs you ~600 elo