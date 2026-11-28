---
layout: post
title: "Multi-robot multi-goal planning with nonlinear constraints"
date: 2026-11-27 12:00:00 +0200
# permalink: /faster-multi-robot-planning/
categories: path-planning
# published: false
---

<p class="preface">
This post is a continuation of the 'making-myself-finally-finish-stuff'-series.
In a previous post, we looked at how to add constraints in general to motion planners, and how the formulation of the multi-robot multi-goal planning problems changes in order to accomodate constraints.
We looked at this on the example of affine constraints since they are relatively simple, and didn't need complex projection machinery.

Now, we are finally bringing this to a close, and we add nonlinear constraints.
</p>

Before reading this, I would recommend having a look at [part 1 on planning with affine constraints in multi-goal multi-robot problems](path-planning/2026/11/01/multi-robot-planning-with-constraints.html).

Similar as before, I am writing up work that was predominantly done by a student (Giovanni Ielmini) a while ago during my time as a postdoc.
Since the planner that he started from was quite messy, and I was not completely happy with how the planner ended up performing with nonlinear constraints, the integration of the planning problems with nonlinear constraints and the solvers for them took longer than I wanted.

The code and the problems are in the multi-robot multi-goal benchmark repository [here](https://github.com/vhartman/multirobot-pathplanning-benchmark).

# Multi-goal planning problems with nonlinear constraints
Before we are going to start with the actual question on what the specific things were that we are doing here to deal with nonlinear constraints when having multiple robots, we are going to have a look at what problems we are actually trying to solve.

The main examples that we will have in various different forms as constraints are: 
- orientation constraints on the objects we are moving:could be to avoid spilling something, or could be a proxy for a suction cup cont being able to allow forces in all diections equally well.
- relative end effector constraints, enabling handling objects with multiple manipulators.

Many of the problems here are extensions from the previous post on dealing with affine constraints, and simply add osme more (nonlinear) constraints that need to be satisfied. 
The examples we will use as running examples here are then:

- Opening a cabinet and inserting things, and closing it agian.
- Bimanual husky stacking
- Trimanual Ur5: Overlapping constraint on many robots
- Orientation constraints on the carrier example: This combines affine and nonlineat constraints, and has multiple active constraints on different subsets of the robots

[videos in gallery form]

# Planning with nonlinear constraints
There is nothing particularly novel when planning with nonlinear constraints vs planning with affine constraints on an algorithmic level.
compared to before, we do have some more difficulties, in that our projection operators will be more complex, and we do not have the nice property from before that a linear interpolation between two constriant fulfilling configurations is also constraint fulfilling.
This has two major implications:
- Projection onto the manifold will be computationally more expensive.
- We will need to project all edges onto the manifold as well.

Effectively, this just means that we need to take a lot of care on how we project, and how we steer in order to extend our rrt-tree.
There is also the annoying thing that the distance between cofigurations is very hard to determine, and everything we do is an approximatio.

#### Projection

We will assume here that we get our constraints in a similar form as before: We assume that the constraints are differentiable, and we also assume that we do know which robot-indices are involved.
More formally, we assume that we are given a constraint in the form $$F(q) = 0$$ (or $$G(q) \leq 0$$) meaning that we can compute the constraint violation at the current configuratino.
With access to the jacobian, we can then iteratively bring a configuration closer to constraint-satisfaction.

Concetely, this means

#### (Informed) Sampling
As in the previous post we do again have the problem to decide how we sample, and how we do informed sampling lter on.

#### Shortcutting
Shortcutting becomes much more compute-demanding than before since we need to poject everything to the constraint manifold.
This means taht we need to consider allocating compute differently.

Other than that, shortcutting works the same way: choose an index set, sample a run, and choose indices in there.
Then project, and check if the path is actually shorter than the original path.

The main thing we want to make sure is that we apply the correct shortcut operator to all our segments, and that we continue enabling shortcutting normally: there are many unconstrained segments, and we want to ensure that we can just as easily shortcut them as before.

# Experiments
You have already seen valid paths for all the constrained problems here, so that means we were obviously successful in implementing solvers for the problems.

As always, I am interested in time-to-initial-solution, and in having planners that converge to good solutiosn.
Ideally, we soul dalso have some optimzality guarantees, but in practice, I like it better to have a planner that onverges quicly to a good solution, than having a planner that has optimality guarantees, but is very slow.

we will first start with some convergence curves:

[convergence curves]


[profiles]

# Conclusion

The implementation we have here now is a relatively basic version of planning with constraints: We literally just project to the manifold, and deal with a bunch of bookkeeping.
I doubt that this is the best we can do, but it is the level I am willing to go for for a benchmark.

We also added a bunch of fun scenarios for anyone wanting to try things.

As usual, it proved to be quite sensible to look at profiles from time to time during implementatio since various parts of the code took turns to be extremely inefficient:
- Projection was slow at some point.
- reinsertion of shortcuts was slow at some point.