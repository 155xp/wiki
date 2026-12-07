---
visibility: public
title: "Calc Unit 4 Test: Rates in Context, Straight-Line Motion, Related Rates"
description: A study page for the AP Calculus AB Unit 4 test on Friday, December 11, covering how to read a derivative in a word problem, position, velocity and acceleration along a line, rates of change outside of motion, and related rates.
updated: 2026-12-07
mode: study
infobox:
  title: Test cheat sheet
  Test: Friday, December 11, 2026, in class
  Covers: 4.1 interpreting the derivative, 4.2 straight-line motion, non-particle rates, related rates
  Units of a derivative: Output units per input unit
  Motion: "$v = s'$, $a = v'$, speed $= |v|$"
  Speeding up: Velocity and acceleration have the same sign
  Related rates: Relate, differentiate with respect to time, then substitute
  Not confirmed yet: Linearization and L'Hospital's rule
---

**Unit 4 test: Friday, December 11.** Every topic on this page is the same move: a derivative tells us how fast something is changing, and the unit asks us to say what that means in a real situation. Reading a rate in a word problem is section 4.1. A particle moving back and forth on a line is section 4.2. Other quantities that change, like water in a tank, work the same way. Related rates is what happens when two changing quantities are tied together by a formula.

By the end of this page, you will be able to write a full-credit sentence for any $f'(a) = b$, say whether a particle is moving left, moving right, speeding up or slowing down, and set up a related rates problem from a blank page. The pictures are live, so drag the points and watch the numbers change as you read.

In this page, we will (1) start with a one-page review sheet, (2) learn to read a derivative in context, (3) work through straight-line motion, (4) carry the same ideas to quantities that are not a moving particle, (5) learn the related rates method, and (6) finish with a summary and a practice test.

::: note What is confirmed about the test
The teacher's posted lessons confirm 4.1, 4.2, non-particle applications and the start of related rates. Local linearization and L'Hospital's rule have not been taught in any posted lesson through December 6, so this page leaves them out. If a posted lesson adds them before Friday, they belong on this list.
:::

## One-page review sheet

::: note Reading a derivative in context (4.1)
- **Sentence:** At [input value with units], [quantity] is [increasing or decreasing] at a rate of [size of the derivative] [output units] per [input units].
- **Units:** $f'$ is output units per input unit. $f''$ is output units per input unit per input unit.
- **Sign:** positive means increasing, negative means decreasing.
- **Traps:** reading $f'(a)$ as an amount, forgetting the moment or the units, mixing up an average rate with an instantaneous one.
:::

::: note Straight-line motion (4.2)
- **Functions:** $s(t)$ is position, $v(t) = s'(t)$ is velocity, $a(t) = v'(t) = s''(t)$ is acceleration, and speed is $|v(t)|$.
- **Direction:** $v > 0$ is right or up. $v < 0$ is left or down. The particle turns around where $v$ changes sign.
- **Speeding up:** $v$ and $a$ have the same sign. **Slowing down:** they have opposite signs.
- **Average rate:** $\dfrac{s(t_2) - s(t_1)}{t_2 - t_1}$ is the average velocity, a slope between two points.
- **Distance vs displacement:** displacement is $s(t_2) - s(t_1)$. Total distance adds up the size of each leg between turnarounds.
:::

::: note Related rates
- **Steps:** draw and label, write one equation relating the variables, differentiate both sides with respect to $t$ (every changing variable gets a $\dfrac{d}{dt}$ factor), then substitute the values at the moment asked about.
- **Traps:** substituting numbers before differentiating, forgetting that a decreasing quantity has a negative rate, and differentiating a quantity that is really a constant.
:::

## Reading a derivative in context

In this section, we will learn what a derivative means in a word problem, and the one sentence that earns full credit for it.

### A tiny example first

Let's start with a tank of water. Say $W(t)$ is the number of gallons in the tank $t$ minutes after we open a valve, and for now we use $W(t) = 40 + 12t - t^2$. Figure 1 plots it. Drag the point along the curve and read the slope at each spot.

```plot
x: 0 to 10
y: 0 to 85
f(x) = 40 + 12x - x^2 "W(t)"
drag a on f from 0 to 10 = 3
tangent f at a
readout "$W'(t)$, in gallons per minute" f'(a)
caption: Figure 1. The tank $W(t) = 40 + 12t - t^2$. The red tangent's slope is the derivative $W'(t)$, shown below the plot. At $t = 3$ the slope is 6, so the tank is gaining 6 gallons each minute. Past $t = 6$ the slope is negative and the tank is draining.
```

At $t = 3$ the readout says 6. That number is a **rate of change**, how fast the output changes for each one unit of the input. Here it says the tank is gaining 6 gallons per minute at that moment. Notice that 6 is not the amount of water. The amount at $t = 3$ is $W(3) = 67$ gallons, and $W'(3) = 6$ is the speed at which that amount is changing.

### The rule

The derivative's units come from the units of the two things it divides. The output units go on top and the input units go on the bottom. Here the output is gallons and the input is minutes, so $W'$ is in gallons per minute.

The sign tells us the direction. A positive derivative means the output is increasing at that moment, and a negative one means it is decreasing. Drag the point in figure 1 past $t = 6$ and watch the readout turn negative as the tank starts to drain.

The second derivative is the rate of the rate, so "per input unit" shows up twice. For our tank, $W''$ is in gallons per minute per minute.

Putting it together, here is the sentence to write.

::: note The sentence that gets full credit
At [the input value, with units], [the quantity] is [increasing or decreasing] at a rate of [the size of the derivative] [output units] per [input units].
:::

