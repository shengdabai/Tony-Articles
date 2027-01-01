# AI Wrote the Tests and They All Passed. Try Breaking One Thing.

> Issue date: 2026-12-30 · [中文](../zh/2026-12-30-AI%20%E5%86%99%E7%9A%84%E6%B5%8B%E8%AF%95%E5%85%A8%E8%BF%87%E4%BA%86%EF%BC%8C%E6%95%85%E6%84%8F%E6%94%B9%E9%94%99%E4%B8%80%E6%AC%A1%E8%AF%95%E8%AF%95.md) | [English](../en/2026-12-30-can-your-tests-catch-a-mistake.md)

---

The order is one yuan short. Does it ship free?

Imagine you've helped a friend set up a little shop. The policy is free shipping on purchases of 100 yuan or more. Your friend finds two orders, one for 99 and one for 101. You put them through the program AI wrote. The first gets a shipping charge. The second ships free. Both are right. Two green check marks light up, and you figure you're done.

Hang on. Which two numbers did you just use?

Ninety-nine and 101. You left out the one most likely to start an argument right there at the counter. Exactly 100.

The shopkeeper said 100 and up. The customer read the same thing. The program could take that to mean strictly more than 100 and still get 99 and 101 exactly right. Those check marks told the truth. They answered the two questions you asked. It's when you use them to say the job is done that they start saying more than they know.

I've been learning a way to check the tests themselves. It seemed a little backwards at first. After all that work getting something right, why would you go and break it on purpose?

## Be the Customer Who Reads Every Word

The shopkeeper says shipping is free from 100 yuan. You ask about exactly 100. Yes, that ships free too. At this point you can leave the editor closed. On a piece of paper, write down three orders for 99, 100, and 101. Next to 99, write “charge.” Next to 100 and 101, write “free.”

What could be simpler? Anyone who's bought something can do it. The part worth noticing is that you wrote down the answers before seeing what the program said. If the program charges that 100-yuan customer later, you know where to make the correction.

You can also do things the other way around. Run the program first, then fill in the test with the three answers it gave you. The table looks professional. Every row has an order amount, and you can pinpoint a failure on the third row. If the order was miscalculated to begin with, though, you may have reserved a spot for an old mistake.

Try having a friend decide what's supposed to happen while you implement it. If you disagree, look up the actual shop policy. Where it's silent, ask whoever gets to make the decision. How should you handle a 99-yuan purchase with a two-yuan coupon, or one with two yuan in tax? If nobody has clarified these rules, leave them open. Even excellent testing software can't decide what the customer owes the shop.

