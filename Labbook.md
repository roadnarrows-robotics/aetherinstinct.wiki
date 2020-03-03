# AI Laboratory Book
![API][robot-sw] ![EPI][robot-hw] ![Alive][robot-rnd]

Artificial General Intelligence.

My collection of concepts, ideas, design approaches, and stream of conscious
core dumps are captured here. 

My overarching approach to Artificial General Intelligence (AGI) will be to
solely use deep Artificial Neural Networks (NN).
I'll take inspiration from philosophy, evolution, and biological neural science.
And of course, I'll take advantage of the great advancements in deep learning.

# 2020.01.31
In the development of Artificial General Intelligence, I feel that
the majority of AI researchers, experts, and commentators
are actually confabulating human intelligence as being equivalent with
the concept of an abstract, pure intelligence.
A pre-Copernican set of memories imprinted in our chauvinistic DNA.
This '_equivalence_' distorts approaches to AGI, perhaps missing the 
questions of '_what is intelligence?_'.
Moreover, most implementations in AI are shallow pattern recognition systems,
as impressive as they are, with no understanding of the results
produce. Try these questions with an AI:

* Why do you think that is a cat?
* How confident are you that you have the right-of-way?
* Do you know when you are out of your league?
* Why do we drive on parkways and park on driveways?

As an alternative, I propose a disassociation of the pure intellect from
specific incarnations, whether human, raven, octopus, or robot.

With a competent pure intellect, domain specific intelligence should be 
readily learned. In fact, the ease of adding domain expertise
will be excellent metrics to validate the design and implementation of the
pure intellect.  

This will be my guiding framework for future AGI work. _Figure 1_ illustrates
that framework at the 50,000 foot view.
![AI Framework][ai-framework]
<br>_Figure 1. AI Framework_

### Terms

Acronym | Expanded
------- | --------
API | Artificial Platonic Intelligence
EPI | Embodied (Aritificial) Platonic Intelligence
ADI | Artificial Domain Intelligence
EDI | Embodied (Artificial) Domain Intelligence
A.Sapiens | Artificial (Homo) Sapiens specific ADI
E.Sapiens | Embodied (Homo) Sapiens specific EDI (android)
AV | Autonomous Vehicle EDI

## Artificial Platonic Intelligence
So what is an abstract, pure intellect? I am going to use the philosophy of
Platonic Idealism as a starting point. Something that exists in of itself,
not requiring physical construct nor human invention.
Many mathematicians are Platonic.
These ideas belong to the big **U** rather than the little **u**.

### Base Competencies
So what core areas of competencies should an API possess?
I believe a starting minimum set of nearly instinctual competencies
should include the loci listed in _Table 1_. Expect the list to be fluid.