The size of the derivative means its absolute value. The word increasing or decreasing carries the sign, so we never write a negative rate in the sentence.

### Worked examples

Now let's use the sentence on the problem types in the packet. Try each step yourself before looking at ours.

::: steps Example 1. The number of packets Mr. Brust has finished is $p(w)$, where $w$ is in weeks. Interpret $p(10) = 1$ and $p'(39) = 4$.
1. **Look at the prime.** $p(10)$ has no prime, so it is an amount, not a rate. $p'(39)$ has a prime, so it is a rate.
2. **Part one.** The input is 10 weeks and the output is packets: after 10 weeks, Mr. Brust has finished 1 packet.
3. **Part two.** The moment is week 39, the units are packets per week, and the sign is positive.
4. **Write the sentence.** At 39 weeks, Mr. Brust is finishing packets at a rate of 4 packets per week.

The same function appears twice, once as an amount and once as a rate. The prime is the whole difference.
:::

::: steps Example 2. The rate at which Mr. Kelly buys baseball cards is $b(t)$ cards per year, where $t$ is in years. Interpret $b(3) = 150$ and $b'(4) = 10$.
1. **Read what $b$ itself measures.** The problem says $b$ is already a rate, in cards per year. So $b(3) = 150$ is a rate, with no prime needed.
2. **Part one.** In year 3, Mr. Kelly is buying cards at a rate of 150 cards per year.
3. **The derivative of a rate.** $b'$ is a rate of change of something already measured per year, so its units are cards per year per year.
4. **Part two.** In year 4, the rate at which Mr. Kelly is buying cards is increasing at a rate of 10 cards per year per year.

Note the "per year per year". Whenever the function is already a rate, its derivative picks up one more "per" in the units.
:::

::: steps Example 3. The function $t = f(S)$ gives the hours for a sample of water to evaporate, where $S$ is the sample size in milliliters. What are the units of $f''(S)$?
1. **Output over input.** $f$ is in hours and $S$ is in milliliters, so $f'$ is hours per milliliter.
2. **One more derivative.** $f''$ takes the rate of $f'$ with respect to $S$, so it divides by milliliters again.
3. **Units:** hours per milliliter per milliliter.
:::

Next, a distinction the packet tests with a multiple-choice question. The harbor depth is $D(t) = 10 + 4.9\cos\left(\dfrac{\pi}{6}t\right)$ feet, $t$ hours after 12 A.M. Which expression gives the instantaneous rate of change of the depth at 6 A.M.?

::: check Which choice is the instantaneous rate of change at 6 A.M.?
- [ ] $\dfrac{D(6) - D(0)}{6 - 0} = -1.633$
  That is an average rate of change over the whole stretch from 12 A.M. to 6 A.M., a slope between two points.
- [x] $D'(6) = 0$
- [ ] $D''(6) = 1.343$
  That is the rate of change of the rate of change, which is not a rate of the depth at all.
- [ ] $D(6) = 5.100$
  That is the depth itself, an amount in feet.

The word instantaneous points to the derivative $D'(6)$. Here $D'(t) = -4.9\cdot\dfrac{\pi}{6}\sin\left(\dfrac{\pi}{6}t\right)$, and at $t = 6$ we get $\sin(\pi) = 0$. At 6 A.M. the depth is momentarily not changing, because that is the low point of the tide.
:::

As we can see, the four choices are an average rate, a derivative, a second derivative and a value. Each answer choice is a different kind of object, and the wording of the question picks one.

### Traps

:::: compare Reading a rate as an amount
::: wrong
"After 39 weeks, he has finished 4 packets."
:::
::: right
$p'(39)$ is how fast he is finishing packets: 4 packets per week at that moment.
:::
::::

:::: compare Leaving out the moment or the units
::: wrong
"The water is going down by 3."
:::
::: right
Name when and in what units: "At 5 minutes, the water is decreasing at a rate of 3 gallons per minute."
:::
::::

:::: compare Instantaneous versus average
::: wrong
Using $\dfrac{f(b) - f(a)}{b - a}$ when the question says "at the moment" or "instantaneous".
:::
::: right
Instantaneous means the derivative at one input. The difference quotient is the average over a whole stretch.
:::
::::

### Try it

::: check $G(t)$ is a student's test grade in percent after $t$ hours of studying. What does $G'(1) = 3$ say?
- [ ] After 1 hour of studying, the grade is 3 percent.
  That treats a rate as an amount. $G(1)$ would be the grade.
- [ ] The grade rises by 3 percent in the first hour.
  Close, but that describes a change over a stretch of time. The derivative is the rate at one instant.
- [x] At 1 hour of studying, the grade is increasing at a rate of 3 percent per hour.

The input is 1 hour, the output is percent, and the sign is positive, so increasing at 3 percent per hour.
:::

::: check $A(d)$ is the number of acres burned $d$ days after a fire starts. What are the units of $A''(d)$?
- [ ] Acres per day
  That is $A'$.
- [ ] Days per acre
  That flips the fraction.
- [x] Acres per day per day
- [ ] Acres

Each derivative adds one "per day". $A$ is acres, $A'$ is acres per day, and $A''$ is acres per day per day.
:::

Now that we can read one rate in a sentence, we will use the same reading on the most common rate there is, velocity.

## Straight-line motion

In this section, we will build position, velocity and acceleration from one function, then learn to read direction and speed from signs.

### A tiny example first

Our running example, from the class notes, is a particle moving on a line with position $s(t) = t^3 - 6t^2 + 9t$ meters, $t$ seconds after it starts. Figure 2 plots its position. Drag the point and read the readouts.

