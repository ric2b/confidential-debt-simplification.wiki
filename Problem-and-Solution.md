## Introduction

Ever get caught in a debt triangle? You know: Bob owes you 20€ for dinner last night, but he’s waiting for Alice to pay him for back for pizza last weekend, and she is waiting for you to pay her back for those movie tickets… Sounds familiar?

In the end, it is possible that nobody owes anyone anything or that only one transaction will settle everything. Figuring this out its a gigantic pain the neck - it takes effort and time, and worst of all: involves math (shivers). Shiver no more, because this is a thing of the past. With Group Bank you will never have to think about this problem anymore.

Group Bank allows you to create a group with a bunch of your friends and to keep record of the debts incurred between each other. Furthermore, it simplifies the process of paying out the debts. Instead of indicating for you to pay each individual debt, it groups all debts within a group and computes the most efficient way (in number of transactions) for everybody to settle their debts.

## Usage Scenario

Everything is easier to understand with a simple example.

It is Saturday night, you, Bob and Alice, are studying (playing video games) at your house. Dinner time is approaching and all of you start to get a little hungry and decide to order a pizza. Once the pizza arrives you go get the door and the delivery man says: it will be 24€ please. To be a good host you decide to pay the bill yourself, but since your nobody's mom, the 24€ will be split between you and your friends. You think "No problem, i'll just divide 24€ by 3. How much is that again? Oh 8€ each". You rush to tell your friends that each one owes you 8€ for the pizza. But then, Alice says "But you still owe me 9€ for the concert tickets last week", next Bob says "Yes Alice, but you still owe me 7€ from last night". At this point nobody knows what is the score... who is winning here? But then, you remember that's what Group Bank is for. You open up the app and issue an You Owe Me (UOMe) with the amount of 24€ to be split between you, Alice, and Bob. To help you recognize later where did this debt came from, you include a small description "Pizza on study (play) night". Both Bob and Alice receive a notification (of course they all also use Group Bank, they are cool ) and confirm it. Bob and Alice follow your lead and do exactly the same thing for their respective loans. Done! At this point, all three of you know that, it turns out, nobody owes anybody anything. Easy right?

## What are groups?

As we said before, Group Bank does not look at individual debts, instead it considers all debts and computes the most efficient way (in number of transactions) for _everybody_ to settle their debts. The question now is: who is everybody? all man kind? It wouldn't make much sense having to pay 10€ to some user living in Antarctica to settle my debts when I live in the worm an cozy continent of Europe. That's why we came up with groups. Groups restrict the simplification process to a smaller portion of users. You can think of a group as a group of friends which you usually loan or borrow money.

## Goals and Requirements

We found a problem that we believe to be very common, and our goal is to provide a solution that is simple to use, private, and secure. Every time the three words: simplicity, privacy, and security; appear in the requirements of a problem, solving that problem is immediately a big challenge. We have taken on that challenge and we believe to have came up with solution that has a very good balance between easy of use and security.

Your information, regardless of whatever it is, is your information and you should have full control of what information you share and with who you share it. We strongly believe that a user should never be forced to trade is privacy for convenience. We designed and engineered Group Bank with this principal in mind, therefore, user privacy and security are a big deal for us.

The three pillars of information security are confidentiality, integrity, and availability. Every security requirement you try to meet ultimately boils down to one of these three pillars, and every threat you try to address ultimately threatens one of them. In our cases each of these pillars can be translated to more specific and directed requirements.

Confidentiality: 
- A debt incurred between two users and all of its information (including the users involved) is only available to those users;
- The Group Bank service may have access to the information
- the service provider should not be able to identify the people involved in the UOMes, in other words, the UOMes should be private
	
Integrity:
- the service provider should not be able to change or forge UOMe records
- the users should not be able to create fake UOMe records

Availability:
- the history of the UOMes should be kept forever
- any user should be able to access its history at any time


