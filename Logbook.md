# AI Logbook
![API][robot-sw] ![EPI][robot-hw]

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

### Terms

Acronym | Expanded
------- | --------
API | Artificial Platonic Intelligence
EPI | Embodied Platonic Intelligence
ADI | Artificial Domain Intelligence
EDI | Embodied Domain Intelligence
A.Sapiens | Artificial (Homo) Sapiens specific ADI
E.Sapiens | Embodied (Homo) Sapiens specific EDI (android)
AV | Autonomous Vehicle ADI and EDI

## Artificial Platonic Intelligence
So what is a abstract, pure intellect? I am going to use the philosophy of
Platonic Idealism as a starting point. Something that exists in of itself,
not requiring physical construct nor human invention.
Many mathematicians are Platonic.
These ideas belong to the big **U** rather than the little **u**.

### Base Competencies
So what core areas of competencies should an API possess?
I believe a starting minimum set of nearly instinctual competencies
should include the foci listed in _Table 1_. Expect the list to be fluid.

<table>
  <tr>
    <th align=left>Focus</th>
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
    <td>Simple Algebra</td>
    <td>
      rate &times; time = distance;
      &nbsp; F<sub>s</sub> = k <i>x</i>;
      &nbsp; &mu; = (&Sigma;<sup>N</sup><sub>1</sub> n<sub>k</sub>) / N;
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
I believe meaning and understanding will emerge from higher level foci,
and perhaps require embodiment. 
However, the base processing should operate at the syntactic symbol and rules
level, not simply pattern matching over a limited time window.
That is, the base foci are generative,
and are only limited by memory and computation time,

### Reasoning Competencies
Build on top of the base competencies will be capabilities of reasoning.
With reasoning, AGI meaning will begin to emerge in the API.
At least a synthetic mimic.

RDK chinese no soul, zombie ref here.

<table>
  <tr>
    <th align=left>Focus</th>
    <th align=left>Grammar, Language, Practical</th>
  </tr>
  <tr>
    <td>Context Senitive Grammar</td>
    <td>
    G = (N, &Sigma;, P, S)<br>
    L(G) = {w &#x2208; &Sigma;<sup>*</sup>: S &#8658;<sup>*</sup> w}<br>
    UTF-U  HTTP/HTML  Bash  C  Python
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
    <td>Deduction, Induction, Eduction</td>
    <td>
    </td>
  </tr>
  <tr>
    <td>Practical Physics</td>
    <td>
    let go of an object at it falls until it hits enough of somethings<br>
    put a hot thing in a cold place and the hot thing gets colder<br>
    push a thing and it resists the push
    </td>
  </tr>
  <tr>
    <td>Practical Geometry</td>
    <td>
    a bigger thing cannot be put into a smaller thing unless it is squished<br>
    a roundish thing has no points
    </td>
  </tr>
  <tr>
    <td colspan=2 align=center><i>Table 2: API Reasoning Competencies</i></td>
  </tr>
</table>

## Embodied Platonic Intelligence
To actualize an Artificial Platonic Intelligence a physical
embodiment is required. Do not confuse this as a counterexample disproving
Idealism. A falling tree in the woods **does** make a sound regardless if
anyone is there to witness the event. The embedding 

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
    <td colspan=2 align=center><i>Table 3: EPI Base Embodiment</i></td>
  </tr>
</table>

* Internet Interface
* Vision Principles
* Audio Principles

## Artificial Domain Intelligence
* A.H

## Embodied Domain Intelligence

foci
code book
language
uncountable infinite countable infinite

API:
Artificial Platonic Intelligence
Abstract Pure Intelligence
Applied

Artificial Domain Intelligence
Ariticial H.Sapien Intelligence

### API/EPI Development Strategy

<!-- ref -->
[robot-sw]: https://github.com/roadnarrows-robotics/ai/wiki/assets/images/RobotCatSw.png
[robot-hw]: https://github.com/roadnarrows-robotics/ai/wiki/assets/images/RobotCatLegged.png