```plot
x: 0 to 5
y: -2 to 22
f(x) = x^3 - 6x^2 + 9x "s(t)"
drag a on f from 0 to 5 = 2
tangent f at a
readout "velocity $v = s'(t)$, in m/s" f'(a)
readout "acceleration $a = s''(t)$, in m/s²" f''(a)
caption: Figure 2. Position $s(t) = t^3 - 6t^2 + 9t$. The slope of the tangent is the velocity. At $t = 2$, the velocity is $-3$, so the particle is moving backward.
```

At $t = 2$ the readout says velocity $-3$. The particle's position is shrinking at that moment, so it is moving back toward where it started. Drag to $t = 1$ and the tangent goes flat. The velocity there is 0, and the particle is turning around.

### The rule

Three functions describe the motion, and each is the derivative of the one before it.

```mermaid
flowchart LR
  S["s(t)<br/>position"] -->|"derivative"| V["v(t) = s'(t)<br/>velocity"]
  V -->|"derivative"| A["a(t) = v'(t) = s''(t)<br/>acceleration"]
  V -->|"absolute value"| SP["speed = |v(t)|"]
%% caption: Figure 3. The motion chain. Each arrow is one derivative, except speed, which is the size of the velocity.
```

Velocity has a sign and speed does not. A positive velocity means the particle is moving in the positive direction (right or up). A negative velocity means it is moving in the negative direction (left or down). Speed is $|v|$, so it only says how fast.

Two questions come up in every motion problem, and signs answer both of them.

- **Which way is it going?** Look at the sign of $v$.
- **Is it speeding up or slowing down?** Compare the signs of $v$ and $a$. The same sign means speeding up. Opposite signs mean slowing down.

The second rule makes sense in a picture. If $v$ is negative and $a$ is negative, the velocity is getting more negative, which puts it farther from zero, so the particle is going faster. If $v$ is negative and $a$ is positive, the velocity is climbing toward zero, so the particle is easing off.

### Procedure

1. **Differentiate** to get $v(t)$, and again to get $a(t)$.
2. **Find the zeros** of $v$ and of $a$ by factoring. These are the only places a sign can change.
3. **Draw a sign line** for each of $v$ and $a$, testing one value in each interval.
4. **Read direction** from the sign line of $v$, and **speeding up or slowing down** from comparing the two lines.
5. **Answer in the form asked.** Use intervals of time, and say the units.

### Worked examples

Now let's run the whole procedure on our running example, then on a second problem from the homework.

::: steps Example 1. For $s(t) = t^3 - 6t^2 + 9t$, $t \ge 0$, find the velocity and acceleration, when the particle moves forward or backward, and when it speeds up or slows down.
1. **Velocity and acceleration.** $v(t) = s'(t) = 3t^2 - 12t + 9$ and $a(t) = v'(t) = 6t - 12$.
2. **Zeros of $v$.** Factor: $v(t) = 3(t^2 - 4t + 3) = 3(t - 1)(t - 3)$. So $v = 0$ at $t = 1$ and $t = 3$.
3. **Zero of $a$.** $6t - 12 = 0$ at $t = 2$.
4. **Sign line for $v$.** Test $t = 0.5$: $v = 3.75$ (positive). Test $t = 2$: $v = -3$ (negative). Test $t = 4$: $v = 9$ (positive). So $v$ is $+$ on $[0, 1)$, $-$ on $(1, 3)$ and $+$ on $(3, \infty)$.
5. **Direction.** Forward when $v > 0$: $[0, 1) \cup (3, \infty)$. Backward when $v < 0$: $(1, 3)$.
6. **Sign line for $a$.** $a < 0$ for $t < 2$ and $a > 0$ for $t > 2$.
7. **Compare the signs.** On $[0, 1)$: $v+$, $a-$, slowing. On $(1, 2)$: $v-$, $a-$, speeding up. On $(2, 3)$: $v-$, $a+$, slowing. On $(3, \infty)$: $v+$, $a+$, speeding up.

So the particle **speeds up** on $(1, 2) \cup (3, \infty)$ and **slows down** on $[0, 1) \cup (2, 3)$.
:::

Figure 4 shows the same story on the graph of $v$. Where the curve is moving away from the horizontal axis, the particle is speeding up.

```plot
x: 0 to 5
y: -4 to 10
f(x) = 3x^2 - 12x + 9 "v(t)"
point (1, 0) "v = 0" [outer]
point (3, 0) "v = 0" [outer]
point (2, -3) "lowest point (2, −3)" [inner]
caption: Figure 4. The velocity $v(t) = 3t^2 - 12t + 9$. It crosses the axis at $t = 1$ and $t = 3$, so those are the turnaround times. Between them, the curve is below the axis (backward). The curve moves away from the axis on $(1, 2)$ and past $t = 3$ (speeding up), and toward it on $[0, 1)$ and $(2, 3)$ (slowing down).
```

Next, the other thing every motion problem asks: how far did it go? Displacement and total distance are different, and the turnaround times decide which is which.

::: steps Example 2. For the same $s(t)$, find the displacement and the total distance traveled from $t = 0$ to $t = 5$.
1. **Position at the key times.** $s(0) = 0$, $s(1) = 4$, $s(3) = 0$, $s(5) = 20$. The times 1 and 3 are the turnarounds, and 0 and 5 are the ends.
2. **Displacement** is end minus start: $s(5) - s(0) = 20 - 0 = 20$ meters.
3. **Split at each turnaround.** The legs are $[0, 1]$, $[1, 3]$ and $[3, 5]$.
4. **Size of each leg.** $|s(1) - s(0)| = 4$, $|s(3) - s(1)| = |0 - 4| = 4$ and $|s(5) - s(3)| = 20$.
5. **Add the sizes.** Total distance $= 4 + 4 + 20 = 28$ meters.

