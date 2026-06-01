---
title: "PR Tsar"
date: 2025-12-06T19:00:16Z
draft: true
---

I think that we have all had an experience with a pr tsar.
Picture it, if you will.
You make some innocuous change to some bit of code.
You have one or two fellow coworkers review it, the ci checks pass,
maybe you even wrote unit tests as well. Yet once you go to merge your work
something strange happens, your pr is blocked. The pr tsar has discovered your changes.
You look to see if there is any criticism to address, and are met with the following.

> Please pull `countUsers` out of `Utils.hs` into it's own file `Users/Utils.hs`

A perhaps valid point, but isn't this a matter of taste? You continue reading the review left by the tsar.

> This pattern is un-readable, please refactor to be \<insert-tsar-code-here\>

Hmm, it appears the tsar has deemed a pattern you are using invalid.
Does the rest of the team agree though?
Remember, you did have other team members review.
In fact the tsar doesn't even really maintain the part of the codebase
this pr effects.

Now you are on the back foot. Maybe you have a pressing deadline or some sort of
requirement to hit. Maybe your pr is just one of many and you are
having issues iterating due to the over zealousness of your friendly neighborhood
github stasi.

## When I was the tsar

I am going to explain why I think this phenomena exists by discussing what caused me to nitpick.
I had just quit my job at a fortune 100 company to become a senior engineer for a much much smaller startup.
During my interviews I had, somehow, managed to convince my new overlords I knew something about programming.
When they gave me my offer they had specifically asked if I was comfortable mentoring some of their more junior engineers.
Now at this point I had been working just long enough that I did have some opinions, but I had never really need to collaborate much.
Generally I was siloed on various parts of an application, tasked to hack away at various deliverables.
Some part of me knew that I wasn't really in the position to be handing out advice, or enforcing best practices team wide.
I knew I was still green, but I figured it was worth a shot.

Once I started I was a nit picker. Day One I was already making menial requests from my coworkers.
I would block pr's with comments such as "This is ambiguous", "flatten this logic", or "rename this here".
My new position made me feel obligated to have an opinion on every pr. Additionally I had very strong personal
stylistic preferences that I felt I needed the codebase to conform to. It hurt me to see code that didn't fit my
exact mental model. Almost every time I saw someone else's code it made me cringe. I felt that I could do it so
much better.

It may be obvious now, but my nit-picking was clearly caused by three things
1. I had very little experience with working in existing codebases, and was not good at collaboration.
2. I was a victim of the dunning kruger effect. ( It's very hard to tell when you are in a local maxima )
3. I was insecure and felt obligated to show my proficiency/impact _through_ code reviews.

I firmly believe that some combination of these three factors cause people to become a code tsar. You are either
too cocky, anti social, or insecure. If you are lucky enough, like I was, you are all three!

## Overcoming the three tsar qualities

Overcoming each of these contributing factors was not as easy as one would hope. Each takes time and honesty with not
only yourself but your team as well.

#### Bad collaboration skills

I think this is the main driver of tsar-ism. As engineers we usually put all our points into raw programming skill.
We forget that being able to have hard conversations and navigating work relationships is a skill we must develop.

The main fact about code reviews is that they simply aren't the place to enforce stylistic concerns. That's a bit
like trying to have NBA players run shooting drills mid game. The stakes are high and that kind of development is
supposed to happen off court.

If you have well defined style conventions for a codebase you own they should be enforced via a formatter/linter.
Unfortunately, if your stylistic preferences are so nebulous that they cannot be enforced by a linter then they
are too nebulous to block your teammates with. For example, if you are frequently blocking pr's because coworkers
have unused code you should heavily consider enforcing that via linter.

What about more in depth architecture concerns? Yes, sometimes it is appropriate to address architecture issues in pr's.
Although, if you are doing this frequently you should ask yourself why you are catching these issues so late. Additionally, do you have the relevant context?
Generally if the first time you are seeing the design of a feature is in a pr, you probably are not really involved in that portion of the product. It's most likely
that you do not have the requisite context to properly critique their approach. You are most likely missing something. If you want to weigh in on
design the best time is always before the work is done. You will be able to make the most impact, without annoying your coworkers, by being involved in the design phase.
If you consistently feel that you know better, and that your coworkers are getting things wrong, you should make an effort to work with
them during development. Blocking them the moment they are done creates an environment of "guess and see" that feels more like a game
of Simon says, rather than a collaborative work environment.

Finally the easiest way to improve your pr review skills is to just not block others. Trust that your coworkers want to work _with_ you.
When you nitpick, clarify that you are aware you are nitpicking. It is completely acceptable to leave as many comments as you want.
Just don't come in like a wrecking ball and lock down progress on a feature due to your opinion on variable naming!

Comments like

> Nit: I think pulling this out into it's own module would make this cleaner. What do you think?

Are usually uncontroversial. More likely than not, your coworker's want to know what you think. They just want to be able to continue working as well.

#### Escaping Dunning Kruger

It's hard to admit that you are not really that smart. It's okay. You really aren't. In fact your coworkers might know something you don't. Some of the
coolest tools I use daily were introduced to me by interns or junior engineers. My day to day workflow has been improved from discussions with programmers ranging from
unemployed college student to principal engineer. If you firmly believe that the majority of your coworkers are rabble that you can learn nothing from,
then you ought to just get a different job. When you are on a solid team, you will have something to learn from each of your coworkers.

The easiest way to break the "know it all" habit is asking "why?" even when you _think_ you already know. The best way to mentor younger engineers is constant
dialogue about why things are done the way they are. When the youngest engineer on your team is making choices you don't understand ( or like ) simply ask them why.

Sometimes things aren't wrong, just different. This is doubly true when writing code in certain languages. Functional programming makes this especially hard.
Most functional languages promote solving problems via DSL's. These micro languages are tailor fit to your conception of the
problem at hand. This makes consensus on _how_ to actually solve any given problem kind of difficult.

A large part of mentoring is about guidance and teaching. Your job isn't to make every engineer on your team _more_ like you. Your job is to teach them _why_ you do what you do.
This enables them to adopt the good parts of your practice without additional baggage. Teaching _why_ leaves the door open to your mentee's developing their own style and taste.
Mentee's who adopt parts of your style rather than being 1:1 copies of you are better in the long run. You don't know everything, juniors who take the best of each of their mentors
are free to put the pieces together in a way that makes the entire team stronger.


#### Navigating Insecurity

You are not obligated to have an opinion. Believe it or not, tactical silence makes you look smarter. Like I discussed in the previous section, letting other people in your team take
the reigns is healthy. Even if you are a CTO or principal engineer, a large part of your job is letting more junior engineers make mistakes and attempt to design things themselves.
The real challenge is picking your battles. Knowing what high level choices actually matter, vs what is micro management is _hard_. It's okay if you err on the side of silence.
Once you start to become higher up on a team, the tricky part is allowing your team to shine.