<table>
  <tr>
    <th align=left>Loci</th>
    <th align=left>Symbols, Relations, Operations, Functions, Expressions</th>
  </tr>
  <tr>
    <td>Boolean Algebra</td>
    <td>
      0 1 F T &and; &or; &oplus; &not; &rarr; &equiv; ( ) =
      &nbsp; x,y &#x2208; {0,1}<br>
      x&and;y &nbsp; x&or;y &nbsp; &not;x<br>
      x &and; 1 = x;
      &nbsp; x &or; 0 = x;
      &nbsp; x &and; y = &not;(&not;x &or; &not;y);
      &nbsp; x &rarr; y = &not;x &or; y;
    </td>
  </tr>
  <tr>
    <td>Arithmetic</td>
    <td>
      &#x211a; + - &times; &divide; / ( ) = &nbsp; x,y,z &#x2208; &#x211a;<br>
      x+y &nbsp; x-y &nbsp; x&times;y &nbsp; x&divide;y<br>
      x + 0 = x;
      &nbsp;x * 1 = x;
      &nbsp;x * 0 = 0;
      &nbsp;x &times; (y + z) = x &times; y + x &times; z;
    </td>
  </tr>
  <tr>
    <td>Simple Function Algebra</td>
    <td>
      rate &times; time = distance;
      &nbsp; F<sub>s</sub> = k <i>x</i>;
      &nbsp; &mu; = (&Sigma;<sup>N</sup><sub>1</sub> n<sub>k</sub>) / N;<br>
      f(x) = y;
    </td>
  </tr>
  <tr>
    <td>First-order Logic</td>
    <td>
      &forall; &exist; &rarr; &harr; &and; &or; &not; ( ) [ ] <br>
      P(x) Q(x,y) P<sup>n</sup><sub>0</sub>(x)
      f<sub>1</sub>(x,y) g(x)<br>
      &forall;x P(x) &rarr; Q(x);
      &nbsp; P(Socrates) &rarr; Q(Socrates);
    </td>
  </tr>
  <tr>
    <td>Context Free Grammar</td>
    <td>
    G = (V, &Sigma;, R, S)<br>
    L(G) = {w &#x2208; &Sigma;<sup>*</sup>: S &#8658;<sup>*</sup> w}<br>
    </td>
  </tr>
  <tr>
    <td>Probability</td>
    <td>
    (&Omega;, &#x2131;, P)<br>
    P(E) = &Sigma;<sub>x&#x2208;E</sub>f(x)<br>
    P(H|E) = (P(H) &times; P(E|H)) / P(E)
    </td>
  </tr>
  <tr>
    <td colspan=2 align=center><i>Table 1: API Base Competencies</i></td>
  </tr>
</table>

Again, the competencies will be derived from NNs (biologically inspired),
not from any crafted rule-based system.

Although semantics and reasoning are the ultimate goal for an API,
I believe meaning and understanding will emerge from higher level loci,
and perhaps require embodiment. 
However, the base processing should operate at the syntactic symbol and rules
level, not simply pattern matching over a limited time window.
That is, the base loci are generative,
and are only limited by memory and computation time,

### Reasoning Competencies
Building on top of the base competencies will be capabilities of reasoning.
With reasoning, meaning will hopefully begin to emerge in the API.
At least a synthetic mimic. A p-zombie.

<table>
  <tr>
    <th align=left>Loci</th>
    <th align=left>Grammar, Language, Practical Thinking</th>
  </tr>
  <tr>
    <td>Context Senitive Grammar</td>
    <td>
    G = (N, &Sigma;, P, S)<br>
    L(G) = {w &#x2208; &Sigma;<sup>*</sup>: S &#8658;<sup>*</sup> w}<br>
    UTF-U  &npsp; HTTP/HTML  &npsp; Bash  &npsp; C  &npsp; Python
    </td>
  </tr>
  <tr>
    <td>Abstract Natural Language</td>
    <td>
    L<sub>P</sub>(C<sub>P</sub>) &rarr; I<sub>P</sub><br>
    L<sup>-1</sup><sub>Q</sub>(I<sup>*</sup><sub>P</sub>) &rarr; C<sub>Q</sub>
    </td>
  </tr>
  <tr>
    <td>Inference
    <td>
    <i>Deduction</i>: All men are mortal. Freddie K. is a man.
      Die Freddie die.<br>
    <i>Induction</i>: One if by land, two if by sea, then three if by space.<br>
    <i>Abduction</i>: You saw a flying saucer last night over Bob's farm.
    Bob's is missing. Bob was probably alien abducted.
    </td>
  </tr>
  <tr>
    <td>Practical Physics</td>
    <td>
    Let go of an object and it falls until it hits enough somethings.<br>
    Put a hot thing in a cold place and the hot thing gets colder.<br>
    Push a thing and it pushes back.
    </td>
  </tr>
  <tr>
    <td>Practical Geometry</td>
    <td>
    A bigger thing cannot be put into a smaller thing unless it is squished.<br>
    A roundish thing has no points.<br>
    Three lines can make a triangle (or get your coffee faster). 
    </td>
  </tr>
  <tr>
    <td colspan=2 align=center><i>Table 2: API Reasoning Competencies</i></td>
  </tr>
</table>

For the Abstract Natural Language loci,
and I assume also true for the Physics and Geometry loci,
an innate NN topology (structure) will evolve from design iterations.
This innate language ability is obvious in nature. Chicks learn their
song dialects from their bird parents.
Human children learn their first language with ease, regardless of what
language is spoken.

The language mapping in the table is serves as a place-holder, for now.
A natural language, whether spoken, written, or other, maps an
uncountable infinite &alefsym;<sub>1</sub> number of contexts
to a countable set of symbols &alefsym;<sub>0</sub>.
Metaphorically, natural language is a book cypher, but where the sender and 
receiver have (slightly) different books of uncountable infinite contexts.
And, of course, noise is associated with any communication channel,
so stir in some more ambiguity.

## Embodied Platonic Intelligence
To incarnate an Artificial Platonic Intelligence a physical
embodiment is required. Do not confuse this as a counterexample disproving
Idealism. A falling tree in the woods **does** make a sound regardless if
anyone is there to witness the event.

### EPI Minimum
The minimum embodiment is listed in _Table 3_.

<table>
  <tr>
    <th align=left>Hardware</th>
    <th align=left>Synopsis</th>
  </tr>
  <tr>
    <td>Computation</td>
    <td>
    CPUs GPUs TPUs ASICs
    </td>
  </tr>
  <tr>
    <td>Memory</td>
    <td>
    Volatile Non-Volitile Cloud
    </td>
  </tr>
  <tr>
    <td>Communication Channels</td>
    <td>
    IPC  network
    </td>
  </tr>
  <tr>
    <td>Console Interface</td>
    <td>
    UTF-8 terminal
    </td>
  </tr>
  <tr>
    <td>Internet Interface</td>
    <td>
    HTTP HTML
    </td>
  </tr>
  <tr>
    <td colspan=2 align=center><i>Table 3: EPI Minimum</i></td>
  </tr>
</table>

### EPI Physical World Sensing
Also I assume that there are high-level processing concepts associated with
physical phenomenon available for sensing. The principles are not specific
to any realized embodiment, but rather are determined by the physics.

<table>
  <tr>
    <th align=left>Hardware</th>
    <th align=left>Synopsis</th>
  </tr>
  <tr>
    <td>Vision Principles</td>
    <td>
    Frequncy (wave length) Intensity Phase Polarization
    </td>
  </tr>
  <tr>
    <td>Audio Detection Principles</td>
    <td>
    Frequncy (wave length) Intensity Phase
    </td>
  </tr>
  <tr>
    <td>Audio Generation Principles</td>
    <td>
    Frequncy (wave length) Intensity Phase
    </td>
  </tr>
  <tr>
    <td colspan=2 align=center><i>Table 4: EPI Sensing</i></td>
  </tr>
</table>

## Artificial Domain Intelligence
Virtual Examples:
* A.Sapiens (brain in a jar)
* Ancient greek literature
* Geology data miner 
* Rules of the road expert
* Laws and Justice (judge and jury)
* Stock market manipulation

Embodied Examples:
* E.Sapiens android
* Robotic manipulator
* Autonomous vehicle
* A colossus computer networked to all nuclear missiles.
(Forbin that would ever happen.)

### A.Sapiens
A special artificial domain intelligence is _Us_, Homo Sapiens. The wise man.
So name by, well, _Us_. Wise choice.
Figure 2 shows a possible representation.
![A.Sapiens][a.sapiens]
<br>_Figure 2. A.Sapiens Concept_

So will an A.Sapiens do no evil, only good? Be only moral, never immoral?
How would such an intelligence obey the Three Laws of Robotics?

The answer and problem, I believe, lies within ourselves.
There are no rational lines of argument
that an AI system, with sufficient intelligence and independence of thought,
will become malicious and dangerous and destructive.
We humans evolved from violent, social animals with fractured reasoning powers
and error-prone, partial reconstructed memories.
That legacy is still within us.
We form rape and murder gangs, albeit mostly highly abstracted today.
Perhaps, and humorously sad, our greatest invention is discovering that our
feces can be used as projectiles to hurl at _Them_. And _Them_ are legion.
Two ways of climbing the socioeconomic priviledged power ladder:
climb up or kick those below.
The positions on the ladder are all relative.

An AI that understands _Us_ will be a good thing.

## Development Strategy
The first area to focus my efforts on will be Boolean Algebra. I plan to 
start with a generalize graph NN. Working memomory (auto-encoders?) will
be required. Symbolic activiation patterns will need to be verified, not
simply pattern recognition. Learning will be reinforced. Most likely
through a generative adversarial network. I am skeptical of back-proprogation 
approaches to neuron weight adjustments, so while developing a Boolean AI,
I will also play with NN learning. NN specific topology should help.

If I reasonably succeed at Boolean AI, then other grammars (e.g. arithmetic)
should be easier to develop into an narrow AI. I'll concentrate on an
Arithmetic AI.

Now how to integrate the two narrowand symbolic Boolean and Arithmetic AIs?
First teach the AI generalize first-order logic, along with simple functions
Then apply specific relations and functions in logic:
&nbsp; +(x,y)  := x + y<br>
&nbsp; Eq(x,y) := x == y<br>
&nbsp; &forall; x,y Eq(+(x,y), +(y,x))

Much software infrastructure must also be developed. Terminal I/O and
simple web access. These are non-AI capabilities, at least at first.

API reasoning capabilities are next. However, visual sensing may be also
required. A mind requires a body argument.

Along the development time-line, a specific set of nascent ADIs will be
developed in parallel.
These ADIs will serve as an iterative and recursive guide to test 
and evaluate the API competencies.
If a novel reading ADI cannot competently 
give a synopsis and a Q&amp;A session of a target work of fiction,
then the base API is insufficient.
Go back to jail. Do not pass go.

### Development Sketch
And I Gantt stan em.
1. narrow Boolean AI
1. narrow Arithmetic AI
1. first-order logic
1. simple functions
1. generalized grammars
1. uncertainty 
1. reasoning

# 2020.02.21
* Run through pytorch 1.4 basic tutorials
* Run through tensorflow 2.0 basic tutorials
* Learn concepts of entropy, information, and complexity theory
* Learn basic graph theory (protractor, compass, straight edge :-)
graphing)

<!-- ref -->
[robot-sw]: https://github.com/roadnarrows-robotics/ai/wiki/assets/images/RobotCatSw.png
[robot-hw]: https://github.com/roadnarrows-robotics/ai/wiki/assets/images/RobotCatLegged.png
[robot-rnd]: https://github.com/roadnarrows-robotics/ai/wiki/assets/images/RobotCatRnD.png
[ai-framework]: https://github.com/roadnarrows-robotics/ai/wiki/assets/images/ai-framework.png
[a.sapiens]: https://github.com/roadnarrows-robotics/ai/wiki/assets/images/a-sapiens.png