Displacement (20) and total distance (28) differ because the particle spent part of the trip going backward. Without a turnaround, the two would match.
:::

::: steps Example 3. Bugs Bunny jumps off a plank. His height is $s(t) = -16t^2 + 16t + 320$ feet at $t$ seconds. Find his displacement from $t = 1$ to $t = 2$, when he hits the ground, his velocity and speed at impact, and his acceleration.
1. **Displacement.** $s(1) = 320$ and $s(2) = 288$, so $s(2) - s(1) = -32$ feet.
2. **Ground.** Hitting the ground means $s(t) = 0$. Factor: $-16(t^2 - t - 20) = -16(t - 5)(t + 4) = 0$. The positive root is $t = 5$ seconds.
3. **Velocity function.** $v(t) = s'(t) = -32t + 16$, so $v(5) = -32(5) + 16 = -144$ feet per second.
4. **Speed at impact.** Speed is the size of the velocity, $|-144| = 144$ feet per second.
5. **Acceleration.** $a(t) = v'(t) = -32$ feet per second per second, a constant (that is gravity).

Note that velocity (negative: heading down) and speed (positive) answer different questions about the same instant.
:::

Now an example where we only have a graph. We will use our own velocity graph here, because a graph problem is the same procedure with lines to read instead of formulas to differentiate.

::: steps Example 4. The graph of a particle's velocity is shown in figure 5. When does it turn around, when is it moving at constant speed, and when is it speeding up?
```plot
x: 0 to 7.5
y: -3 to 3
segment (0, 2) to (1, -2)
segment (1, -2) to (3, -2)
segment (3, -2) to (5, 2)
segment (5, 2) to (7, 0)
point (0.5, 0) "t = 0.5" [outer]
point (4, 0) "t = 4" [outer]
caption: Figure 5. A velocity graph made of straight pieces. The slope of each piece is the acceleration: $-4$ on $[0, 1]$, 0 on $[1, 3]$, 2 on $[3, 5]$ and $-1$ on $[5, 7]$.
```
1. **Turnarounds.** The particle turns around where $v$ crosses the axis. The first piece goes from 2 to $-2$ with slope $-4$, so it crosses at $t = 0.5$. The third piece goes from $-2$ to 2 with slope 2, so it crosses at $t = 4$.
2. **Constant speed.** Constant speed means $v$ is not changing, so the slope (the acceleration) is 0. That is the flat piece on $[1, 3]$, where $v = -2$.
3. **Signs of $v$.** Positive on $[0, 0.5)$ and $(4, 7)$, negative on $(0.5, 4)$.
4. **Signs of $a$ (slopes).** Negative on $(0, 1)$, zero on $(1, 3)$, positive on $(3, 5)$, negative on $(5, 7)$.
5. **Speeding up needs the same signs.** On $(0.5, 1)$ both are negative. On $(4, 5)$ both are positive. So it speeds up on $(0.5, 1) \cup (4, 5)$.
6. **Slowing down needs opposite signs.** On $[0, 0.5)$ and $(5, 7)$ it is $v+$, $a-$. On $(3, 4)$ it is $v-$, $a+$.

The graph never needed a formula. The axis crossings gave direction, and the slopes gave acceleration.
:::

### Traps

:::: compare Negative velocity means slowing down
::: wrong
"The velocity is $-3$, so the particle is slowing down."
:::
::: right
A negative velocity only says the particle is moving backward. Check $a$ too. If $v = -3$ and $a = -2$, the signs match and the particle is speeding up.
:::
::::

:::: compare Speed and velocity
::: wrong
"At impact the speed is $-144$ feet per second."
:::
::: right
Speed is $|v|$, so it can never be negative. The velocity is $-144$ and the speed is 144.
:::
::::

:::: compare Turnaround at every zero of velocity
::: wrong
Calling every zero of $v$ a turnaround. For $v = t^2$, the velocity is 0 at $t = 0$, but it is positive on both sides.
:::
::: right
A turnaround needs $v$ to change sign. Check a value on each side of the zero.
:::
::::

:::: compare Displacement and total distance
::: wrong
Using $s(5) - s(0)$ as the distance when the particle turned around in the middle.
:::
::: right
Total distance is the sum of $|s(\text{end of leg}) - s(\text{start of leg})|$ over every leg between turnarounds.
:::
::::

### Try it

::: check A particle has velocity $v = -4$ and acceleration $a = -3$ at one instant. What is it doing?
- [ ] Moving forward and speeding up
  The negative velocity means it is moving backward.
- [ ] Moving backward and slowing down
  Same signs means speeding up, not slowing down.
- [x] Moving backward and speeding up
- [ ] Moving forward and slowing down
  The negative velocity means it is moving backward.

$v$ is negative, so backward. $v$ and $a$ have the same sign, so speeding up.
:::

::: check For $s(t) = t^2 - 4t$, when does the particle change direction?
- [ ] $t = 4$
  That is where $s = 0$ again, not where $v$ changes sign.
- [x] $t = 2$
- [ ] $t = 0$
  The velocity there is $v(0) = -4$, which is just a number, not a sign change.
- [ ] It never does.
  $v = 2t - 4$ is negative before $t = 2$ and positive after.

$v(t) = 2t - 4$ is 0 at $t = 2$, and it changes from negative to positive there.
:::