Programmers have tools that let them put inputs and expected results in a table. The official pytest guide shows how to run the same check for each pair. A piece of paper works just as well for deciding which orders should come with a shipping charge. A tool can repeat the work as many times as you like. Somebody still has to stand behind the answers in the table. [pytest's guide to parametrizing tests](https://docs.pytest.org/en/stable/how-to/parametrize.html)

## Ask the Test a Question It Might Get Wrong

Now open the program. Start by running the current version against the three orders on your paper. Then make a temporary copy and change exactly one thing. Make free shipping start above 100 instead of at 100. Run the same tests and leave everything else alone. A useful test should fail at exactly 100. The other two should still pass. Set the temporary copy aside and run the original, correct version again.

That's the easiest example of mutation testing I've come across. Stryker puts it plainly in its official guide. The tool introduces one small change at a time, rerunning the tests after each one. When at least one test fails, the tests caught that change. When they all pass, the change has survived. Now you can go and find out how it got through. [Stryker's explanation of mutation testing](https://stryker-mutator.io/docs/)

Look at what you just did. One program works out the shipping charge, and another checks the charge. Now you've given the checker a test of its own.

Think of buying a thermometer. The display lights up. Would you say it measures temperature on that evidence alone? Give it a chance to show something other than room temperature and you can at least see whether it's stuck on a single number. The shop bill works the same way. Give the test a fake bill that charges shipping when it should be free, and see what the test actually looks at.

If both the original and the broken copy pass, hold off on asking AI for fifty more tests. Find the cheapest question that separates the two versions. In this shop, that's the customer who adds just enough to reach 100. The whole test can start with one number. Someone has to read and maintain every new test you add. If you can't explain the mistake a test should catch, give yourself a moment to think.

## A Failing Test Can Complain About the Wrong Thing

There's another trap. You break the rule, run the test, and the screen goes red. Exactly what you wanted?

It depends what it's complaining about. Maybe the test file was missing, the network didn't connect, or the temporary copy never started. Fix the rehearsal setup and run it again. A missing file tells the 100-yuan customer nothing. You want to see the specific failure. Shipping should have been free and a charge appeared.

Take it a little further. Suppose a small program only ever uses whole yuan. “At least 100” and “greater than 99” behave exactly the same. Swap one expression for the other and of course the tests stay green. You can search all night for a valid whole-yuan order that makes them differ. There isn't one. Once you allow fractional amounts, 99.95 separates the two. PIT's official documentation discusses equivalent mutations. Some edits leave the result unchanged, so someone observing the behavior from the outside can't tell them apart. [PIT's explanation of equivalent mutations](https://pitest.org/quickstart/basic_concepts/)

That's given me a practical way to read a score. When I see a test report, I want to know where the customer with the 100-yuan order went before I count up the cases. Someone might point to a high score and say the system is in good shape. Hold on to two pieces of information, the customer who will actually pay and the changes the report really lists. The score can stay high even if nobody tried the change that would have charged that customer extra.

Sometimes the test is working from yesterday's rules. Say the shop decided today to give paying members free shipping from 98 yuan. Now the untouched program itself uses the old policy. Comparing it with a version you deliberately broke will make the picture more confusing. Go back to the person who gets to make the decision. Write the new rule as a sentence you can check. Then you know which side to look at when something fails.

## Follow the Order Past the Calculator

When I work on local projects, I've made myself a specific rule. Write down what a user should be able to see, think of one way the system might get it wrong, then check it through the actual place a user starts. I've put those three steps into my own testing workflow. They help me remember something I used to skim over. Even after the calculation comes out right, I need to ask how the user gets to it.

In the shop, the shipping calculator could take exactly 100 and return the right answer. The checkout page might send it the wrong amount, the 99 from before the customer added the last item. You can test the calculator with every amount you like and see a wall of green. Let someone click through a demo checkout and the extra charge will still show up.

I'd check once from the checkout screen the customer can actually reach. Take a fake order for 99, add a one-yuan item, and look at both the cart and the final amount due. If the page updates the display but stores the old amount, the next step is to check the shipping charge on the demo order. Once you've seen that recorded value too, you can answer the question you started with. Did a customer who got to exactly 100 pay for shipping?

The desktop browser may work so smoothly you forget to look at the checkout button on a phone. If you find that a phone still shows the old shipping charge after you add an item, write down the exact steps. A note that says “mobile has an issue” will still make sense two weeks from now, but nobody will know where to click.

The same applies when you ask AI. Start with a concrete question about the flow. Ask it to begin at checkout, find one place where the screen and the final order could disagree, then name the input, what the customer clicks, and what to look at. Check the expected result against the shop's rules. AI can brainstorm two or three other ways things might break. Someone still needs to point out which would leave the customer paying extra at the counter.

Here's another blunt method I like. Ask a teammate to cover up the right answers for the three fake orders. They show me how to reach checkout and say nothing about whether the program got through. I write down which fields I want to check and what they should say, then we uncover the answers. It helps me remember that errors in the total and the shipping charge can cancel each other out. Stare at the total alone and you could miss extra items that appeared in the bill. I'd feel better checking the fields that actually matter, one at a time.

I can also write down the bug so a friend can use it. Skip the phrase “boundary defect.” Tell them a person who gets their order up to 100 can still be charged shipping. Then ask them to try the order. If they can't even tell how you got to 100, the finding is going to be hard to pass on. If they say “Good catch, but what happens if a discount takes off one yuan?” you've learned one more thing. Sometimes the best question comes from the person who has to explain the bill to a customer.

## When Is It Worth Doing?

A big company has a different set of costs. Google researchers described how they ran mutation testing during code review. One choice was to change only the code touched by a review. They also capped how many changes a review would report and filtered out those that were likely to be irrelevant to developers. They were managing the scale of the system and the load on reviewers. I read that and realized I didn't need to set up a wall on which to pin every mistake my little shop could ever make. [Google's paper on practical mutation testing](https://research.google/pubs/practical-mutation-testing-at-scale-a-view-from-google/)

When would I give it a few minutes? A customer might pay the wrong amount. A file might get overwritten. The same place might be given to two people. Describe the situation to the person sitting next to you and they'll usually tell you which mistake would send them back to your desk. Take that one mistake and rehearse it with a temporary copy and dummy data. One rehearsal with a clear question can teach you something even about a very small tool.

A friend might ask me to make a lunch menu people will glance at once. Does the cabbage go on line two or line three? If the menu reads well either way, I might leave it alone. If the order makes someone think a dish is in stock, the difference has a consequence. Whether to test that depends on how the person plans to use the menu today. Chase the score and you can end up with more ways to break the menu than dishes on it.

Someone else might say they changed their page and tried it once themselves. For a small tool, that instinct makes sense. I'd add one condition to the trial. Pick a case you tend to skip. If you always demonstrate with the same old template, you can make ten changes and follow the same path every time. Let someone who's never seen the tool change a number and watch where they stop. That is more likely to teach me what to check next time than rehearsing my usual template ten more times.

## Give Yourself a Question Without Writing Code

Take a sheet you use every week. Say you use one for weekly library loans, and a formula flags books that are due. Decide whether a book counts as due on the date itself or only after it. Create three fake rows for the same day, the day before, and the day after. Write the three results you expect beside them. Leave the spreadsheet's answers covered for now.

Then make a copy. Quietly move the deadline once in the copy. Look again at the same three fake loans. Which results changed? Would any of the changes make you return a book late? If nothing stood out, go back and see which cells you actually checked. Maybe you only noticed whether another column of numbers appeared on your phone. That tells you little about which book needs to go back.

I've found that exercise helps with a familiar illusion in learning. After a tutorial, it's easy to follow the author through a formula, get the same answer, and feel like you've learned it. Move the date by one day tomorrow and the whole method suddenly gets hard to explain. When that happens, hold off on blaming your memory. You've found a question worth following all the way down. That's a good thing.

To save time, you can ask AI for a similar exercise. Have it give you only the situation and the inputs, with the answer further down. Make up your own mind before you turn to it. If it puts three cases into two buckets, ask why. When you find a mistake you might actually make, add it to your checklist. The next time it shows up under another name, you'll recognize it.

When a row of green check marks lights up again, I want to ask one question first.

Did you try the order for exactly 100?
