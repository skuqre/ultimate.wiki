## Introduction
<table align="right"><tr><td>
<b>Table of Contents</b>
<ul>
<li><a href="#introduction">Introduction</a></li>
<li><a href="#choice-jumping">Choice Jumping</a></li>
<li><a href="#entry-jumping">Entry Jumping</a></li>
</ul>
</td></tr></table>

In the game, the whole dialogue system is linear. That means, in a simple dialogue, it just goes from start to end.

But what if you want to have branching choices, like Advise sessions where the answer from a choice has a purpose?

<br>

## Choice Jumping

Choice Jumping refers to the jumping from a Choice selection to a different entry. This allows you to create different outcomes from picking different choices.

<table>
<tr>
<td>Let's assume you have a Scenario set up like an Advise session.</td>
<td><img alt="image" src="https://github.com/user-attachments/assets/88b158fd-a55d-4b15-ad4d-f011610c9a77" /></td>
</tr>
<tr>
<td>There are two groups of outcomes that can be inferred from this set up, which is highlighted in the image with blue and red.</td>
<td><img alt="image" src="https://github.com/user-attachments/assets/216b8d3c-89f8-4849-b673-272002fee9b9" /></td>
</tr>
<tr>
<td>
We want to make the Choices in the entry highlighted in green to jump to the right outcomes.
<br>
<img alt="image" src="https://github.com/user-attachments/assets/2cda21cf-01be-4ffc-8422-69e102451535" />
<br>
Click the Eyedropper button (highlighted in green in the image above) then click an entry in the Dialogue Panel to change the entry the Choice is going to jump to.<br>
"Right Answer Start" is of index 1 and "Wrong Answer Start" is of index 4.

</td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/bdf27a4b-a291-4ba1-94f4-766973cb43b1" />
</td>
</tr>
<table>

While that is all set and done, if you try to present the Scenario at this state, you will notice that the "Wrong Answer" group will overflow if you select the "Right Answer" Choice. To fix that, we need to make the "Right Answer End" and "Wrong Answer End" entries jump to the "Finish" entry! This is where Entry Jumping comes in.

## Entry Jumping

Entry Jumping refers to simple jumping from entry to entry. It genuinely just means "once I progress from this entry, let's skip to this entry". It's commonly used when finishing a path from a Choice Jump.

Continuing from the set up before, we can easily set it up so that the answers can end properly.

<table>
<tr>
<td>
First, select the "Right Answer End" entry and then scroll down the Edit Panel to get to the "Jump" field.
<br>
Similar to the Choice Eyedropper button, click the Eyedropper button and click on the "Finish" entry.
<br>
<img alt="image" src="https://github.com/user-attachments/assets/10d80910-0276-414f-9953-4da1777ba0d5" />
<br>
Once that is set up, the "Right Answer End" entry will jump to the "Finish" entry once it is progressed.
<br><br>
The updated Scenario flow has been highlighted in the image.
</br>
</td>
<td>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/ab5b2236-2435-4abd-8ee6-bd91df10df8d" />
</td>
</tr>
<tr>
<td>
For good measure and habit, select the "Wrong Answer End" entry and do the same thing you did with the "Right Answer End" entry; make the entry jump to the "Finish" Entry.
</td>
<td>
<img alt="image" src="https://github.com/user-attachments/assets/7c7a8085-3a58-4fb1-ad55-18b6c126c53b" />
</td>
</tr>
</table>