We now have everything we need for particle motion. Next, we'll apply the same reading to quantities that are not a moving particle at all.

## Rates of change outside of motion

In this section, we will see that the motion ideas work for any changing quantity: tanks, populations, temperatures, anything with a formula or a graph.

### A tiny example first

Let's take a tank that is draining, with $Q(t) = 100(20 - t)^2$ gallons, $t$ minutes after a valve opens. The packet has a draining tank of this shape; we use new numbers here.

::: steps Example 5. Find $Q'(5)$ and interpret it. Then find the average rate of change from $t = 0$ to $t = 5$, and say whether the tank is draining faster or slower as time goes on.
1. **Derivative.** $Q'(t) = -200(20 - t)$, using the chain rule. At $t = 5$: $Q'(5) = -200(15) = -3000$.
2. **Interpret.** At 5 minutes, the amount of water in the tank is decreasing at a rate of 3000 gallons per minute.
3. **Average rate.** $Q(0) = 40000$ and $Q(5) = 22500$, so $\dfrac{22500 - 40000}{5 - 0} = -3500$. Over the first 5 minutes, the amount of water decreased by an average of 3500 gallons per minute.
4. **Faster or slower?** $Q''(t) = 200$, which is positive. The rate $Q'$ is negative and climbing toward 0, so the draining is slowing down.

The instantaneous rate (3000) is smaller in size than the average rate (3500). That fits step 4: the tank drained faster early on, so the average over the first 5 minutes is larger.
:::

Note how step 4 matches the motion rule. A negative rate with a positive second derivative is the analog of $v < 0$ and $a > 0$, which is slowing down. For any quantity, compare the sign of the rate with the sign of its own rate of change.

| $Q'$ | $Q''$ | What is happening |
|---|---|---|
| $+$ | $+$ | Increasing, and faster and faster |
| $+$ | $-$ | Increasing, but more and more slowly |
| $-$ | $-$ | Decreasing, and faster and faster |
| $-$ | $+$ | Decreasing, but more and more slowly |

### Traps

:::: compare Writing a negative rate in the sentence
::: wrong
"The amount is decreasing at a rate of $-3000$ gallons per minute."
:::
::: right
The word decreasing already carries the sign: "decreasing at a rate of 3000 gallons per minute."
:::
::::

:::: compare Reading the average as the instantaneous rate
::: wrong
"The tank drains at 3500 gallons per minute at $t = 5$."
:::
::: right
3500 is the average over $[0, 5]$. The rate at $t = 5$ is $Q'(5) = -3000$.
:::
::::

### Try it

::: check $T(m)$ is the temperature of coffee in degrees Fahrenheit, $m$ minutes after it is poured. If $T'(10) = -2.5$ and $T''(10) = 0.2$, what is happening at 10 minutes?
- [ ] The coffee is warming up.
  $T'$ is negative, so the temperature is decreasing.
- [ ] The coffee is cooling faster and faster.
  That needs $T''$ to be negative too. Here the signs differ.
- [x] The coffee is cooling, but more and more slowly.
- [ ] The coffee is 2.5 degrees.
  That reads a rate as an amount.

$T' < 0$ means cooling. $T'' > 0$ means the rate is climbing toward 0, so the cooling is slowing.
:::

Now that we can read any rate, we will learn to find one when it is hidden behind a formula that ties two changing things together.

## Related rates

In this section, we will learn a four-step method for problems where several quantities change with time and a formula connects them.

### A tiny example first

Let's start with a ripple on a pond. It is a circle whose radius $r$ grows with time, and its area is $A = \pi r^2$. Because $r$ changes, $A$ changes, and the two rates are tied together. Figure 6 lets us change $r$ and watch.

```plot
x: -12 to 12
y: -12 to 12
aspect: equal
slider r from 1 to 10 = 5 step 0.5 "radius $r$, in cm"
implicit x^2 + y^2 = r^2 "ripple"
readout "$dA/dt$ in cm²/s, with $dr/dt = 2$ cm/s" 2*pi*r*2
caption: Figure 6. A ripple of radius $r$. If the radius grows at 2 cm per second, the area grows at $\frac{dA}{dt} = 2\pi r \cdot 2$. The bigger the ripple, the faster its area grows, even though the radius grows at the same pace.
```

At $r = 5$, the readout says about 62.8, which is $20\pi$ square centimeters per second. Move the slider to $r = 10$ and it doubles. The radius grows at the same rate in both cases, but a bigger circle gains area faster, because there is more edge to grow.

Next, let's see where $2\pi r\cdot 2$ came from. We took the derivative of $A = \pi r^2$ with respect to time $t$, and since $r$ itself changes with $t$, the chain rule hands us an extra factor of $\dfrac{dr}{dt}$.

$$\frac{dA}{dt} = 2\pi r\cdot\frac{dr}{dt}$$

That extra $\dfrac{dr}{dt}$ is the heart of every related rates problem. It is the same factor that appeared in implicit differentiation, with time as the input.

### The method

```mermaid
flowchart LR
  A["Draw and label<br/>every quantity"] --> B["Write one equation<br/>that links them"]
  B --> C["Differentiate both sides<br/>with respect to t"]
  C --> D["Substitute the values<br/>at the moment asked"]
  D --> E["Solve and answer<br/>with units and sign"]
%% caption: Figure 7. The related rates method. The order matters: we differentiate before we substitute numbers.
```

