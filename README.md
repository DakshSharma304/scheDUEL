# scheDUEL
Millions of Schedules. One Wins.

## What our app does

Creating a school-wide schedule is an incredibly complex optimization problem. Every student has mandatory courses and elective preferences, teachers have limited availability and workloads, and classes must meet enrollment requirements. Balancing all these factors manually becomes increasingly difficult as a school grows.

scheDUEL automates this process by generating and optimizing school schedules using constraint programming. Administrators provide information about students, teachers, courses, class-size requirements, and available periods. The app then constructs a mathematical model representing possible scheduling decisions.

At its core, scheDUEL uses Google's OR-Tools CP-SAT solver. It creates Boolean variables representing decisions such as whether a class runs, which teacher teaches it, when it meets, and which students attend. Millions of potential scheduling decisions and their relationships can be evaluated through mathematical constraints and optimization. The solver enforces a multitude of strict requirements. It also supports semester-long and full-year courses.

Beyond simply finding a valid schedule, scheDUEL optimizes for quality. Its weighted objective prioritizes students' ranked elective preferences, encourages balanced class sizes, and minimizes unwanted study halls while allowing trade-offs when necessary. The result is a coordinated set of student and teacher schedules that satisfies institutional requirements while accommodating student preferences as effectively as possible. By replacing tedious manual scheduling with mathematical optimization, scheDUEL aims to make school scheduling faster, smarter, and fairer.  

## Inspiration

We were inspired by the complexity of school scheduling and the possibility of solving it through computer science. Creating schedules for hundreds of students involves balancing mandatory courses, elective preferences, teacher availability, and class-size restrictions, all while trying to satisfy as many people as possible.

We wanted to see whether we could take this complicated process and turn it into a mathematical optimization problem. Rather than simply generating a schedule that works, we wanted to build something that could evaluate competing priorities and produce a better result.

scheDUEL grew out of that challenge: using programming and mathematics to tackle a real problem that affects students and schools. Also, we don't like waiting months for our school schedules, so there's that too.  

## Technical Challenges

The API connecting the frontend to the backend did not want to work, and we were running out of time. This most likely occurred due to us splitting the frontend and backend, so we had to make them agree down the road on minor things such as JSON names, but due to the sheer number of them it took a long time to make sure all of them matched up. We had to test the API using Thunder Client and determine all of the causes and patch them until it worked. CSV parsing was also tedious, and we wasted time trying to use abstraction to lower code repetition but eventually just repeated code because it was necessary to. Additionally, the backend's python started lagging with larger school sizes(around 1000 students) and consumed over 40 gigabytes of memory, so we had to settle for smaller sizes for the demo and make better algorithms and lower variable counts a priority for version 2.  

## Future

Our biggest priority would be to fix the issues with scaling school sizes. When school sizes get large, our app begins hogging memory and the CPU. For example, in a dataset of around 1000 students, it took up 42 gigabytes of RAM and 100% of the CPU. This could be resolved by reimplementing the semester system, which was implemented after the fact and thus does not mesh well, and redoing it could alone save almost 2/3 of usage, and combining that with other optimizations could make our system much more efficient. Additionally, some features were cut due to time, such as a single schedule replacement for when a student changes/drops a class.  

## AI use

We did not use AI to "Vibe Code" the project. No main project code, aside from minor snippets and explanatory code, was written by any artificial intelligence. However, we were unfamiliar with some of the tools used for this, such as the OR-TOOLS Suite, so we used ChatGPT to learn to use them, as well as to assist with some debugging. ChatGPT was also used in the creation of our data sets. It also assisted with CSS due to one of the members being unfamiliar with it. Everything else is our own work.  

## What we learned

Most importantly, we learned the importance of proper communication and planning, as a lot of time was spent rectifying discrepancies between the frontend and backend, which could have been avoided through that. As for skills, we learned constraint programming, FastAPI, OR-Tools, as well as problem solving and mathematical skills useful in a variety of situations. Overall, our participation in the Congressional App Challenge led to us becoming not only better programmers but more efficient and organized people, a dividend that will keep paying off long after this challenge.
