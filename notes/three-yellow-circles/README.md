# How many circles must be considered together?

In [an April 2011 post](https://isomorphismes.tumblr.com/post/4870732212/artistic-composition-as-graph-theory) the writer looks at Holger Lippmann’s circles and thinks a few exchanges could ruin the painting. Then he imagines putting yellow in the corner of another painting. Other parts of it would look different. By the end of the post he’s already throwing the low-order terms out of the regression.

Keep the first two observations separate. I might like the painting just as much after the patch in the corner has made the sky look green. I might like it better on Tuesday. It would be a shame to pay for an experiment on liking if what interested me was the sky.

Take the question about exchanging circles. **Could I give you evidence against every explanation by pairs without ever telling you how much I like anything?**

[Six comparisons](pairs.html) is a small original exercise. Download the HTML and open it locally. Try it before reading the next section if you want to see what you choose before you know what would be interesting to choose. The pictures are invented for the experiment.

## Moving one yellow disc

There are six places on the paper. Put yellow discs at two of the first four places. Put a third yellow disc at place 5. The other discs are blue. Compare this with the picture in which you exchange the discs at 5 and 6. The exchange is the same every time. Only the company varies.

Here are four **invented decisions**. Read 12 as “yellow at 1 and 2.”

| Yellow stays at | Keep the third yellow at |
| --- | --- |
| 12 | 6 |
| 34 | 6 |
| 14 | 5 |
| 23 | 5 |

Suppose a picture earns something for each place and for each pair of places. Each pair may have its very own table for blue with blue, blue with yellow, yellow with blue, and yellow with yellow. Allow distant places to matter as much as neighbors. Allow all fifteen tables to be different. Assume the tables stay fixed across comparisons and the higher total is always strictly preferred.

Do the exchange. The pair 1 and 2, however powerfully it contributes to either picture, contributes exactly the same to both. The only surviving terms involve 5 or 6. Those two places together change in the same way every time. Each of places 1 through 4 contributes a difference according to its own color.

Start by counting the contribution it would make in blue. Then count the extra difference if it is yellow. Call the four extras *a, b, c, d*. Put everything constant into *k*. Thus the advantage of 6 with 12 for company would have to be *k + a + b*.

Add the advantages in the first two rows. The result must be positive. Add them in the last two rows. It must be negative. In both sums the arithmetic gives

> 2k + a + b + c + d.

**No assignment of numbers to the pictures that respects these four preferences can work by summing contributions of places and pairs.** The judge never supplied a number. Giving the analyst freedom to choose the units, spacing, or any strictly increasing transformation of the proposed totals won’t help.

Are the choices themselves consistent? Absolutely. All eight pictures are different. Put the four winning pictures above all four losing ones. There isn’t even a chain of two comparisons. The contradiction belongs to the proposed explanation.

## Was it just luck to find those four rows?

Sort the six contexts into three ways of using each place once.

| First pair | Other pair |
| --- | --- |
| 12 | 34 |
| 13 | 24 |
| 14 | 23 |

Look for a row where both answers are 6 and another where both are 5. That is the entire test. With an incomplete record, a missing answer means no restriction. An observed judgment of equality would require a different treatment.

Here’s why the converse works. If a row has only one answer, fill the blank with its opposite. If both are missing, give the two opposite answers. This introduces no new unanimous row. Unless the contradiction was already there, all unanimous rows now favor the same side.

Write down an advantage for each of the six contexts. Make the sum across **every** row the same.

- If the unanimous rows favor 6, give them +1 and +1. Give the split rows +3 and −1, in the right order.
- If the unanimous rows favor 5, reverse the signs, keeping the positive sign with whichever context chose 6.
- If every row splits, use +1 and −1.

Call the results *g₁₂*, *g₁₃* and so on. They are sums of individual weights. Take *a = (g₁₂ + g₁₃ − g₂₃)/2*, then *b = g₁₂ − a*, *c = g₁₃ − a*, *d = g₁₄ − a*. The common row sums give the other two equations immediately. To build an actual model, award the corresponding weight whenever one of 1 through 4 and place 6 are both yellow. All other contributions may be zero.

So a record which passes can be produced by pairs. It might also arise in a thousand other ways. Nothing here tests a move from 2 to 3.

As a check, there are 64 complete strict records. To fail, the three rows must include both kinds of unanimity. There are six ways for all three rows to be unanimous but disagree. There are twelve ways when one row splits. That leaves **46 compatible records and 18 incompatible ones**. A record of three choices can therefore already make a prediction. After 12 and 34 choose 6 and 14 chooses 5, the pair model is committed to 6 for 23 if the next choice is strict. One can write that prediction down before showing the next picture.

## The name came afterward

Join two numbers by an edge if their company makes 6 win. The forbidden pattern is an alternating four-cycle. The graphs that survive are **threshold graphs**. The equivalence and the count appear together in [Diaconis, Holmes and Janson, *Threshold Graph Limits and Random Threshold Graphs*, §1.1, especially (1.1), (1.5) and Example 1.1](https://www.internetmathematicsjournal.com/article/1471.pdf#page=2).

With any number of possible companions, still choosing two, the same test works for a complete set of strict answers. Here is a short proof. If two vertices have incomparable lists of neighbors after excluding each other, choose one witness each way. Those four vertices give the forbidden pattern. Otherwise take a vertex of largest degree. Call it A. If A misses B, could B have a neighbor C? Compare C’s list with A’s, ignoring A and C themselves. Only C has B. So C’s list would have to include all of A’s and have at least one extra name. This contradicts the choice of A. Hence B is isolated. Delete an isolated vertex or a vertex joined to all the others. Repeat. In reverse order, assign each restored vertex a weight larger in magnitude than any already assigned, positive for joining everybody and negative for joining nobody. Each edge is now exactly a pair with positive sum. The converse follows by adding the four weights as above.

The result about incomplete answers above is for four companions. Do not extrapolate the filling trick.

## A different experiment with all twenty pictures

If there really is a repeatable numerical response in common units to each picture, one can ask a stronger question. Three of six places are yellow. That gives twenty pictures. Do contributions up to pairs describe the **whole table**?

For *i, j* among the first five places, let *Dᵢⱼ* be the response to yellow at *6, i, j* minus the response to the picture with every color reversed. There are ten such differences. Here are five checks.

| Sum | Must equal |
| --- | --- |
| D₂₄ + D₁₃ | D₁₄ + D₂₃ |
| D₂₅ + D₁₃ | D₁₅ + D₂₃ |
| D₃₄ + D₁₂ | D₁₄ + D₂₃ |
| D₃₅ + D₁₂ | D₁₅ + D₂₃ |
| D₄₅ + D₁₂ | D₁₄ + D₂₅ |

They are necessary and sufficient.

Write 1 for yellow and 0 for blue. A table for two places is a constant plus a multiple of either indicator and of their product. On reversing colors, the product at *i, j* changes by a linear expression, since

> xᵢ xⱼ − (1 − xᵢ)(1 − xⱼ) = xᵢ + xⱼ − 1.

Thus the ten differences have the form *pᵢ + pⱼ*. The constant can be split equally between the two terms. This proves necessity.

For sufficiency, solve for the first three weights from 12, 13, 23 just as before. Get the other two from 14 and 15. The five checks verify the remaining entries, using the already checked 25 in the last line. Put weight *pᵢ/2* on each of the first five yellow places and put the sum of those five weights on yellow at 6. This linear response has precisely the required differences.

Subtract it. What remains has the same value on a picture and its color reverse. Pick any triple of places. Count the same-color pairs within it. If all three agree there are three. Otherwise there is exactly one. Subtract one and divide by two. We now have a function built from pairs which singles out exactly that triple and its reverse, since there are only three discs of each color. Add ten such functions with the desired remaining values as coefficients. That finishes the construction.

Every term on three specified yellow places can single out an individual picture. So if the five checks fail, order three is both necessary and sufficient **on this set of pictures**, even if some account of the eye would involve all six places. The number of yellow discs is fixed. We cannot use a move that breaks this rule to argue that the eye must notice a particular power or product. For the wider question of representations on a fixed-weight slice, see [Filmus and Mossel](https://yuvalfilmus.cs.technion.ac.il/Papers/2slice.pdf). The elementary test above needs no choice of a canonical extension off the slice.

## Back to the painting

One spot could affect the contribution of every other spot through pair terms alone. For example, reward matching colors at every pair, using different weights for different pairs. Changing one spot reverses each of its five matches or mismatches. That answers the inference in the 2011 post.

One further difficulty came from taking the post seriously. In preparing the fourth picture I may have taught the observer to look for something. The comparison I should repeat might be **the first**. If the answer changes I would like both answers kept, together with what the person saw in between. An effect of succession is quite compatible with perfectly ordinary pair terms used by a person whose way of looking changed.

The [2016 draft](https://github.com/walnut-burgundy/statistics/blob/95d40bd0a4ebf7eaa847c06d986214571e43be37/README.md#L244-L316) suggests asking a friend to find out what a result means. Here the friend has an excellent opening question. “When you said something changed in the picture, did you mean that you liked it less?”

*The judgments and diagrams are invented. The historical post supplies the question. The two finite arguments concern exact records. They provide no observations about Lippmann, his audience or the reliability of anyone’s choices.*
