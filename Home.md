Thanks for taking a look! I wanted to share some of my initial thoughts to help our upcoming discussion.

A lot of my thoughts on curriculum design and instruction come from the ideas of blended learning and flipped classrooms. A pretty succinct video on this topic can be found here:

* [Sal Khan on Digital and Physical Learning](https://www.khanacademy.org/college-careers-more/talks-and-interviews/talks-and-interviews-unit/conversations-with-sal/v/sal-khan-video-lecture-on-digital-learning)

## Terms

I use the following terms in this repository:

- **Learning objectives** are the stated goals for the content. Ideally, these objectives are written with a focus on action-oriented verbs as opposed to memorization. I rely on [Bloom's Taxonomy](https://www.coloradocollege.edu/other/assessment/how-to-assess-learning/learning-outcomes/blooms-revised-taxonomy.html) as a resource when building learning objectives.

- **Curriculum** refers to content that is meant to be read, typically before any live session begins. Think of the curriculum as the core text for the course or lesson. Ideally, all necessary knowledge is present in the curriculum. To put this another way, an advanced student could feasibly read through the curriculum, skip the live lesson, and still meet the learning objectives.

- A **lesson** refers to an in-person or online class delivered with the aid of an instructor. The goal of a lesson is to engage with student's nascent knowledge of a topic. The lesson notes in this repository assume students have read the content beforehand. However, even if they haven't, the lesson can still serve as a way to impart information as well as assess student's mastery. Let's talk more about this!

- A **checkpoint** is an exercise that allows instructors and students to test whether or not they've met the learning objectives. Ideally, checkpoints are automatically graded so as to provide immediate student feedback and ease the burden on instructors.

- The **accumulator pattern** is a common software pattern referenced in the curriculum and lesson. It is a useful way of creating a common lexicon that can be used with students.

## Decisions

In general, I try and make the following conscious decisions when writing educational content.

- **Brevity and clarity over deep explanations and metaphor.** Whenever possible, I try and keep content as short and succinct as possible, particularly when it comes to writing curriculum. This typically means avoiding discussions of rare edge cases, going really deep on a subject that's not required, or diving into metaphors. I find that these digressions are more useful in a live session with an instructor who can share their experiences than in text.

  If the curriculum is the only touch point for students, for example with a fully online course with no instruction, I would instead make sure to properly segment these kind of digressions in the curriculum.

- **Consistent formatting.** As much as possible, I try and use formatting for only one use case within curriculum. For example, only using blockquotes to represent important notes and asides. Consistent formatting allows for students to be able to know what to expect from content as well as help them skim information.

- **Gradual release of responsibility.** Also called [I do, We do, You do](https://strategiesforspecialinterventions.weebly.com/i-do-we-do-you-do.html), this teaching strategy is designed to slowly scaffold students into doing the work on their own. In general, the students should be doing the majority of the talking -- not the instructor.

  This strategy is baked into the design of this repository. The curriculum represents the teacher demonstrating the successful outcomes of the learning objectives. The lesson is a partnership between students and teacher, where the teacher is leading the students and helping them to find the answers. The checkpoint is the student's opportunity to demonstrate their knowledge on their own.

- **Using "themes" to make content feel more real.** Wherever possible, I try and avoid nonsense examples of `foo` and `bar`. Instead, I'll try and pick a theme when designing a particular module/lesson. The goal is to make what students are learning feel relevant as opposed to esoteric.

In this repository, I made the following specific decisions:

- **"🔷 Try this" sections in the curriculum.** These sections allow for additional information to be provided to the student and ask them to more explicitly engage with the content. However, as it is kind of an aside, they are made to feel distinct from the rest of the content.

- **Using Repl.it for examples and "experimental" coding.** In a curriculum, ideally code examples would simply be embedded and able to run immediately. When using Markdown, Repl.it links seemed like the closest comparison. For live coding during the lesson, Repl.it allows for a contained but free environment for students to experiment. Using Repl.it classroom also allows for students and instructors to jump into Repls, which could be very useful for online learning.