1. **Draw and label.** Name each quantity with a letter. Mark which ones change with time and which are fixed, like the length of a ladder.
2. **Write one equation** that connects the changing quantities and holds at every moment, not just the one in the problem.
3. **Differentiate with respect to $t$.** Every changing quantity picks up a rate factor, like $\dfrac{dr}{dt}$. Constants vanish.
4. **Substitute** the numbers for that moment, then **solve** for the rate we want, and write the answer with units. A quantity that is decreasing gets a negative rate.

### Worked examples

Let's apply the method to the two most common shapes: a right triangle (the ladder) and a volume (the cone). The numbers are new, and the method follows the standard textbook examples.[^khan]

::: steps Example 6. A 13-foot ladder leans against a wall. The base slides away from the wall at 2 feet per second. How fast is the top sliding down when the base is 5 feet from the wall?
1. **Draw and label.** Let $x$ be the distance from the wall to the base, and $h$ the height of the top. The ladder's length, 13, is a constant. We know $\dfrac{dx}{dt} = 2$, and we want $\dfrac{dh}{dt}$.
2. **Equation.** The ladder, wall and ground make a right triangle: $x^2 + h^2 = 13^2 = 169$.
3. **Differentiate with respect to $t$.** $2x\dfrac{dx}{dt} + 2h\dfrac{dh}{dt} = 0$. The 169 is constant, so its derivative is 0.
4. **Find the missing value.** When $x = 5$, $h^2 = 169 - 25 = 144$, so $h = 12$. We needed this because the equation has an $h$ in it.
5. **Substitute and solve.** $2(5)(2) + 2(12)\dfrac{dh}{dt} = 0$, so $20 + 24\dfrac{dh}{dt} = 0$ and $\dfrac{dh}{dt} = -\dfrac{20}{24} = -\dfrac{5}{6}$.

The answer is $-\dfrac{5}{6}$ feet per second. The negative sign matches the picture: $h$ is shrinking, so the top slides down at $\dfrac{5}{6}$ feet per second.
:::

::: steps Example 7. Water pours into a cone-shaped tank at 10 cubic centimeters per second. The tank's radius is always half the water's depth, so $r = \dfrac{h}{2}$. How fast is the depth rising when $h = 4$ cm?
1. **Draw and label.** $V$ is the water's volume, $h$ its depth, $r$ its radius. We know $\dfrac{dV}{dt} = 10$, and we want $\dfrac{dh}{dt}$ when $h = 4$.
2. **Equation.** The volume of a cone is $V = \dfrac{1}{3}\pi r^2 h$. It has three variables, so use $r = \dfrac{h}{2}$ to write it with only $h$: $V = \dfrac{1}{3}\pi\left(\dfrac{h}{2}\right)^2 h = \dfrac{\pi}{12}h^3$.
3. **Differentiate with respect to $t$.** $\dfrac{dV}{dt} = \dfrac{\pi}{12}\cdot 3h^2\cdot\dfrac{dh}{dt} = \dfrac{\pi}{4}h^2\dfrac{dh}{dt}$.
4. **Substitute.** $10 = \dfrac{\pi}{4}(4)^2\dfrac{dh}{dt} = 4\pi\dfrac{dh}{dt}$.
5. **Solve.** $\dfrac{dh}{dt} = \dfrac{10}{4\pi} = \dfrac{5}{2\pi} \approx 0.80$.

The depth is rising at about 0.80 centimeters per second. Note that we replaced $r$ with $\dfrac{h}{2}$ before differentiating. That step is allowed, because the relationship holds at every moment, and it is why we ended up with just one changing variable besides $V$.
:::

::: steps Example 8. A rectangle's length is increasing at 3 cm per second and its width is decreasing at 1 cm per second. How fast is its area changing when the length is 10 cm and the width is 4 cm?
1. **Equation.** $A = \ell w$.
2. **Differentiate.** Both $\ell$ and $w$ change, so the product rule applies: $\dfrac{dA}{dt} = \dfrac{d\ell}{dt}\,w + \ell\,\dfrac{dw}{dt}$.
3. **Substitute.** $\dfrac{d\ell}{dt} = 3$, $w = 4$, $\ell = 10$, and $\dfrac{dw}{dt} = -1$ (decreasing, so negative): $\dfrac{dA}{dt} = 3(4) + 10(-1) = 12 - 10 = 2$.

The area is increasing at 2 square centimeters per second. The growing length adds 12 and the shrinking width takes away 10.
:::

### Traps

:::: compare Substituting before differentiating
::: wrong
For the ladder, plugging in $x = 5$ and $h = 12$ first to get $25 + 144 = 169$, then differentiating a constant to get $0 = 0$.
:::
::: right
Differentiate the general equation $x^2 + h^2 = 169$ first. Substitute the numbers for the moment only after that.
:::
::::

:::: compare Losing the sign of a decreasing quantity
::: wrong
Using $\dfrac{dw}{dt} = 1$ for a width that is decreasing at 1 cm per second.
:::
::: right
Decreasing means negative: $\dfrac{dw}{dt} = -1$.
:::
::::

:::: compare Treating a fixed length as a variable
::: wrong
Writing $2x\dfrac{dx}{dt} + 2h\dfrac{dh}{dt} = 2\cdot 13\cdot\dfrac{d(13)}{dt}$ for the ladder.
:::
::: right
The ladder's length does not change, so the right side is the derivative of a constant, 0.
:::
::::

### Try it

::: check A balloon is a sphere with $V = \dfrac{4}{3}\pi r^3$. Its radius grows at 0.5 cm per second. What is $\dfrac{dV}{dt}$ when $r = 6$?
- [ ] $144\pi$
  Check the factor of $\dfrac{dr}{dt}$. You used $4\pi r^2$ but dropped the 0.5.
