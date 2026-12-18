# Objectives

First and foremost, this project is *pedagogical*. I want to share the journey of learning how to bootstrap an entire operating system distribution with others who might also want to learn.

Second, this book serves as a record of how a real Linux distribution was created, down to the commands run and hardware specs of the machines they were run on. 

Third, the outcome of performing all of the steps recorded in this book should be a usable, complete Linux distribution, fully self-contained and capable of building and installing itself. By the end of the book, we will have generated several reference implementations that are ready to install and ready to use on various flavors of home computing devices.

## How to Read This Book

### Organization

I attempt to be as comprehensive as possible for full understanding, but in at least some places, this will lead to the inclusion of information that is not necessary depending on what your goals as a reader are. I will try as much as I can to highlight what can be skipped on a casual read.

I follow the guidelines of [Army Regulation 25-50](https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN30296-AR_25-50-000-WEB-1.pdf) on Military Correspondence, and [Public Law 111-274](https://www.govinfo.gov/content/pkg/PLAW-111publ274/html/PLAW-111publ274.htm), known as the *Plain Writing Act of 2010*. The biggest takeaways are to always keep the bottom line up front (known as the BLUF principle), write in the active voice, and use plain and concise language as much as possible so that a reader may understand your point on a first read.

### Prerequisites

That said, this is a technical book. Minimal computing background is assumed, but a reader should be comfortable with the usage of a command-line shell, common Unix utilities, and have some experience building software from source code. Experience writing software and familiarity with engineering principles is not assumed but will also help. Wherever computing and engineering jargon is used, I will attempt to explain what it means.

### Code snippets

This book contains code snippets of all the commands used to build the `Samadam` distribution. This means you can quite easily copy, paste, and run all code. In fact, this is what I do to verify that the snippets are correct. If you do that, you will end up with a working `Samadam` installer image and several installable versions of reference implementations of a `Samadam` distribution. 

However, this is not necessary, as I already provide these without you needing to build them from scratch. The purpose of this book is not to be re-run by its readers so they can build what I built. The purpose is to document the process of creating a distribution so that others may understand and learn from what I did.

To that end, following along in a hands-on manner and running the code is encouraged and should absolutely be done, but do not rush through to get a working installer. That is not the point.

### Literate programming

This book is a form of literate programming, a paradigm introduced by Donald Knuth in which code is interspersed with natural language explanations of the program logic. This practice is commonly seen in data science for the purpose of reproducible research. Here, it is being applied to create a reproducible system.

When the topic of literate programming comes up in programmer discussion groups, you will often see the claim made that it is pointless or unnecessary because good enough code is self-documenting. And, of course, if sufficiently free of dependence on ephemeral state, software and program outputs are also reproducible. This is true to the extent that we only care about understanding what a system does and how it does it. However, engineering involves tradeoffs and prioritization, and code alone can never tell you *why* a particular design decision was made. Engineering also involves history and inertia, and code alone can never provide you with the background information on how techniques, standards, and common practices came to be what they are.
