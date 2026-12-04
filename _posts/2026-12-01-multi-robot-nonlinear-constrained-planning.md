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

Similar as before, I am writing up work that was predominantly done by a student (Giovanni Ielmini) a while ago during my time as a postdoc.{% include sidenote.html text='With some additional integration work to make things more reliable, but at its core, this is work done by a student, with minor implementation improvements.'%}
Since the planner that he started from was quite messy, and I was not completely happy with how the planner ended up performing with nonlinear constraints, the integration of the planning problems with nonlinear constraints and the solvers for them took longer than I wanted.

Generally, the code and the problems are in the multi-robot multi-goal benchmark repository [here](https://github.com/vhartman/multirobot-pathplanning-benchmark). [add link to actual commit]

# Multi-goal problems with nonlinear constraints
Before we are going to look at specifics for implementing planning with nonlinear constraitns in our setting, we are going to have a look at what problems we are actually trying to solve.
The examples that we will have in various different forms as constraints are: 
- orientation constraints on the objects we are moving: could be to avoid spilling something, or could be a proxy for a suction cup cont being able to allow forces in all diections equally well, or
- relative end effector constraints, enabling handling objects with multiple manipulators, or
- distance constraints on objects.

Many of the problems that we will be using here are extensions from the previous post on dealing with affine constraints, and simply add (nonlinear) constraints that need to be satisfied in addition to the affine constraints.
Some examples of scenarios with nonlinear constraints are in the gallery below.

<link rel="stylesheet" href="{{ '/assets/multi-robot-planning-but-faster/scenario-gallery.css' | relative_url }}">
<script src="{{ '/assets/multi-robot-planning-but-faster/scenario-gallery.js' | relative_url }}" defer></script>
{% include scenario-gallery.html clips=site.data.nonlinear_scenarios.gallery id="nonlinear-scenario-video" label="Nonlinear constrained scenarios" media_root="/assets/multi-robot-nonlinear-constraints/scenarios/" %}

Of these, the examples we will use as running examples here are then:

- Opening a cabinet with one robot, inserting some objects with another robot, and closing it again.
- Stacking four cube with a bimanual husky.
- Assembling a shelf-like thing using three UR5 robots that need to hold the parts
- Sorting objects while keeping them upright with the Openarm arms that are mounted on a UR10.

# Planning with nonlinear constraints
There is nothing particularly novel when planning with nonlinear constraints compared to planning with affine constraints on an algorithmic level, but we need to change many crucial implementation details to get it to work.
More importantly, our projection operators will be more complex, and we do not have the nice property from before that a linear interpolation between two constraint-fulfilling configurations is also constraint-fulfilling.
This has two major implications that will influence a couple of implementation details of the algorithm:
- Projection onto the manifold will be computationally (much) more expensive.
- We will need to check and project all points on an edge onto the manifold as well.

Effectively, this just means that we need to take a lot of care on when and how we project, and how we steer in order to extend our RRT-Trees.
Additionally, the distance between cofigurations on the constraint manifold is very hard to determine, so all our distance computation will be an underestimation, which can prolong planning times as well, since we are usually too optimistic about samples (and if they can help us to improve the solution).

#### Projection of configurations

The core operations that we need for our sampling based planner when dealing with constraints are the same as always: (1) sampling, (2) steering, and (3) shotcutting once we found a plan.
In all of these we need some projection operator to bring configurations that lie in the ambient configuration space (i.e. the part that does not fulfill the constraints) on the manifold that fulfills the constraints.

We will assume here that we get our constraints in a similar form as before: We assume that the constraints are differentiable.
More formally, we assume that we are given a constraint in the form $$F(q) = 0$$ (or $$G(q) \leq 0$$) meaning that we can compute the constraint violation at the current configuration (compared to just getting a binary yes/no if the constraint is fulfilled, which is what we get for collisions).

Additionally, since we assume that the constraints are differentiable, we have access to the Jacobian.
Concretely, that means that we we solve the problem $$F(q) = 0$$ iteratively, by taking steps in the direction to fulfill this equality.
The step-diretion is given by the constraint violation and the jacobian.
Concretely, we do:

[...]

The assumptions we made above mean that 
1. we neeed to evaluate the constraint very often, and 
2. we also need to compute the jacobian very often.

Therefore, it would be very nice if anything where we deal with the constraints would be fast.
McVAMP achieves this by compiling the constraints, and the vectorizing evaluations.

I do not want to go all that way, but the constraint evaluation through rai became a bottleneck at some point, and thus we added numba constraint kernels that are automatically generated from the kinematic trees and the environment.
This enables fast constraint evauation, and also batching of constraint evaluation through vectorization.

#### (Informed) Sampling
As in the previous post we do again have the problem to decide how we sample, and how we do informed sampling later on.
The problem becomes a bit mroe difficult here bedcause techicallly, we want to obtain samples on the constraint-manifold, and this constraint manifold mighr be very nonlinear.

Practically, this is done in the same way as wuth affine constraints, ie we smaple in the ambient space, and then project onto the manifold as before.
However, there is a bit of nuance in order to deal with the complexity of the constraints, and the intersection of the constraints with the goal configurations, and possibly with other affine constraints.

Paticularly:
- For transitiosn we do ..
- If we have affine constraints, we do ...
- For general informed sampling, we do ...

#### Steering/extending the tree

Once we have a sample, we do again steerin the direction of the random sample from the point in the tree that i sclosest.
However, we do have the problem that we are not only steering in the direction, and needing to do collision checking, we also need to stay on the constraint-fulfilling manifold.

The standard way to do this is to tae a step, project back to the manifold, and repeat until we reach the random configuration, or for a maximum number of steps.
For the baseline, this is also what we do here.

The more involved version is ...

#### Shortcutting
Finally, once we found a path, we do shortcutting as we always do before continuing to refine the plan using informed sampling.

Shortcutting becomes much more compute-demanding than before since we need to project everything to the constraint manifold in addition to collisoin checking.
As previously already mentioned, this is every single state that we have on an edge that needs to be projected to the manifold.
This means taht we need to consider allocating compute differently, and consider rearranging computations, or interleaving the collision check and the constraint check in order to stop expensive computations as quickly as possible if we know an edge can either not be collision free, or is not on the manifold.

Other than that, shortcutting works the same way as it usually does in our problem setting.
We (1) choose a set of indices from the configuration, (2) sample a segmet of the path that does not cross mode-boundaries, and (3) choose indices on the path in there between which we shortcut.
Then we linearly interpolate, and project the new path onto the manifold, check if the path is actually shorter than the original path, and if it is still collision free.

The main thing we want to make sure is that we apply the correct shortcut operator to all our segments, and that we continue enabling shortcutting normally: there are many unconstrained segments, and we want to ensure that we can just as easily shortcut them as before.

# Experiments
You have already seen valid paths for all the constrained problems here, so that means we were obviously successful in implementing solvers for the problems.

As always, I am interested in time-to-initial-solution, and in having planners that converge to good solutiosn.
Ideally, we soul dalso have some optimzality guarantees, but in practice, I like it better to have a planner that onverges quicly to a good solution, than having a planner that has optimality guarantees, but is very slow.

In the following, we will compare the basic version of a nonlinear planner with some of the more involved choices we made, i.e., the changes to vanilla shortcutting, and the way we sample things.
However, I want to point out that due to the order in which I am merging things now, this builds on top of a planner that already has a relatively quick collision checking backend, and thus it is already not the most trivial implementation you could have.

we will first start with some convergence curves, and the profiles of the baseline.

[convergence curves]

[profiles]

And we then compare it to the optimized version:

[convergence curves]

[profiles]

finally, for compelteness, here's the the convergence curves for all the scenarios shown above in the gallery:

[...]

# Conclusion

The implementation we have here now is a relatively basic version of planning with constraints: We literally just project to the manifold, and deal with a bunch of bookkeeping.
I doubt that this is the best we can do, but it is the level I am willing to go for for a benchmark.

We also added a bunch of fun scenarios for anyone wanting to try things.

As usual, it proved to be quite sensible to look at profiles from time to time during implementatio since various parts of the code took turns to be extremely inefficient:
- Projection was slow at some point.
- reinsertion of shortcuts was slow at some point.

Additionally, we can again see that
- The bottleneck does not seem to be the path quality itself anymore, but the fact that we are currently always sticking to one set of ik solutions instread of considering multiple: This is seemingly the biggest leverage to get better solutions
- Sticking with the same order is likely also limiting.