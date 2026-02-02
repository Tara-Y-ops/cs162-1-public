# Final project

## Description

The final project for CS162 comprises groups of roughly 6 students
implementing a project chosen from the suggestions given in the first assignment.
There is a matching process to ensure that most students are working
on a project they are interested in.

Within the team, students are encouraged to specialize where appropriate.
There are lots of options that may be appropriate to your particular project.
Lots of students tend to favor either frontend or backend programming, so
it might make sense to try and form subteams that focus on those aspects.
If the database requires a lot of complex queries then consider assigning
one person to focus entirely on writing those queries. Some students are
great at design, and it is worthwhile giving them total design freedom!

There also needs to be a single managerial position within each team.
The main responsibility of this position is to attend occasional
meetings with the professor and to report on progress and roadblocks. The
person chosen will usually be the same person who suggested the project,
but this is not a requirement. It is worth pointing out that the managerial
position is not a full-time position, and coding is still expected, on top
of attending meetings.

The final project is introduced early in the course, and students are encouraged
to start working early as well. It is possible (and even encouraged) that you
try to finish the project before week 15 and free up time for other courses.

## Grading

The whole project is managed from a GitHub repo, and this allows the tracking
of individual contributions to the project. You are welcome to use other tools 
for internal project management, but only work in GitHub will be graded.
A significant portion of your grade (25%–40%) depends on whether or
not there is successful collaboration within the project which leads to a useful
product. So if there are issues that affect the whole project, but no one wants
to fix them, it is in the interest of the whole team to get the issue fixed!

It is possible for a student to specialize in something which does not produce
lots of code (for example design work). In this case, the student must track
their own progress, and be prepared to demonstrate the work that they have done.
Instead of providing links to the code they wrote, such a student would provide
links to the mockups they made, for example. But this should also be done via GitHub.

As a group you can benefit from setting clear rules of collaboration in GitHub.
This could involve following a specific pattern for PR merging (e.g. gitflow), 
having the same format of description in all PRs, adding automatic checks.

## Deliverables 

### MVPs

During the course of the project you have to provide at last three MVPs, where the
last one should be the final version. Between each version the changes should be based
on the results of the individual LBA project, so it is benefitial for the group to 
coordinate who and what is being done for the LBA project. Each MVP should be tagged in
GitHub. 

The  development of the MVPs should be gradual from the start of the project until the deadline.
If you make 3 MVPs in the last week before the deadline you will most likely face a substantial grade
penalty regrdless of the quality of work. The distributon of commits and code should be as uniform
as possible for the GitHub.


### Group Demo

You have to produce a demonstration of how your app works.
This demonstration should take the form of a screen recording using
[Loom](https://loom.com/) or a similar tool.
The demonstration should have a video showing how to use the app and include
an audio recording where you explain what you are doing as you are doing it.
This is part of the group project so only make one recording for the group, but all 
group memebers must present a portion of the document.
Work together to write a short script and produce the recording.
The demo video will typically be 10–12 minutes long, and will typically
highlights:

- creating an account
- logging in
- major features of the app
- logging out
- a high level overview of the tech stack
- how the app is deployed

About 3-5 minutes of the video should show the progression of the MVPs and explain
the reason for any changes (pivots).

## Arbitration

Group work can have many failure modes, and the probability of these failure
modes tends to increase with the size of the group. To this end, students are
encouraged to be proactive in ensuring that there is a harmonious and
collaborative working environment. This experience is meant to closely simulate
a professional working environment, so please remember to remain professional!

If a collaborative working environment is not possible, please approach your
instructor who will have the final say on how to proceed. In extreme cases, the
instructor will be able to approve the transferral of work away from obstructive
students which will result in that student receiving a lower grade.

## Submission

Submit a PDF containing two sections:

1. Links to meaningful pull requests you created and for which you wrote the code.
   Extensive documentation is also permissible as a gradable pull request.
   Non-coding work (like design work) should also be linked.

2. Links to meaningful pull requests (or other work) you reviewed. A good review
   will contain lots of useful feedback, constructive criticism, and specific
   actions that can be taken to improve the code/work.
   Your comments must have been addressed by the author either by refuting them
   (and not making any changes) or incorporating the feedback into their work.
   
3. Description of roles: Your report should include a short descirption of the roles for everyone in the team. The description
   may be the same across the team, but it is expected that they match the work done. The roles should be
   equaly divided (5 FE and 1 BE is not a good division of work).
   
4. Architetre diagram: You report should have a non-shared architecture diagram in which you should explain the #separationofconcers LO
   and clearly point out which part of your application provides which #abstraction.

A PR is meaningful if it:

- implements a small component of the project
- has a clear description of the feature (inside the pull request)
- has docstrings and/or tests (where applicable)
- is self-contained (i.e., it should be possible to completely understand the PR by reading only the PR)
- has been reviewed and approved by a team member
- has been successfully merged into the master branch

## Things to watch out for

1. **Deploymeny**: there are no expectation of use of any technology, but you can also not make any assumptions apart
   assuming that the code should run on a modern architecture "machine" running a common OS (Linux, Windows, OSX, families).
   It is in your interest to make sure the deployment is done in a simplest/smoothest way for the person who deploys.
   
2. **AI APIs**: if your application depends on a LLM access, you need to make sure the API (web or not) can be accessed without 
   specific API keys a deployer may need to use. This means that you can build it using your own keys, test it and play around with it;    but that when deployed the app should have a fallback mechanism either to an openely acceesable remote API or use a (smaller) in-       memory llm.
   
3. **Other API keys**: your solution should provide all API keys necessary to run the app -- there should be no need to register to 3rd    party services to run the app. You should provide these -- but be very mindful on how you do this, and whether there could be abuse     or cost incured with sharing these publicly. 

4. **Automatic reviews**: all reviewees and review comments on your PRs should be treated the same -- addressed and resolved --         regardless whether they are human or machine generated.  

5. **Check-ins**: project check-ins are not graded, but the comments left there should be taken seriously, and failing to act on them will incure a lower grade on the final project. Check-ins are also not *milestones*, and not use them in order to "push" some work to show progress just for the sake of showing progress. Your development should be continious. 

## FAQ

1. _I specialized in a non-coding role, what do I submit?_
   In this case, please submit detailed information highlighting the work
   you produced, and how it helped advance the project. If you did design work,
   include links to the designs, and also include some example screenshots of the
   designs. (Add before/after screenshots if your design work was in reference to
   a particular issue. Please note that it is
   still expected that you will review other students' pull requests.

2. _Help! No one else on my team wants to work!_
   In this case, you are encouraged to let the professor know. The professor is
   likely to arrange a group check-in during class, and interrogate all students
   on the progress made individually over the past two weeks. This is usually
   very helpful in terms of getting the project going. (This occurs several times
   naturally during the semester anyway.)

3. _Should I explain the pull requests in the PDF I submit?_
   Please don't! All documentation and explanations _must_ be in the pull requests
   themselves! Anyone should be able to read it and understand the feature being implemented
   (or the bug being fixed)! Use the time you've saved to build a better website!

4. _How will specialized roles be graded?_
   This is a great question! Most academic assignments require you to do everything
   yourself, which guarantees consistency in the number and type of LOs graded.
   This course is testing assessment type grading, which allows transparency in
   your grade regardless of which LOs are graded. Expect ±25% of your
   final grade to come from this final project. If you are unsure of the assessment
   type grading, please ask your instructor for more details.
