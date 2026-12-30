## About Runoff system of Voting ##

In a normal election, each voter chooses only one candidate.
The candidate with the most votes wins, even if they receive less than
half of all votes.

Runoff uses ranked-choice voting. Each voter ranks candidates in
order of preference:
1. First preference
2. Second preference
3. Third preference
4. And so on

A voter does not give one vote to every candidate. In each round, their
vote goes to their highest-ranked candidate who has not been
eliminated.

If nobody has a majority, the candidate (or candidates) with the fewest
votes are eliminated. The next round is then counted using the voters'
next available preferences.

The process repeats until: - one candidate has a majority, or - all
remaining candidates are tied

Example
Suppose there are five voters and three candidates: Alice, Bob, and
Charlie.

  Voter     1st preference   2nd preference   3rd preference
  Voter 1   Alice            Bob              Charlie
Voter 2   Alice            Charlie          Bob
Voter 3   Bob              Charlie          Alice
Voter 4   Bob              Alice            Charlie
Voter 5   Charlie          Bob              Alice

Round 1

  Candidate     Votes
  Alice             2
Bob               2
Charlie           1

There are five voters. A majority means more than half, so a
candidate needs at least 3 votes. Nobody has a majority.

Charlie has the fewest votes and is eliminated.

Round 2

Voter 5 ranked Charlie first and Bob second. Since Charlie is
eliminated, that voter's vote transfers to Bob.

  Candidate          Votes
  Alice                  2
Bob                    3
Charlie       Eliminated

Bob has 3 out of 5 votes, which is a majority. Bob wins.

The important idea: voters' preferences are stored once, but which
preference counts can change from round to round.

## How to run? ##

1. copy code in VS code
2. compile the file
3. give representatives names while running file with a space between each(provide argument variables)
4. enter your preference
5. get your winner 

