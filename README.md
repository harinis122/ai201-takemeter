# ai201-takemeter

## Community: r/television

## Purpose
Classify comments about TV shows into the kind of “take” they are


## Labels
1. reasoned_opinion: gives an opinion and explains why with some detail/reasoning
    Examples:
    - The fact that Sheridan casts himself in his shows as the most awesome guy who ever lived, should tell you everything you need to know about him. His shows are pure wish fulfillment for him specifically, which is kind of alarming when you think about the world he wishes he lived in.
    - Mr. Robot has one of my favourite endings. The clues during the show are subtile, but make the rewatch very worth it.
    - Edge case: I've seen nothing but criticism about the show, it's exhausting. It's not good, I still watch it because I somewhat enjoy it. If you have nothing but criticism for the show, why watch it?
        While this seems like just a reaction, it is a justified reason as to not watch a show



2. reaction: mostly emotional response, like happiness, disappointment, or surprise
    Examples:
    - After those cliffhangers??? S M H
    - The Shield is GOATed
    - Edge case: For those who haven't seen it, S1 didn't end on any big cliffhangers. I would've enjoyed more seasons of it, but I thought the way it ended was perfectly fine.
        While this seems lengthy and justification-like, it is mostly just someone expressing their reaction for a show

3. simple: very short, vague, or not useful comment, not full of emotion
    Examples:
    - It's conservative fan fiction. I don't watch anything related to this stream of shows.
    - I love the concept. But I get the feeling it's being written one episode at a time right before filming
    - Edge case: I never even heard of it until after it had been cancelled. Fantastic show and Netflix dropped the ball on promoting it. At least the books exist and are a solid read.
        Even though this is lengthy and seems like a justification, it's not really expressing any sort of opinion or reaction.




Description: I chose r/television because it is a community where people share many different kinds of comments about shows, including opinions, reactions, and short casual comments. My labels are reasoned_opinion, for comments that express an opinion and explain why; reaction, for comments that mainly express an emotional response; and simple, for comments that are short, vague, or not very useful. These distinctions matter because people in TV discussions often value comments differently depending on whether they add reasoning, express a quick feeling, or contribute very little to the conversation (no opinion or reaction). A comment expressing an opinion would probably be more valuable when someone is looking for what shows to watch, versus a reaction would be useful for people looking for people who have the same take as them on a show.


🎯 Baseline accuracy: 0.700  (evaluated on 30/30 parseable responses)

Per-class metrics (baseline):
                  precision    recall  f1-score   support

reasoned_opinion       0.67      1.00      0.80        10
        reaction       0.83      0.45      0.59        11
          simple       0.67      0.67      0.67         9

        accuracy                           0.70        30
       macro avg       0.72      0.71      0.68        30
    weighted avg       0.73      0.70      0.68        30

Baseline analysis: 
The baseline score for reasoned_opinion is great and for simple it is pretty good (close to 0.70) but it is quite low for reaction. This is definitely surprising since I included more reaction label comments in the dataset than reasoned_opinion or simple.
![alt text](image.png)