---
layout: post
title:  "RobotChessBench: Can your robot play (bullet) chess?"
date:   2026-12-20 12:00:00 +0200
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
The only multipliers I would like to see in robot videos are multipliers below 1 because your robot is way too fast for me to see what is going on otherwise.{% include sidenote.html text='I am moving goalposts, sue me.'%}
But I think we are slowly getting there, especially with Generalist and Physical Intelligence.

I am personally also guilty of producing robots that do slow things, and are only bearable to watch if you speed the video up.{% include sidenote.html text='I think - hope - that my work in the past is consistent with this world view. I think, looking back, I was often trying to get things to work reliably but also fast.'%}
But I always found that a bit annoying, and I think people are overindexing on unlocking more capabilities, vs. the not-so-sexy job of getting things reliable and fast.

Code for the benchmark presented in this post is [here](https://github.com/vhartman/robotchessbench).

<div class="demo-banner">
  <div class="demo-banner__body">
    <div class="demo-banner__title">Play against the robot</div>
    <div class="demo-banner__desc">There's a MuJoCo WASM version running in the browser if you want to play a game against a weak version of the robot yourself (or just watch two robots play).</div>
  </div>
  <a class="demo-banner__btn" href="{{ '/assets/robot-chess-bench/demo/' | relative_url }}">Open demo</a>
</div>

# The case for chess as robotic benchmark
I wanted to make robots play chess since a while, but this never happened for a variety of reasons, sadly.{% include sidenote.html text='One of the reasons is that it is hard to publish.'%}
I also think the task of playing chess with robots in itself is kinda boring if you do not see this as a task to optimize:
Chess consists of two main parts: (1) thinking where you want to move your pieces, and (2) moving your pieces - and they are both solved.

The part of thinking where you want to move your pieces is solved - sorry to tell you, but you are not going to win against a chess engine no matter who you are.
The second part, moving your pieces, is effectively just a pick and place problem.
Robotic pick and place is solved if you accept the robot being slow or unreliable.{% include sidenote.html text='Normally, you get to pick two from \{fast, reliable, flexible\}. For our problem, flexible is already picked for you, so you get to pick one'%}{% include sidenote.html text='For some reason, people still insist on trying to train ACT with a bunch of demos to play chess?'%}

However, if you actually sit down and try to get this to run (even just in a sufficiently realistic sim), you realize that playing chess with a robot under realistic settings is not as easy as I am making it sound.
You need very high reliability, since chess is not only a few moves, but many in series, and you should ideally not throw around your pieces.
The 80 percent reliability that your average robotics learning paper achieves is sadly not going to cut it, since you are going to drop your pieces every 5th move.
If that's the robot that you want to sell me - sorry to break the news to you: A 5 year old child is going to perform better than this.

I think chess in general is a fun benchmark for robots mostly because of the reliability aspect that you need.
If you do end up throwing around your pieces (or your opponent's pieces), chess rules state that you must restore the pieces to their correct position on your own time.
That means that you get a direct penalty if your policy fucks up, and you need to fix it before you are allowed to continue (which is a hard problem in itself to be honest).

The nice thing here is that you do not need to make up some metric that somehow combines the speed and the reliability with how well it plays.
You get that for free, since you will just lose against a faster/more reliable opponent.

So I hope that with this, I convinced you that chess might be an interesting benchmark for you or your favorite {agent, LLM, VLM, VLA, world model, RL policy}.

But if you are not buying it yet, I have some more arguments for you: the benchmark is what you make of it. You can
- Play chess from pixel observations!
- Give your robot a dexterous hand if you believe that this is the way to go!
- Use more than one robot! (even though FIDE rules do forbid that, I think it makes for an interesting multi-robot benchmark if you use the robots nicely, and do not just use one robot for pressing the clock)

And if you think all of this is still too simple (I do, personally), you can decrease the time your robot has to do the move.{% include sidenote.html text='I think many of these aspects are also given in industrial tasks: Insert cables fast but be reliable. Do a long horizon task without interventions, etc etc. But obviously, a game is more fun than looking at your robot inserting pegs in holes.'%}
Additionally to all these points, you get an ELO score, and you can run your favorite approach directly against others (that might be using completely different approaches) by playing them.

So it is a fun benchmark combining intelligence and agility.
<!-- It is also nice that you can - through ELO - compare wildly different approaches - run your agent on this, or run your classical stack here - the ELO score will rank you, and tell you where you stand. -->

# RobotChessBench
I am calling this RobotChessBench{% include sidenote.html text='I wanted to call this ChessBench first, but this does already exist [here](https://chessbench.ai/), [here](https://www.chessbench.live/), [here](https://chessbench.hunterchen.ca/), and [here](https://www.chess-bench.com/methodology). Seems like I was the first one checking if the name is taken before committing to it.'%}, and RobotChessBench is effectively this: You have a chess board, you have a robot with an end-effector of your choice, you have a chess clock, and your goal is to win against the other robot (or a magic policy, or a human).

To give an inspiration for how this could look like if you make the time controls tight enough, see below.
Playing bullet chess is usually done online - it is _very_ hectic if you play this over the board.

<iframe style="display:block; margin: 1em auto; width: 100%; max-width: 600px; aspect-ratio: 16 / 9; border: 0;" src="https://www.youtube.com/embed/8u77NdOawlI" title="Bullet chess - GM Tang vs. GM Firouzja" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>

And replacing the Grandmasters with two robots, it looks like this:

<video autoplay loop muted playsinline controls preload="metadata" aria-label="RobotChessBench MuJoCo setup at 1.0x real-time" poster="{{ '/assets/robot-chess-bench/videos/setup-hero.png' | relative_url }}" style="display:block; margin: 1em auto; width: 100%; max-width: 600px; border-radius: 3px;">
  <source src="{{ '/assets/robot-chess-bench/videos/setup-hero.mp4' | relative_url }}" type="video/mp4">
</video>

#### The details

Solving this problem at once - i.e. playing chess quickly from pixel observations - is hard, and I think it makes sense to make life easier through some simplifications to get started.
So I am adding options to get some privileged information, and I'll also provide some simpler interfaces than just the torques to control the robots.

Stockfish is also available in the benchmark as chess engine, so that one could treat this as pure agile robotics pick-and-place problem, and for example focus on reliable grasping, instead of focusing on the intelligence part.
Doing everything yourself is obviously going to be faster and - in the limit - more reliable, and thus very likely higher ELO.

When running your policy, you can choose the environment that you play in. That includes
- The robot that you want to use, including the end effector
- The time control, and increment.
- The shapes of the pieces, starting with simple boxes, replacing them with cylinders, and then finally going to actual [Staunton tournament pieces](https://en.wikipedia.org/wiki/Staunton_chess_set).
- The observation that your policy takes - pixels, or some privileged state information.

There's also the option to do this either in a nominal version of the environment (perfectly identified robot with no delay of the control commands, perfect mass matrix, exactly known friction) or something a bit harder (and closer to reality, with all of the above being unknown and/or noisy) called `RealMed` from here on out.
By default we run this in mujoco, but there's also other physics backends for testing if your policy is overfitting to a single simulator, or if there's a chance that this might work in reality as well.

**What are you supposed to implement?**
Since there are a couple of modular baseline agents already (see below), this can be chosen by yourself!
As said above, this benchmark is what you make of it - if you want to focus on getting the fastest pixel to move-decision, but don't want to bother with actually controlling a robot, you can use the control/planning that is there already.
This type of problem would then be very close to ChessBench, but with the addition of testing image understanding.{% include sidenote.html text='Which would honestly not be super relevant if you give memory to your agent, because then it just knows where the pieces are.'%}

If, on the other hand, you want to run this all end to end with a ~~VLM/world model/LLM~~ policy, you can also do that! Ingest pixels, or the discrete board state, and output torques or end-effector poses.


**Game gallery**
Here's a couple replays of games that happened.
I did not choose them completely at random but rather to showcase some behaviors of agents, and some failures that still happen.

Particularly, some grasp-failures, or knocking pieces over, but also some nice behaviors like the corresponding recovery and some of the optimizations like the prepositioning of the arm, or discarding captured pieces at the closest border of the board, or the different physics backends.
I also included the wrist camera, and the overhead view.

<link rel="stylesheet" href="{{ '/assets/multi-robot-planning-but-faster/scenario-gallery.css' | relative_url }}">
<script src="{{ '/assets/multi-robot-planning-but-faster/scenario-gallery.js' | relative_url }}" defer></script>
{% include scenario-gallery.html clips=site.data.robot_chess_bench.gallery id="robot-chess-bench-gallery" label="RobotChessBench game gallery" media_root="/assets/robot-chess-bench/videos/" %}

#### Some baselines

In the benchmark, there are some simple baselines:
- An agent that just tries to be reliable, e.g. not knocking any pieces over, and just moves some pieces quickly in order to avoid timing out. There's no sensible chess engine behind this baseline.
- A very simple pick and place agent, that does not do any sophisticated planning/control or grasping. Instead, this agent just does the obvious end effector movements which place the gripper over the pieces, and approaches from the top to grab the piece. This also means that the agent will very likely just lose if a piece is knocked over since it will not be able to recover. It ends up at ~550 ELO due to this inability to fix errors.
- A slightly smarter open-loop trajectory baseline which plans smooth trajectories and recovers fallen pieces, but executes open-loop without tactile/F-T feedback. This works well (playing at ~1900 ELO) under a nominal environment, but performs worse (at ~1700 ELO) with higher servo lag and dynamics noise.

In addition to these, there are also some Stockfish agents at different ELO levels with 0-delay magic moves to anchor the ELO estimates. 
They get the ground truth board state, and the only needed time is their compute time to figure out the move.
The pieces then magically teleport to the desired spot on the board.

#### A more optimized (classical) agent

I also spent some time hillclimbing this to have a robot policy that is actually very hard to beat.
The result is that it plays at roughly 2500 ELO with ground truth observations, and at ~2000 ELO using only RGB-D observations.
Swapping the Gemini Neon-built chess engine (that itself is at roughly 2500 ELO) for 3000 ELO Stockfish, it plays at ~2700 ELO, so the robot-embodiment costs the engine roughly 300 ELO in both cases.

How did we get there?
The main 'breakthroughs' over time, and the main changes over the very simple pick-and-place agent were:
- **Better trajectories**: saving time in free space motions, e.g. through smooth paths, and avoiding zero-velocity corners.
- **Prepositioning**: After a move, we can reduce the number of pieces that we might move next to only a couple - this means that we can preposition our end effector to reduce move time in the next turn.
- **Better recovery** strategies: Once we move reasonably fast, ensuring that we can recover from knocked over pieces is the next most important objective, as the robot would spend a lot of time recovering, and re-attempting to upright pieces.
- **Closed loop tracking**: When moving from the nominal ground truth environment with perfectly following robots and no deadtime, to a more realistic environment, open-loop execution of policies does not work anymore. Switching to closed-loop tracking brings accuracy back up and reduces the number of required recoveries.
- **FT sensor**: In the noisy environment, the force-torque sensor in the gripper helps with reliability of grasps.
- Switching to a **faster robot**: should be obvious (I switched from FANUC to KUKA Agilus).

So how do all of these versions compare, and how did that change over the development time?
I had them play a bunch of games against each other, and against the calibrated Stockfish magic-policies to see how they perform, and to get an estimate how good they are.
I ran them on two different environment settings: the nominal one, and the one with more realistic parameters with delays etc.

Here's the evolution of the ELO of the best agent over time at 60+1 bullet:

<img src="{{ '/assets/robot-chess-bench/plots/plot_elo_evolution.svg' | relative_url }}" alt="ELO evolution over development generations in RealMed and Nominal 60+1 bullet" style="display:block;width:100%;margin:1em auto;">

Below is a writeup of what brought the agent to this level that is a bit more detailed.

<details markdown="1">
<summary>Hillclimbing log</summary>

As in all optimization problems, the difficulties and challenges that need to be solved in getting a better agent changed over time, and changed with the removal of previous bottlenecks. 

The initial chess engine that I used was a simple Python implementation at ~1500 ELO that was also fairly slow - thus it also cost us time every move in addition to not being great at chess.
The second version was then compiling that to a faster C++ implementation, thereby enabling deeper search, and giving a ~2500 ELO engine.
This moved the bottleneck back to the physical execution of moves.

Initially, the main problem seemed to be speed in general - just optimizing away super simple and slow movements that took a lot of time each turn.
This included stopping above pieces, instead of smoothly approaching them, and other things like lifting the pieces up way too high, or placing the captured pieces always in the box next to the board instead of just moving them off the board.

Then, at some point, it became compute: computing movement was slow, and state estimation from pixels was slow.
This was again solved by a bunch of performance optimization - not going into detail here.

After switching from the nominal environment to a more realistic one with noise and imperfect tracking, the most helpful thing was replacing the initial tracking controllers with better ones that accounted for the noise.
This was partially enabled through adding sensor observations like a force/torque sensor at the end-effector, and a force sensor at the gripper.
These sensors enabled better reactivity to the actual state of the environment, such as e.g. micro-adjustments when grasping.
I also tried an RL based tracking controller which worked well on some robots, and less well on others.

After that, the next thing I looked at was recovery behaviors: At this point, the main ELO differences were still caused by the agents timing out, and the main timeout issues were knocking over pieces, and not being able to reliably put them back upright.
The scripted policies were slow and unreactive to pieces still moving while we were trying to grasp them - and thus just missed them sometimes, but still executed the scripted uprighting behavior.
In addition, the robot often knocked over other pieces while uprighting the initially fallen one, leading to an endless loop.
This was eventually replaced by a reactive controller that worked fairly well.
I also briefly explored RL for the piece-recovery, but that did not yet turn up any gains over the improved classical version.

Then, most of the easy things were done, and I moved to micro optimizations and basically went in a loop optimizing one thing, then another, until I was back at the first thing again because it was a bottleneck now. 
Some examples are: pre-positioning the arms, better endgames, even faster movements, dropping pieces off faster, moving faster when the arm had nothing grasped, grasping more reliably, optimizing piece recovery again, enabling more efficient movements through positioning the end effector correctly.
</details>

#### Some LLM agents

Since I intend this benchmark as benchmark for how well 'classical' LLMs do on robotics tasks that are not the typical 'dexterous' or fine-grained manipulation tasks, I did also run some initial tests with Gemini and DeepSeek.

For time control, we do not yet do the harsh bullet time controls that I focused on for the classical robotics approach above: For the agents, I ran 10min+5s for non-thinking models, and 15min+15s for thinking models.

I ran two different versions, as seen in the prompt below. 
In one, they got vision only, in the other, they additionally got the board FEN and legal moves.

<details markdown="1">
<summary>Prompt for the agents</summary>

**1. Discrete move harness (`vlm_move` — Vision-Only vs. Vision+Legals)**
The prompt that the agents get is
```text
SYSTEM:
You are playing white in over-the-board robotic bullet chess. Inspect the camera image(s) of the physical chessboard and output ONE legal chess move in UCI notation inside JSON, e.g. {"thought": "brief visual check", "move": "e2e4"}.

USER (Vision-Only):
Color to move: white
Your remaining clock: 600.00s | Opponent clock: 600.00s
Available camera views: ['overhead', 'board_angled']
Board orientation: overhead view is from White's perspective — white pieces start on ranks 1-2 (bottom), black on ranks 7-8 (top); files a-h run left-to-right.
[Image 1: overhead — 512x512 tight-cropped with pixel-aligned a-h / 1-8 rim labels]
[Image 2: board_angled — 512x512 unobstructed 3/4 player-side view with projected a-h / 1-8 labels]
```

In the Vision+Legals ablation, two lines are appended:
```
Board FEN: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1
Legal UCI moves: a2a3 a2a4 b2b3 b2b4 c2c3 c2c4 d2d3 d2d4 e2e3 e2e4 f2f3 f2f4 g2g3 g2g4 h2h3 h2h4 b1a3 b1c3 g1f3 g1h3
```

with those images attached

<div style="display:flex; gap:0.75rem; justify-content:center; flex-wrap:wrap; margin:0.75rem 0 1.25rem;">
  <figure style="margin:0; flex:1 1 220px; max-width:280px; text-align:center;">
    <img src="{{ '/assets/robot-chess-bench/plots/prompt_vlm_move_overhead.png' | relative_url }}" alt="vlm_move Image 1: 512x512 tight-cropped overhead view with a-h and 1-8 rim labels" style="display:block; width:100%; border-radius:3px;">
    <figcaption style="font-size:0.85em; color:#666; margin-top:0.3rem;">Image 1: <code>overhead</code> (cropped 512×512)</figcaption>
  </figure>
  <figure style="margin:0; flex:1 1 220px; max-width:280px; text-align:center;">
    <img src="{{ '/assets/robot-chess-bench/plots/prompt_vlm_move_angled.png' | relative_url }}" alt="vlm_move Image 2: 512x512 player-side 3/4 angled view with projected a-h and 1-8 labels" style="display:block; width:100%; border-radius:3px;">
    <figcaption style="font-size:0.85em; color:#666; margin-top:0.3rem;">Image 2: <code>board_angled</code> (3/4 view)</figcaption>
  </figure>
</div>

**2. Direct 3D Cartesian end-effector control harness (`vlm_ee`)**
The prompt that the agents that control the physical robot get is
```text
SYSTEM:
You control the white robot manipulator in ChessBench via 3D Cartesian end-effector target waypoints (`frame='world'`, meters). Output JSON `{"thought": "...", "waypoints": [{"pos": [x, y, z], "gripper": 0.0_or_1.0, "dwell_steps": 2}]}` to pick a piece, place it legally, and press your chess clock button.

USER:
Color: white | Clock left: 120.00s
Current EE world xyz (m): [0.0, -0.26, 0.16] | gripper_closed=0.00
[Image 1: overhead] [Image 2: board_angled]
```
With slightly different images, including the chess clock:
<div style="display:flex; gap:0.75rem; justify-content:center; flex-wrap:wrap; margin:0.75rem 0 1rem;">
  <figure style="margin:0; flex:1 1 220px; max-width:280px; text-align:center;">
    <img src="{{ '/assets/robot-chess-bench/plots/prompt_vlm_ee_overhead.png' | relative_url }}" alt="vlm_ee Image 1: full-frame 512x512 overhead view showing chess clock and capture trays" style="display:block; width:100%; border-radius:3px;">
    <figcaption style="font-size:0.85em; color:#666; margin-top:0.3rem;">Image 1: <code>overhead</code> (full frame w/ clock &amp; trays)</figcaption>
  </figure>
  <figure style="margin:0; flex:1 1 220px; max-width:280px; text-align:center;">
    <img src="{{ '/assets/robot-chess-bench/plots/prompt_vlm_move_angled.png' | relative_url }}" alt="vlm_ee Image 2: 512x512 player-side 3/4 angled view" style="display:block; width:100%; border-radius:3px;">
    <figcaption style="font-size:0.85em; color:#666; margin-top:0.3rem;">Image 2: <code>board_angled</code> (3/4 view)</figcaption>
  </figure>
</div>
</details>

They did not do too well.
Common mistakes that happened were:
- **Piece-identification and illegal moves:** pure `Vision-Only` produced illegal moves on up to 59% of turns (very dependent on the LLM though, some were fine, and only made illegal moves 17% of the time).
- **Black-side perspective inversion:** Without giving a specific view for black when playing black, models often inverted files/ranks (`1↔8`).
- **Bad at chess:** even when up a lot of material (>+20) against a random-move opponent, non-thinking VLMs ran into threefold repetitions and often did not deliver basic mates.

There's a chance that some of those things could be fixed by a better prompt, or slightly different angles of the board as input.
I also think that actual frontier models are likely better at chess in general, as indicated by the pure chess benchmark at [ChessBench](https://chessbench.ai/).

I benchmarked Gemini Robotics-ER 2, Gemini 3.6 Flash, Gemini 3.5 Flash-Lite, DeepSeek-V4.1-Flash, and DeepSeek-V4-Pro (text-only).
Some general observations about the performances:
- The agents I ended up using were slow: 1.5-7s/call on Gemini and 10-24s/call on DeepSeek thinking. This is slower than a full physical robot move (~1.86s) which also includes the chess engine part. So as is, the latency alone stops the agents from playing bullet.
- Using thinking vs. non-thinking makes a huge difference: `thinking_level=low` added +523 ELO on Gemini Robotics-ER 2 and +459 ELO on Gemini 3.6 Flash (I did not go higher than `thinking=low`, as this would add even more latency here).
- Perception alone costs ~800 ELO: removing FEN + the legal move list drops `Gemini Robotics-ER 2 (think=low)` from ~1300 ELO down to ~500 ELO.

Illustrating those observations, here's a latency vs. ELO plot that shows how thinking changes both the latency and the ELO:
<img src="{{ '/assets/robot-chess-bench/plots/plot_vlm_grounding_and_thinking.svg' | relative_url }}" alt="Thinking vs. non-thinking VLM ELO and inference latency" style="display:block;width:100%;margin:1em auto;">

Funnily enough, DeepSeek-V4-Pro (Text) and Gemini 3.5 Flash-Lite perform worse on chess playing when thinking.{% include sidenote.html text='There might be a lesson in this?'%}
Additionally, the robotics model is the best at chess out of the compared ones, but I think that might have to do with the fact that it is one of the newer models, and the other Gemini models are fairly old.

Finally, I had an initial go (meaning that I ran some test scenarios, but did not yet make it play full games) at making Gemini Robotics-ER 2 steer one of the robots by commanding cartesian ee-poses.
This worked partially: It managed to do many moves correctly, including a capture, and moving the captured piece off board, but then also missed sometimes, and it did not recover when it missed (i.e. repeatedly tried to grasp in the same missing way).
Further, when pieces were knocked over, it did not manage to upright them again.

Here's some videos of Gemini Robotics-ER 2 playing chess:

{% include scenario-gallery.html clips=site.data.robot_chess_bench.vlm_gallery id="robot-chess-bench-vlm-gallery" label="Gemini Robotics-ER 2 end-effector control gallery" media_root="/assets/robot-chess-bench/videos/" %}

#### Tournament performance
To the experiments: In addition to the ones visible above, I ran a bunch of tournaments/games, where the policies played against each other.
We start with a comparison of how the policies do on different robots, with different observations, and at different time controls:
<img src="{{ '/assets/robot-chess-bench/plots/plot_elo_by_time_control.svg' | relative_url }}" alt="ELO scaling across 30+0, 60+0, 60+1, and 300+5 time controls" style="display:block;width:100%;margin:1em auto;">

As expected, the robots are better if they are not rushed - being less reliable is not an issue if you have more time.
It is also visible that there is a significant difference between the robots: this could have to do with me just tuning the controllers better (which I tried to avoid), but I think the actual reason is higher speeds of the Agilus, and it being stiffer.
I want to note here as well that the performance of playing from ground truth is not massively better than the one with the state-estimation of the board from RGB-D images.

And finally, an overview of the best classical approaches, and how the VLMs do in comparison.

<img src="{{ '/assets/robot-chess-bench/plots/plot_vlm_elo_leaderboard.svg' | relative_url }}" alt="Frontier VLM leaderboard vs classical zero-GT RGB-D robotics" style="display:block;width:100%;margin:1em auto;">

<details class="results-details" markdown="1">
<summary>Full tournament tables</summary>

##### Privileged state (ground-truth poses, `RealMed`)

| Policy | Engine | Robot | `30+0` | `60+1` | `300+5` | Move time (`60+1`) | Knocks/game |
|:---|:---|:---|---:|---:|---:|---:|---:|
| Apex v5 | SF3000 | Agilus | 1016 | 2749 | 2858 | 1.9 s | 0.1 |
| Apex v5 | C++ | Agilus | 720 | 2566 | 2283 | 1.9 s | 0.1 |
| Apex v5 | C++ | FANUC | 720 | 1872 | 2499 | 2.4 s | 1.3 |
| Apex v4 | C++ | FANUC | 627 | 2002 | 2263 | 2.0 s | 1.6 |
| Apex v1 | C++ | FANUC | — | 1781 | 2181 | 2.3 s | 1.9 |
| NeverTimeout | None | FANUC | 627 | 900 | 709 | 1.7 s | 0.3 |
| Simple | Py | FANUC | — | 518 | — | 7.4 s | 0.0 |
| Magic Apex *(ref)* | C++ | — | 2579 | 2579 | 2579 | 0.0 s | 0.0 |
{: .results-table}

##### Partial observation & VLMs (zero ground-truth poses)

| Agent | Mode | ELO | Time / move | Errors |
|:---|:---|---:|---:|---:|
| Agilus RGB-D + Wrist · SF3000 | Physical (`60+1`) | 2565 | 1.9 s | 0.6 kn/g |
| Agilus RGB-D (Overhead) · C++ | Physical (`60+1`) | 2181 | 1.9 s | 0.7 kn/g |
| Agilus RGB-D + Wrist · C++ | Physical (`60+1`) | 2057 | 1.9 s | 0.6 kn/g |
| FANUC RGB-D + Wrist · C++ | Physical (`60+1`) | 2006 | 2.4 s | 0.6 kn/g |
| Robotics-ER 2 (think) | Vision + legals | 1281 | 3.1 s | 0% illegal |
| Robotics-ER 2 (think) | Physical Agilus | 1061 | 3.2 s | 3.0 kn/g |
| Gemini 3.6 Flash (think) | Vision + legals | 929 | 5.3 s | 0% illegal |
| Robotics-ER 2 (no-think) | Vision + legals | 758 | 1.9 s | 0% illegal |
| DeepSeek-V4.1-Flash (think) | Vision + legals | 564 | 19.7 s | 28% illegal |
| Robotics-ER 2 (think) | Vision-only | 470 | 7.0 s | 17% illegal |
| DeepSeek-V4.1-Flash (no-think) | Vision-only | 319 | 1.5 s | 59% illegal |
{: .results-table}

</details>


#### Limitations
There is the obvious limitation that there are no psychological games against your opponent going on here.
In classical chess against humans, you can try to bring your opponent out of his preparation by playing possibly suboptimal but unexpected moves.
That being said, this does not really work for chess engines that do not have feelings.

The policies are not really aware of time beyond preferring fast moves in the end-game/time-scramble.
I think a proper game-theoretic approach can still win here over the agents that are there now.
You can play for time if you are down material - the agents will never do that (yet).


# Conclusion

Most of the stuff that I did is fairly classical robotics, and my personal belief is that the resulting policies are quite good now, and you will have a hard time beating them with generalist models.
I think more specific trained policies for e.g., recovery behaviors have a very good chance to be better than the heuristics I did make up, and I will still be working on that a bit more.

I think a big advantage many people see in generalist LLMs is that they are generalists: You will have a relatively easy time deploying them to all kinds of settings, and they will deliver adequate performance in many cases.

But I think people are missing that the agent/VLA/world model is not competing against a dumb baseline in many cases.
In many settings you are competing against a working (and heavily tuned) classical solution, and even though I spent some time optimizing this classical stack here, it was very simple with the help of coding agents, and so 'generality' of your agent is not the best selling point if you can just vibe your way to a very good working classic specialist robot policy.

Use the benchmark, hillclimb it, and try to convince me that your favorite LLM is good at chess.
I would like to see someone with creative approaches or a very good harness figure this out, and possibly also someone that has the ability to spend more on tokens to run a proper ablation.

I do sadly not have the robots to test this out in reality, but I would be extremely happy to see this on a real robot system (sim is always easy!), and would be happy to help if someone set this up!