- [x] $72\pi$
- [ ] $288\pi$
  That multiplies by 2 instead of 0.5.
- [ ] $\dfrac{4}{3}\pi(216)$
  That is the volume at $r = 6$, an amount, not a rate.

$\dfrac{dV}{dt} = 4\pi r^2\dfrac{dr}{dt} = 4\pi(36)(0.5) = 72\pi$ cubic centimeters per second.
:::

## Quick summary

::: takeaways
- **Reading a derivative:** write the moment, say increasing or decreasing from the sign, give the size, and use output units per input unit. A prime means a rate, and no prime means an amount.
- **Second derivative units** add one more "per input unit". If the function is already a rate, its derivative is a rate per input unit again.
- **Instantaneous vs average:** the derivative at one input is instantaneous. The difference quotient over a stretch is the average.
- **Motion:** $v = s'$, $a = v'$, speed $= |v|$. The sign of $v$ gives direction, and a sign change is a turnaround.
- **Speeding up** means $v$ and $a$ have the same sign. **Slowing down** means opposite signs.
- **Distance:** displacement is end minus start. Total distance adds up the size of each leg between turnarounds.
- **Any rate** follows the same sign table: compare the sign of the rate with the sign of its own derivative.
- **Related rates:** draw, write one equation, differentiate with respect to $t$ before substituting, then plug in the moment's values, and keep the signs of decreasing quantities.
:::

::: tips Exam tips
- Write the sentence template for every interpretation problem. Missing units or the moment is the most common lost point.
- On motion problems, build both sign lines before answering anything. Most parts of the problem read straight off them.
- Write intervals the way the problem asks, and check the endpoints. A particle that is stopped at an endpoint is neither speeding up nor slowing down there.
- For related rates, write the equation and the line "$\dfrac{dx}{dt} = $ ..." for each rate before any substituting. It shows the grader the method.
:::

## Practice test

These match the problem types in the class packet: interpretation, motion, non-particle rates and related rates. Try each one, then open the steps.

**1.** (Multiple choice) $C(t)$ is the number of customers in a store $t$ hours after it opens. What does $C'(3) = -12$ mean?

- **A.** At 3 hours, there are 12 fewer customers than at opening.
- **B.** At 3 hours, the number of customers is decreasing at a rate of 12 customers per hour.
- **C.** At 3 hours, there are $-12$ customers.
- **D.** The number of customers decreases by 12 in the third hour.

::: details Steps
1. **A prime means a rate.** $C'(3)$ is how fast the customer count is changing at the 3 hour mark.
2. **Negative means decreasing**, and the units are customers per hour.
3. **Answer: B.** Choice A and D describe an amount changed over a stretch of time, and C reads the rate as an amount.
:::

**2.** (Multiple choice) $P(t) = 50 + 8\sin\left(\dfrac{t}{2}\right)$ is a population in thousands after $t$ years. Which expression gives the instantaneous rate of change of the population at $t = 2$?

- **A.** $\dfrac{P(2) - P(0)}{2 - 0} \approx 3.366$
- **B.** $P(2) \approx 56.73$
- **C.** $P'(2) \approx 2.161$
- **D.** $P''(2) \approx -1.683$

::: details Steps
1. **Instantaneous means derivative.** $P'(t) = 4\cos\left(\dfrac{t}{2}\right)$, so $P'(2) = 4\cos(1) \approx 2.161$.
2. **Answer: C.** Choice A is an average rate, B is a value, and D is a second derivative.
3. **Units:** thousands of people per year.
:::

**3.** A particle moves on a line with $s(t) = 2t^3 - 15t^2 + 24t + 3$ meters, $t \ge 0$ seconds.

a. Find $v(t)$ and $a(t)$.
b. When is the particle moving forward? Backward?
c. When is it speeding up? Slowing down?
d. Find the displacement and total distance for $0 \le t \le 6$.

::: details Steps for parts a and b
1. **Differentiate.** $v(t) = 6t^2 - 30t + 24$ and $a(t) = 12t - 30$.
2. **Factor.** $v(t) = 6(t^2 - 5t + 4) = 6(t - 1)(t - 4)$, so $v = 0$ at $t = 1$ and $t = 4$.
3. **Sign line.** $v > 0$ on $[0, 1)$ and $(4, \infty)$. $v < 0$ on $(1, 4)$.
4. **Answer.** Forward on $[0, 1) \cup (4, \infty)$. Backward on $(1, 4)$.
:::

::: details Steps for part c
1. **Sign of $a$.** $a = 0$ at $t = 2.5$. So $a < 0$ for $t < 2.5$ and $a > 0$ for $t > 2.5$.
2. **Same signs, speeding up.** On $(1, 2.5)$ both are negative. On $(4, \infty)$ both are positive.
3. **Opposite signs, slowing down.** On $[0, 1)$ it is $v+$, $a-$. On $(2.5, 4)$ it is $v-$, $a+$.
4. **Answer.** Speeding up on $(1, 2.5) \cup (4, \infty)$. Slowing down on $[0, 1) \cup (2.5, 4)$.
:::

::: details Steps for part d
1. **Positions.** $s(0) = 3$, $s(1) = 14$, $s(4) = -13$, $s(6) = 39$. The turnarounds are 1 and 4.
2. **Displacement.** $s(6) - s(0) = 39 - 3 = 36$ meters.
3. **Legs.** $|14 - 3| = 11$, $|-13 - 14| = 27$, $|39 - (-13)| = 52$.
4. **Total distance.** $11 + 27 + 52 = 90$ meters.
:::

