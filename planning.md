## Community:
I chose r/television because it is a community where people share many different kinds of comments about shows, including opinions, reactions, and short casual comments. My labels are reasoned_opinion, for comments that express an opinion and explain why; reaction, for comments that mainly express an emotional response; and simple, for comments that are short, vague, or not very useful. These classifications matter because people in TV discussions often value comments differently depending on whether they add reasoning, express a quick feeling, or contribute very little to the conversation (no opinion or reaction). A comment expressing an opinion would probably be more valuable when someone is looking for what shows to watch, versus a reaction would be useful for people looking for people who have the same take as them on a show. Comments made in this channel usually are varied and fall under these labels, making this a good community to use for this project.


## Labels:
1. reasoned_opinion: Comments under this label give a structured opinion about a show/movie and explains why with some detail/reasoning.
    Examples:
    - The fact that Sheridan casts himself in his shows as the most awesome guy who ever lived, should tell you everything you need to know about him. His shows are pure wish fulfillment for him specifically, which is kind of alarming when you think about the world he wishes he lived in.
    - Mr. Robot has one of my favourite endings. The clues during the show are subtile, but make the rewatch very worth it.

2. reaction: Comments under this label are mostly emotional responses, like happiness, disappointment, or surprise, or strong opinions without reasoning.
    Examples:
    - After those cliffhangers??? S M H
    - The Shield is GOATed

3. simple: Comments under this label are very short, vague, or not useful comments; they are not full of emotion or reasoning or just facts. Very vague or weak opinions also fall under this label.
    Examples:
    - It's conservative fan fiction. I don't watch anything related to this stream of shows.
    - They have recently released the entire series, including the 4 part winter,summer,etc on BluRay. You should also look for the single season of "Bunheads". It is on Prime Video & Hulu at the moment.

## Hard edge cases:
Edge cases are posts between two labels, for example: 
- I've seen nothing but criticism about the show, it's exhausting. It's not good, I still watch it because I somewhat enjoy it. If you have nothing but criticism for the show, why watch it?
This is an edge case. While this seems like just a reaction, it does provide a justified reason as to not watch a show, so it would fall under reasoned_opinion.
- For those who haven't seen it, S1 didn't end on any big cliffhangers. I would've enjoyed more seasons of it, but I thought the way it ended was perfectly fine.
This is also an edge case: while this comment seems lengthy and justification-like, it is mostly just someone expressing their reaction/opinion for a show (even if it is longer than most reaction comments). It doesn't include any reasoning and falls under reaction.
-  Netflix fumbled again.
This is also an edge case and falls under simple. Even though it does express somewhat of an opinion, it is not justified or strong enough to be a reaction.
- I think a look at what history looks like after Inglorious Basterds could be pretty interesting, especially in that format. It's not something I had ever thought about before but I'm with you now.
This is an edge case and falls under simple. Even though it expresses a vague opinion, it is not a strong reaction or structured opinion.
- It's not bad.... but it is definitely cringey at times. Especially when the writer inserts himself as a character. Also when the writer gets a bit ham fisted about his personal views.
Even though this is very opinionated and reaction-like, it introduces an opinion and some reasoning, making this comment a reasoned_opinion
- Binging this show is a completely different experience than watching an episode a week. It truly affects the pacing of the show and how people perceive the story to be progressing. Just a thought.
This is a reasoned_opinion because it introduces a thought and then some reasoning. It isn't emotion-heavy enough to be a reaction and isn't vague enough to be simple.





## Data collection plan:
I will collect examples from public comments on r/television. I will focus on general TV discussion, show endings, renewals, cancellations, recommendations, and opinions about popular shows. I will collect at least 200 total comments, aiming for a balanced dataset with around 60–75 examples per label.

If one label is underrepresented after 200 examples, I will collect more comments from threads that are likely to contain that type of comment. For example, recommendation threads may have more reasoned opinions, live reaction threads may have more reactions, and casual discussion threads may have more low-effort comments. I will avoid letting one label become more than 70% of the dataset because that could make the model learn to over-predict the majority label.


## Evaluation metrics: 
I will use overall accuracy to measure how often the model predicts the correct label across the whole test set. I will also use per-class precision to see how well the model handles each label individually.
I will also use a confusion matrix to understand which labels the model confuses. This is important because the hardest part of the task is not just whether the model is right or wrong, but whether it can distinguish similar categories such as reasoned_opinion vs. reaction or reaction vs. low_effort.


## Definition of success: 
A useful classifier would correctly identify the general type of TV discussion comment most of the time and would not completely fail on any one label. For this project, I would consider the model successful if it reaches around 70% overall accuracy across labels. For a real community tool, I would want stronger performance, around 85% accuracy or higher, with balanced performance across all labels, because misclassifying comments could make the tool feel unreliable.


## AI Tool Plan
## Label stress-testing
I will use an AI tool to stress-test my label definitions before labeling all 200 examples. I will give the AI my three labels, reasoned_opinion, reaction, and low_effort, along with my edge case rules. Then I will ask it to generate 5–10 example TV-related comments that sit near the boundary between two labels, such as reasoned_opinion vs. reaction or reaction vs. low_effort. If I cannot confidently classify the examples using my rules, I will revise the label definitions before continuing.

## Annotation assistance: 
I'm not going to use AI to pre-label my dataset.

## Failure analysis:
After training and evaluating my model, I will use an AI tool to help analyze the model’s wrong predictions. I will give the AI a list of misclassified examples, including the true label and actual predicted label. I will ask it to look for patterns, such as whether the model confuses emotional but detailed comments with reasoned_opinion, or whether short comments are over-classified as low_effort. I will look at these patterns, verify that this is actually the case by looking through my model's outputs, then write my evaluation. This will help me explain what the model learned compared to what I wanted it to learn.

