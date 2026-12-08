---
layout: post
title: "Multi-robot multi-goal planning with nonlinear constraints"
date: 2026-11-27 12:00:00 +0200
# permalink: /faster-multi-robot-planning/
categories: path-planning
# unlisted: true
# published: false
---

<p class="preface">
This post is a continuation of the 'making-myself-finally-finish-stuff'-series.
In a previous post, we looked at how to add constraints in general to motion planners, and how the formulation of the multi-robot multi-goal planning problems changes in order to accommodate constraints.
We looked at this on the example of affine constraints since they are relatively simple, and didn't need complex projection machinery.

Now, we are finally bringing this to a close, and we add nonlinear constraints.
</p>

Before reading this, I would recommend having a look at [part 1 on planning with affine constraints in multi-goal multi-robot problems](/path-planning/2026/11/01/multi-robot-planning-with-constraints.html).

Similar as before, I am writing up [work that was predominantly done by a student](https://doi.org/10.3929/ethz-c-000799873) (Giovanni Ielmini) a while ago during my time as a postdoc.{% include sidenote.html text='With some additional integration work to make things more reliable, but at its core, this is work done by a student, with minor implementation improvements.'%}
Since the planner that he started from was quite messy, and I was not completely happy with how the planner ended up performing with nonlinear constraints, the integration of the planning problems with nonlinear constraints and the solvers for them took longer than I wanted, but here we are now!

Generally, the code and the problems are in the multi-robot multi-goal benchmark repository [here](https://github.com/vhartman/multirobot-pathplanning-benchmark/tree/a73c250286892157e1b4a79ba5c72e41a95c2605).

# Multi-goal problems with nonlinear constraints
Before we are going to look at specifics for implementing planning with nonlinear constraints in our setting, we are going to have a look at what problems we are actually trying to solve.
The examples that we will have in various different forms as constraints are: 
- orientation constraints on the objects we are moving: could be to avoid spilling something, or could be a proxy for a suction cup not being able to allow forces in all directions equally well, or
- relative end effector constraints, enabling handling objects with multiple manipulators, or
- distance constraints on objects.

Many of the problems that we will be using here are extensions from the previous post on dealing with affine constraints, and simply add (nonlinear) constraints that need to be satisfied in addition to the affine constraints.
Some examples of scenarios with nonlinear constraints are in the gallery below.

<link rel="stylesheet" href="{{ '/assets/multi-robot-planning-but-faster/scenario-gallery.css' | relative_url }}">
<script src="{{ '/assets/multi-robot-planning-but-faster/scenario-gallery.js' | relative_url }}" defer></script>
{% include scenario-gallery.html clips=site.data.nonlinear_scenarios.gallery id="nonlinear-scenario-video" label="Nonlinear constrained scenarios" media_root="/assets/multi-robot-nonlinear-constraints/scenarios/" %}

Of these, the examples we will use as running examples here are

- **Cabinet stocking**: Opening a cabinet with one robot, inserting some objects with another robot, and closing it again (the nonlinearity comes from being required to follow the hinge joint of the door).
- **Bimanual husky**: Stacking four cubes with a bimanual husky (the nonlinear constraint is keeping the end effectors in a fixed relative transformation).
- **Three arm assembly**: Assembling a shelf-like thing using three UR5 robots that need to hold the parts (similar to before: we need to keep the three end effectors in fixed transformations with respect to each other).
- **Carrier sorting**: Sorting objects while keeping them upright with the Openarm arms that are mounted on a UR10 (the nonlinearity comes from the 'keeping the objects upright').

# Planning with nonlinear constraints
There is nothing particularly novel when planning with nonlinear constraints compared to planning with affine constraints on an algorithmic level, but we need to change many crucial implementation details to get fast solution times (or even to manage solving some of the problems at all).
Most importantly, our projection operators will be more complex, and we do not have the nice property from before that a linear interpolation between two constraint-fulfilling configurations is also constraint-fulfilling.
This has two major implications that will influence the algorithm:
- Projection onto the manifold will be computationally (much) more expensive.
- We will need to check and project all points on an edge onto the manifold as well.

Effectively, this just means that we need to take a lot of care on when and how we project, and how we steer in order to extend our RRT-Trees.
Additionally, the distance between configurations on the constraint manifold is very hard to determine, so all our distance computations will be underestimations, which can prolong planning times as well since we are usually too optimistic about samples (and if they can help us to improve the solution).

One complication that arises when constructing or formulating the problems is that the solutions we might get for transitions into a mode might not necessarily lie on the same manifold as the exit of the mode.
This is something that I am now taking care to ensure when setting up the scenes.
However, the proper way to deal with this would be to simply allow sampling multiple goals for a mode, and then letting the planner figure this out.{% include sidenote.html text='The planner can already deal with goal sets, I am just not going to mix this into the nonlinear constraint planning problem here to keep different issues separated for now.'%}

#### Projection of configurations

The core operations that we need for our sampling based planner when dealing with constraints are the same as always: (1) sampling, (2) steering, and (3) improving the path (with shortcutting) once we found a plan.
In all of these we need some projection operator to bring configurations that lie in the ambient configuration space (i.e. the part that does not fulfill the constraints) on the manifold that fulfills the constraints.

We will assume here that we get our constraints in a similar form as before: We assume that the constraints are differentiable.
More formally, we assume that we are given a constraint in the form $$F(q) = 0$$ (or $$G(q) \leq 0$$) meaning that we can compute the constraint violation at the current configuration (compared to just getting a binary yes/no if the constraint is fulfilled, which is what we get for collisions).

Additionally, since we assume that the constraints are differentiable, we have access to the Jacobian.
This means that we solve the problem $$F(q) = 0$$ iteratively by taking steps in the direction to fulfill this equality.
The step-direction is given by the constraint violation and the Jacobian.
Concretely, we stack all the constraints and their residuals, giving a combined residual $$r(q)$$ and Jacobian $$J(q)$$. At each iteration, we take a damped minimum-norm Gauss-Newton step:

$$
\Delta q = -J^\top \left(J J^\top + \lambda I\right)^{-1} r(q).
$$

This turns out to be cheaper and more reliable than minimizing $$\|q - q_0\|_2^2$$.
To get the step-size, we backtrack along $$\alpha = 2^{-p}$$ (with $$p = 0, 1, \dots $$), additionally clamping to the joint limits.
We accept the first step that reduces $$\|r(q)\|_2^2$$.

In case we additionally have affine equality constraints, we first project the seed-configuration onto the affine constraints, and then proceed to the projection, but we restrict the Gauss-Newton step to the nullspace $$Z$$ of the affine constraints by replacing $$J$$ with $$J_Z(q) = J(q) Z$$, giving the nullspace step 

$$\Delta z = -J_Z^\top (J_Z J_Z^\top + \lambda I)^{-1} r(q),$$ 

which we map back to the configuration space via $$\Delta q = Z \Delta z$$.

So we see that in our planner, and specifically in the iterations during the projection,
1. we need to evaluate the constraints very often, and 
2. we also need to compute the Jacobian very often.

Therefore, it would be very nice if anything where we deal with the constraints and computations involving the constraints would be fast.
In order to see what we need to do to make this fast, we need to have a look at the constraints, and what we need to compute in order to evaluate them, and in order to evaluate the Jacobian of them.

The examples that we are looking at usually involve some sort of end-effector constraint, meaning that we will always need to compute the forward kinematics of the robot, and its derivatives.
Usually, you would assume that computation of FK is not a bottleneck, but if you do this during iterative projection, and for many configurations at a time, it does become a bottleneck.

Recent work from Zak Kingston presented [McVAMP](https://commalab.org/papers/mcvamp/) which achieves fast constraint satisfaction by compiling the constraints, and vectorizing evaluations.

I do not want to go all that way, but since the constraint evaluation through rai became a bottleneck at some point, we added numba constraint kernels that are automatically generated from the kinematic trees and the environment.
This enables fast constraint evaluation, and also lets us batch calls inside the compiled loop to amortize Python-to-Numba dispatch overhead (especially noticeable for cheap single-state checks).

#### (Informed) Sampling
As in the previous post we do again have the problem to decide how we sample, and how we do informed sampling later on.

For **'uniform' sampling**{% include sidenote.html text='Uniform is not really what you are getting since the projection isdoing fun things to our originally uniform samples.'%}, we follow a similar approach as for the affine sampling: The most basic approach here is to sample configurations in the ambient space, and project them onto the manifold using our projection operator.
It does turn out that this is not the best we can do, and we have two improvements.

1. In general, we do not always sample from the uniform ambient space, but a certain percentage of random samples are generated by choosing an existing node in the tree (which fulfills the constraints!), applying some Gaussian noise, and then projecting onto the manifold.
2. If we have active affine constraints, we sample inside the affine constraints (using the machinery from [part 1](/path-planning/2026/11/01/multi-robot-planning-with-constraints.html)), and then run the projector in the affine constraints' nullspace.

For **informed sampling**, the problem becomes more difficult here than before: in addition to requiring the configurations to be able to improve the cost that we have currently, the samples need to be on the constraint-manifold (and collision free of course!).

Practically, this is done in the same way as with affine constraints, i.e. we sample in the ambient space that can improve the cost of the current path, and then project onto the manifold as before, and check again if the resulting sample can improve the cost.
However, there is a bit of nuance in order to deal with the complexity of the constraints, and the intersection of the constraints with the goal configurations, and possibly with other affine constraints.

Summarizing:
- For transitions we collect the constraints of both modes that we are trying to connect, and project on the combined set of all of them. 
- If we have affine constraints, we project our initial random sample on the affine constraints, and then restrict our projection steps to stay in the affine constraint. 
- For general informed sampling, we sample in the informed set on the ambient space and project them as before, and then check if the configuration can improve the cost.

#### Steering/extending the tree

Once we have a random sample on the manifold, we steer in the direction of the random sample from the point in the tree that is closest to it.
Compared to before, we do not only want to avoid collisions on our path, but we also need to stay on the constraint-fulfilling manifold.

The standard way to do this is to (1) linearly interpolate towards the random sample, (2) take a step in this direction, (3) project back to the manifold, (4) check if the projected sample is still collision free, and (5) repeat until we reach the random configuration, or for a maximum number of steps.

There are two opposing goals here: we would like to take large steps in order to reach the random sample quickly.
However, depending on the constraints we have, the manifold that we need to stay on could be very curved, and large steps bring us far away from the manifold then.
The solution is then usually to take relatively small steps.
For the baseline, this is also what we do here.

For the more involved version that performs better, we apply four changes:

1. Instead of running a constant small stepsize, we adapt the stepsize: We start with a big stepsize, and halve it if projection fails.
2. Extension works similar to [CBiRRT2](https://journals.sagepub.com/doi/abs/10.1177/0278364910396389): Vanilla RRT would take one single (projected) step towards the random sample. We do up to four iterations of `steer` -> `project` -> `validate`.
3. Instead of doing all constraint, or all collision checks at the fine discretization of the edge at once, we first check the constraint validity coarsely, then do the full collision check, and then do the fine constraint check.
4. Finally, we also defer rewiring until we have found a first solution, in order to avoid checking and projecting many edges during rewiring.

#### Shortcutting
Once we found a path, we do shortcutting as we always do before continuing to refine the plan using informed sampling.
Shortcutting becomes much more compute-demanding than before since we need to project everything to the constraint manifold in addition to collision checking.
As previously already mentioned, this means every single state that we have on an edge needs to be projected to the manifold.

This means that we need to consider allocating compute differently, and consider rearranging computations, or interleaving the collision check and the constraint check in order to stop expensive computations as quickly as possible if we know an edge can either not be collision free, or is not on the manifold.
Practically, we do this similar to (3) above when extending the tree: We project interior points similar to a bisection order (i.e., we iteratively halve the edge with projection and collision-checking), and collision-check directly after.

Other than that, shortcutting works the same way as it usually does in our problem setting.
We (1) choose a set of indices from the configuration, (2) sample a segment of the path that does not cross mode-boundaries for the index set, and (3) choose indices on the path in there between which we shortcut.
Then we linearly interpolate, and project the new path onto the manifold, check if the path is actually shorter than the original path, and if it is still collision free.

The main thing we want to make sure is that we apply the 'correct' shortcut operator to all our segments: We do not want to invoke the complex projection where we do not need it.
We want to continue enabling shortcutting as before where possible: there are many unconstrained segments, and we want to ensure that we can just as easily shortcut them as before with the established methods.

# Experiments
You have already seen valid paths for all the constrained problems here, so that means we were obviously successful in implementing a planner for the new problems containing nonlinear constraints.

As always, I am interested in time-to-initial-solution, and in having planners that converge to good solutions.
Ideally, we should also have some optimality guarantees, but in practice, I like it better to have a planner that converges quickly to a good solution, than having a planner that has optimality guarantees, but is very slow.
That being said, the planners here act as baseline for other people to implement better solutions to the problems, and should be optimal (should because I never wrote down the proof, and there's likely bugs).

In the following, we will compare the basic version of a nonlinear planner with some of the more involved choices we made, i.e., the changes to vanilla shortcutting, and the way we sample things.
However, I want to point out that due to the order in which I am merging things now, this builds on top of a planner that already has a relatively quick collision checking backend, and thus it is already not the most trivial implementation you could have.

We begin with a microbenchmark of a pure constraint check, i.e., just evaluating the constraint, and checking if it is satisfied:

<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/constraint-check-microbenchmark.svg" alt="Per-query constraint satisfaction latency (log scale, microseconds) for single-state checks and discretized edge checks (resolution 0.05 rad) comparing RAI, Numba scalar, and Numba batch-64 across six nonlinear scenarios." style="display:block;width:100%;">
</figure>

Not surprising given the text before, relying on rai is the slowest version compared to the version using compiled numba kernels for forward kinematics, and the constraint function.
As always, batching calls is also very helpful, giving another factor ~3 speedup, resulting in roughly a magnitude speedup over the naive rai constraint computation.

We continue with some microbenchmarks of the projection operators: we look at this for the two cases we do have, namely the uniform free space proposals, and the tree-seeded proposals.

<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/projection-microbenchmark.svg" alt="Per-configuration projection latency (log scale, microseconds per configuration) across six nonlinear scenarios for free-space random proposals and local steering perturbations (sigma = 0.4 rad): SLSQP (RAI), backtracking Gauss-Newton (RAI), Numba scalar backtracking, and Numba batch-64 backtracking." style="display:block;width:100%;">
</figure>

The first thing to notice again is that replacing the naive SLSQP with the backtracking projection already gives us roughly a factor 10 speedup for both the uniform seed, and the tree-seeded configuration.
From there on, we get roughly a similar speedup as before when replacing the rai-based constraint evaluation with the compiled numba kernels, leading to a factor ~100 speedup in the end.

Batching is not as helpful for the projection as for the pure check, because we do only really get rid of the numba/python latency, and don't do proper vectorization like in e.g. McVAMP.

#### Planning baseline

Continuing with the full planners: we look at some convergence curves and the profiles of the baseline{% include sidenote.html text='The baseline uses RAI constraint evaluation, fixed (small) steering steps, uniform ambient projection, and standard eager rewiring/shortcutting. Note that we do already use backtracking in the projection step, and CBiRRT2-style-extension.'%} implementation. 
For the convergence curves, we compare two collision backends as well, namely the naive rai collision checking, and a customized version of the [coMotion](https://github.com/parasollab/comotion) collision checking, which relies on SIMD vectorization, and [is much faster](https://vhartmann.com/faster-multi-robot-planning/).

<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/baseline-convergence-log-log.svg" alt="Baseline nonlinear BiRRT* convergence across the four running examples (Cabinet stocking, Bimanual Husky, Three-arm assembly, Carrier sorting) over 5 seeds with a 45-second budget, showing RAI and CoMotion medians and interquartile ranges on log-log axes." style="display:block;width:100%;">
</figure>

As expected, when using the faster collision checking, the planner obtains plans significantly faster (duh).
However, the faster collision backend can not represent all the shapes and joints (yet) that rai (using FCL) can, and thus, it is unfortunately not yet the perfect silver bullet.
Additionally, we can see that in the complex, high dimensional problem of using the carrier with two arms, mounted on a UR10, and requiring to deal with affine constraints, and separate non-linear constraints for keeping the objects we grasp upright, no baseline-planner finds a path.

Looking at profiles of the planner using the RAI collision checking below, we can also see that the projection and constraint evaluation is a huge chunk of the computation time.
This was the justification for investing effort to speed up the projection operation, and the constraint evaluation.
<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/profile-baseline.svg" alt="Baseline RAI wall-time profile over a 45-second run across the four running examples (10 ms stack sampling, seed 22). Dashed vertical lines mark the first solution." style="display:block;width:100%;">
</figure>

#### Optimized planner

Summarizing the wall of text above the experiments here again: The optimized planner uses
- numba constraint kernels,
- tree seeded samples,
- backtracking projection (which is already used in the baseline as well though),
- adaptive steering, and
- deferred rewiring

This gives us the convergence curves below:

<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/optimized-convergence-log-log.svg" alt="Baseline (dashed) versus optimized (solid) nonlinear BiRRT* convergence across the four running examples for RAI and CoMotion over 5 seeds (45-second budget) on log-log axes." style="display:block;width:100%;">
</figure>

The dashed lines are the baseline curves from above.
The first thing to note is that in all cases the optimized planner is both faster to the initial solution, and finds better cost paths at the end of the compute time.
Additionally, the problem that was infeasible before is feasible for the optimized planner.

Looking at the profile of a planner using rai for collision checking, the compute time is now mostly used in the collision checks.
This is the same for the comotion collision checking backend (below in the toggleable box).

<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/profile-optimized.svg" alt="Optimized RAI wall-time profile over a 45-second run across the four running examples (10 ms stack sampling, seed 22). Dashed vertical lines mark the first solution." style="display:block;width:100%;">
</figure>

<details>
<summary>CoMotion backend profile (optimized)</summary>

<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/profile-comotion-optimized.svg" alt="Optimized CoMotion wall-time profile over a 45-second run across Cabinet stocking, Three-arm assembly, and Carrier sorting. Dashed vertical lines mark the first solution." style="display:block;width:100%;">
</figure>

</details>

Finally, for completeness, here are the convergence curves for all the scenarios shown above in the gallery, showing that the planner can in fact solve the problems.
The planner behaves different for different dimensionalities of problems (i.e. converging slower or faster), but generally coMotion as backend is faster, but the cost in the end is relatively close.

<figure style="margin:1.5rem 0;">
<img src="{{ site.url }}/assets/multi-robot-nonlinear-constraints/gallery-convergence-log-log.svg" alt="Optimized nonlinear BiRRT* convergence across all eight gallery scenarios (Cabinet stocking, Bimanual Husky, Three-arm assembly, Carrier sorting, Panel processing, RFL upright, Dual-stick maze, and Beam assembly) over 5 seeds (45-second budget, 90 seconds on Dual-stick maze) for RAI and CoMotion on log-log axes." style="display:block;width:100%;">
</figure>

# Conclusion

The implementation we have here now is a relatively basic version of planning with constraints in an RRT: We just project to the manifold, and deal with a bunch of bookkeeping.
We added a bunch of fun scenarios for anyone wanting to try things.

The optimizations we did were mostly necessary because we are using Python, and constraint evaluations and projection became a bottleneck. 
I doubt that this is the best we can do, but it is the level I am willing to go for a benchmark.

As usual, it proved to be quite sensible to look at profiles from time to time during implementation since various parts of the code took turns to be extremely inefficient. Two concrete examples:
- Projection was slow in the beginning, as visible quite clearly in the profiles. This went away completely when swapping out the naive projection with the better solver, and the compiled kernels.
- Reinsertion of shortcuts was slow at some point: Due to the small stepsizes we need to take because of the constraints, we did many nearest neighbor, and rewiring steps when inserting the new shortcutted paths.

It would likely be interesting to implement the improvements that McVAMP introduced, for our problems here as well.
However, we can see in the profiles that collision checking is by far the biggest lever that we should again look at first.

Additionally, it seems like the paths that we find for a problem are now reasonably close to the optimum for the specific problem.
This 'specific problem' is doing heavy lifting here, since we 
- currently always stick to one set of IK solutions when picking or placing instead of considering multiple possible grasp, or placement poses, and
- stick with a predetermined sequence of goals that we need to reach.

Instead, I think the bigger leverage to further decrease the cost of the solutions is now relaxing the problems.
We need to use the robots better in parallel by
- considering sets of goals, and
- formulating problems using the less constraining dependency graph formulation instead of pre-selecting goal-sequences.

There are environments in the benchmark for both of these already.

#### Citation

If you found this very helpful, please reach out and let me know, and/or cite our [multi-robot planning paper](/mrmg-planning), or [the poster](https://doi.org/10.3929/ethz-c-000799873) where the nonlinear constraint work originated.