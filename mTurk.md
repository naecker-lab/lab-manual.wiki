# What is Mechanical Turk?

[Amazon Mechanical Turk](https://www.mturk.com/) (mTurk) is an online labor platform of English-speaking workers. Employers posts small tasks (called "Human Intelligence Tasks" or HITs) with an associated wage rate. These tasks can include experiments (either explicitly or not) and surveys. Running an experiment on mTurk can be much cheaper and faster than running in the lab or field. 

# Best Practices

Running an experiment on mTurk does come with a cost, however: It is harder to ensure your respondents are paying attention and taking the task seriously than in a lab experiment.  So, here are some best practices for getting high-quality responses from mTurk. There are three prongs to these defenses: (1) how you set up your survey, (2) how you post it to mTurk, and (3) what you can do after the data is collected.

## Experimental Design

First, when designing your survey/experiment, you should have "attention checks" that are easy to pass if you are a human paying attention, but hard to pass if you are a bot or inattentive human. Some checks are designed to detect if respondents read the instructions carefully.  For example, after the instructions are given, you can ask if their pay will be determined randomly or how many rounds they will do.

You can also have attention checks within the main body of the survey to make sure they are paying attention to particular items/tasks.  For example, I am designing a survey now which will ask for Turkers' opinions about people getting loans on a microfinance site. For each profile image they see, they have to answer an objective question about it, eg the name of the country the lessee is in.

Another method you can use (in Qualtrics at least) is to have the button to the next screen not show up right away. This forces the respondent to wait on that page for a while, and hopefully increases the chance they put some effort into their response on that page.

![](https://pbs.twimg.com/media/DlEuZ3uU0AAaQCH.jpg:large)

## Posting to mTurk

When posting your experiment to mTurk, make sure you use "Master Workers".  When [setting up a new HIT](https://requester.mturk.com), look for "Worker requirements" at the bottom of the first page.

![](https://pbs.twimg.com/media/DlEudWNV4AA15Rb.jpg:large)

Do note that Masters command typically a higher fee and are obviously a thinner market, so this can make your study slower and more expensive. The additional costs are worth it IMO, however.

You can also add other requirements (eg income or education levels), though this costs a bit extra.

![](https://pbs.twimg.com/media/DlEukU0U4AAzHpM.jpg:large)

Another [common method](https://blog.mturk.com/tutorial-best-practices-for-managing-workers-in-follow-up-surveys-or-longitudinal-studies-4d0732a7319b) is to run a short, broad survey to collect basic demographics and preferences, and then invite only a subset of the Turkers who fill out that survey to come back for more detailed experiments.

See also this [guide for academic researchers](http://wiki.wearedynamo.org/index.php/Guidelines_for_Academic_Requesters) written by Turkers.

## Data Analysis

Finally, what can you do once the data has already been collected? Obviously you want to discard responses that didn't get a sufficient number of the attention check questions right, or had to submit those questions multiple times.

We also screen out responses that were given too quickly. Eg, if respondents had to read a long paragraph and answer a dozen questions about it, and they submitted that page in 10 seconds, this is probably not a useful response.

Here is a paper on [best practices in detecting low-quality responses](https://psyarxiv.com/n3wbc/) in the psych literature. Most of these translate to other social sciences as well.



