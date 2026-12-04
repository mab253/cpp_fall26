# 💿 final project

submission links:
- 1️⃣ [Project choice form](https://airtable.com/appLDEvuelyDRoI2b/shrDO0BRXOKt7wGVR), due **Sun. Dec. 6th @ 11:59pm**
- 2️⃣ [Final reflection + submission form](https://airtable.com/appLDEvuelyDRoI2b/shrvjS1tCvxNMT0E7), due **Sun. Dec. 20th @ 11:59pm**

---

For your final project in this class, you will code a C++ project from scratch. You have a few options for this assignment, and you'll need to choose 1 of the following:

1. [🛡 Text-Based Adventure Game](#text-based-adventure-game)
2. [💬 Small Language Model](#small-language-model)
3. [🎨 Your Own Design](#your-own-design)

There are specific requirements for each option, but all of your final projects will require:

- Work in pairs. Collaboration and [pair programming](https://www.newyorker.com/magazine/2018/12/10/the-friendship-that-made-google-huge) are important skills to learn! 

- Each person will need to write a short (~500 word) statement about the division of labor between you and your partner, and some brief reflections on how the project synthesizes what you have learned in this class.

- Your code will be evaluated on the specific requirements for each project, as well as _style_: is your code legible? Do you have **comments** that help your fellow programmers understand your work? Do you use loops to avoid repetition, efficient `if/else` statements, vectors or linked lists when necessary, and multiple files when you are writing classes? Have you developed a unique and elegant way of solving the problem or creating the project?

- For this project, you are allowed to use outside sources for topic research, or for methods to incorporate into your code. However, you will need to **cite these sources** specifically in code comments - see more information [here](https://github.com/mab253/cpp_fall26/blob/main/ai-citations.md). **When in doubt, cite!** And please reach out to ask if you have questions about this requirement.

## Text-Based Adventure Game

Create a text-based game, in the style of [Colossal Cave Adventure](https://grack.com/demos/adventure/). You will need to create your own storyline, write text-based prompts for your user to navigate the game, and write an ending (or multiple endings) for your user's character.

This is a very open-ended project, but your code must include the following:
- at least 2 classes, and multiple instances of creating objects of those classes
- at least 15 functions that you write, outside of `main`
- at least 1 game-within-a-game, where your user must play a game or complete a task using `rand()`, the psuedo-random number generator
- at least 2 variables that changes with your user throughout the gameplay (for example: a score; an inventory of things they are holding; etc.) - and we should have the option to see an output of this score, inventory, etc.
- you should create objects on the heap using `new` at some point in your program (and `delete` for garbage collection!)
- at least 2 instances of [ASCII art](https://www.asciiart.eu/)
- at least 20 "locations," or decision/branch points, for your users to navigate *

*The game does not have to be as long as Colossal Cave Adventure (there are 140 map "locations" in that game, when the user gets a chance to make a decision!), but this game should be an involved, significant experience to build and to play; it should take us more than 5 minutes to get through the action. Stretch yourself - creativity and any added features here will be rewarded!

A few examples: your user is an astronaut exploring Mars, and she finds a locked safe in a crater and needs to crack the combination to open the safe as part of the mission; OR your user gets a new job counting rats in NYC subway tunnels, and needs to guess which train is coming first to avoid danger; OR your user is a student studying in the CCNY library, who finds a book with a note in it, which leads them to a party where they have to play [Blackjack](https://en.wikipedia.org/wiki/Blackjack) at the door in order to get in; OR your user is starting a garden, and they have to respond to random acts of weather by choosing the right tools and actions; OR your user is a shipwrecked stray cat and they have to find their way home, including picking up items on an island and guessing a password in order to stow away on a pirate ship; etc. etc ... this is a chance to be creative and explore a story that you enjoy. 

I recommend playing [Colossal Cave](https://grack.com/demos/adventure/) again, and checking out [_Choose Your Own Adventure_ books](https://samizdat.co/cyoa/books/) for inspiration.

## Small Language Model

Create a program in C++ that simulates a language model by generating synthetic text using autocomplete-style prediction. Your task is to use _bigrams_ in order to do this: a bigram is a pair of elements (could be words, could be letters) that come as a sequence. Your program will take string input from the user as a "prompt," and then will repeatedly generate text to autocomplete based on which is a likely next word, based on a given "training" text that you choose.

Your code must include the following:
- at least 1 class
- write at least 10 functions outside of `main` to perform your tasks
- after your user input prompt, your program should generate the next 50 words
- your "training text" (also known as a _corpus_, a body of text) should be a document of at least 1500 words; this can be your own words, or a found (cited) text 
- your program should use `rand()` so that the output is not the same for every prompt (remember `temperature` from an earlier lab?)
- you should make use of a **search** or **sort** algorithm at least once
- your user should have the option to download output to a txt file (using [zyBooks 9.7](https://learn.zybooks.com/zybook/CUNYCSC10300BlountSpring2026/chapter/9/section/7))
- you may need to research some new methods in order to solve these problems - make sure to [cite your sources](https://github.com/mab253/cpp_fall26/blob/main/ai-citations.md)!
- you should start this research with [this page](https://catsai.agency/en/learn/llm/4) for context - what are bigrams, why does counting them matter? etc.
- i also recommend [this video](https://www.youtube.com/watch?v=KZeIEiBrT_w) - fascinating history, relating to word prediction models esp. starting at min. 25

*note that the goal of this project is to use principles we have learned _in this class_ to develop this counting + prediction machine ... NOT going off to find a library where someone else has already done the work of a language model! You won't need to download anything, make any "neural network," or go through any actual training cycles to build this. If you have any questions about the boundaries here, please ask me via the Discord!

Your output text does not need to be 100% sensible English (it probably will not be) - but how can you make choices that affect the quality or the "vibe" of the output? Creativity and any added features here will be rewarded!

## Your Own Design

Do you have a project idea that you and your partner really want to build? (Maybe something with [raylib](https://www.raylib.com/), something with physical computing like Arduino if you have experience with this, maybe something with cryptography?) You will need to explain this idea in detail in your initial project choice form, and I will either approve it or suggest changes in scope/difficulty.

## Due Dates

1. First milestone: choose your project (1, 2, or your own idea) and your partner from your lab section **by Sunday Dec. 6th.** You will need to fill out [this form](https://airtable.com/appLDEvuelyDRoI2b/shrDO0BRXOKt7wGVR) to share your project choice and your partner by 11:59pm on Dec. 6. **Note:** on 👈 this form, if you would like me to match you with a partner, you can choose this preference.

2. Final project delivery, including short reflection texts and code, due **Sun., Dec. 20th** @ 11:59pm **[SUBMISSON FORM](https://airtable.com/appLDEvuelyDRoI2b/shrvjS1tCvxNMT0E7)** ⬅️

## important notes

- **No late work accepted for final projects.** It's too close to when final grades are due! If you have an accommodation, _you need to tell me this beforehand_.
- **Remember to add comments to explain your work and [CITE YOUR SOURCES!](https://github.com/mab253/cpp_fall26/blob/main/ai-citations.md)**
- [Academic honesty](https://github.com/mab253/cpp_fall26#academic-honesty-and-integrity), as always, applies to this assignment - even more so as this should represent your own work, as this is not a lab/practice problem. Violations of the academic honesty policy will have serious consequences, _including but not limited to failing this course_. **Do not plagiarize writing or code!**

Happy coding!