**4.** (Multiple choice) A particle has velocity $v(t) = t^2 - 6t + 8$ for $t \ge 0$. On which intervals is it speeding up?

- **A.** $(0, 2) \cup (3, 4)$
- **B.** $(2, 3) \cup (4, \infty)$
- **C.** $[0, 2) \cup (4, \infty)$
- **D.** $(3, 4)$

::: details Steps
1. **Acceleration.** $a(t) = 2t - 6$, which is 0 at $t = 3$. So $a < 0$ for $t < 3$ and $a > 0$ for $t > 3$.
2. **Velocity.** $v = (t - 2)(t - 4)$, so $v > 0$ on $[0, 2) \cup (4, \infty)$ and $v < 0$ on $(2, 4)$.
3. **Same signs.** On $(2, 3)$, $v < 0$ and $a < 0$. On $(4, \infty)$, $v > 0$ and $a > 0$.
4. **Answer: B.** Choice C is where the velocity is positive, which says nothing about speeding up by itself.
:::

**5.** A ball is thrown up from a cliff. Its height is $s(t) = -16t^2 + 48t + 160$ feet, $t$ seconds after the throw.

a. Find its velocity at $t = 1$.
b. When does it reach its highest point, and how high is that?
c. When does it hit the ground, and what is its speed then?

::: details Steps
1. **Velocity function.** $v(t) = -32t + 48$. At $t = 1$, $v(1) = 16$ feet per second, moving up.
2. **Highest point.** The ball turns around where $v = 0$: $-32t + 48 = 0$, so $t = 1.5$ seconds. Then $s(1.5) = -36 + 72 + 160 = 196$ feet.
3. **Ground.** $s(t) = -16(t^2 - 3t - 10) = -16(t - 5)(t + 2) = 0$, so $t = 5$ seconds.
4. **Speed at impact.** $v(5) = -160 + 48 = -112$, so the speed is 112 feet per second.
:::

**6.** A tank holds $Q(t) = 100(20 - t)^2$ gallons, $t$ minutes after a valve opens. Find $Q'(5)$ and interpret it. Is the draining speeding up or slowing down?

::: details Steps
1. **Derivative.** $Q'(t) = -200(20 - t)$, so $Q'(5) = -3000$.
2. **Interpret.** At 5 minutes, the amount of water in the tank is decreasing at a rate of 3000 gallons per minute.
3. **Second derivative.** $Q''(t) = 200 > 0$, while $Q' < 0$. Opposite signs, so the draining is slowing down.
:::

**7.** A balloon is a sphere with $V = \dfrac{4}{3}\pi r^3$. Air is added at 36 cubic centimeters per second. How fast is the radius growing when $r = 3$ cm?

::: details Steps
1. **Equation.** $V = \dfrac{4}{3}\pi r^3$. We know $\dfrac{dV}{dt} = 36$, and want $\dfrac{dr}{dt}$.
2. **Differentiate.** $\dfrac{dV}{dt} = 4\pi r^2\dfrac{dr}{dt}$.
3. **Substitute.** $36 = 4\pi(9)\dfrac{dr}{dt} = 36\pi\dfrac{dr}{dt}$.
4. **Solve.** $\dfrac{dr}{dt} = \dfrac{1}{\pi} \approx 0.32$ centimeters per second.
:::

**8.** A 10-foot ladder leans against a wall. The top slides down at 1.5 feet per second. How fast is the base moving away from the wall when the top is 8 feet high?

::: details Steps
1. **Equation.** $x^2 + h^2 = 100$. We know $\dfrac{dh}{dt} = -1.5$ (the top is going down), and want $\dfrac{dx}{dt}$.
2. **Differentiate.** $2x\dfrac{dx}{dt} + 2h\dfrac{dh}{dt} = 0$.
3. **Missing value.** When $h = 8$, $x^2 = 100 - 64 = 36$, so $x = 6$.
4. **Substitute.** $2(6)\dfrac{dx}{dt} + 2(8)(-1.5) = 0$, so $12\dfrac{dx}{dt} = 24$.
5. **Solve.** $\dfrac{dx}{dt} = 2$ feet per second. The base is moving away from the wall.
:::

## Sources

- Class packet for Unit 4, from the posted lessons: 4.1 *Interpreting the Derivative in Context* (pages 2 and 3 and the practice and multiple-choice pages), 4.2 *Straight-Line Motion* (pages 4 and 5), the 4.2 *Additional Practice* pages, and the 4.2 *Day 2 homework* pages. The packet's examples used on this page are the Brust and Kelly interpretation problems, the harbor depth and evaporation multiple choice, the cubic $s(t) = t^3 - 6t^2 + 9t$ and the Bugs Bunny plank problem. All other problems on this page are new.
- Packet pages 10 to 14 (non-particle motion applications and the start of related rates) were not available when this page was written, so the related rates examples are standard textbook-style problems with new numbers rather than the class's own.
- The test date and topic list come from the posted Schoology lessons through December 6. Local linearization and L'Hospital's rule have not been confirmed as test topics.
- [[calc-unit-3-test|Calc Unit 3 Test]], this wiki's page for the previous unit, covers the chain rule and implicit differentiation that related rates builds on.

[^khan]: Khan Academy, *AP Calculus AB* related rates lessons: [Related rates intro](https://www.youtube.com/watch?v=kQF9pOqmS0U) (a growing circle), [Related rates: Falling ladder](https://www.youtube.com/watch?v=kBVDSu7v8os) and [Related rates: water pouring into a cone](https://www.youtube.com/watch?v=Xe6YlrCgkIo).
